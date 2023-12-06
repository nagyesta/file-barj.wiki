# TL;DR

> [!NOTE]  
> The BaRJ Cargo file format was designed during the implementation of the File BaRJ application to provide a bespoke solution for the use-cases of this backup and restore tool.

# Requirements

The File BaRJ application needed an archive file format that could fulfill the following requirements:

1. The archive file must be able to store directories, regular files and symbolic links
2. The archive must support AES-256 GCM encryption of each entry in it, allowing usage of multiple encryption keys and randomized IV values per file.
3. The archive must support a wide range of hashing algorithms to allow the user to select a desired algorithm for hash calculations. 
   1. Hashes must be calculated for both the original and the archived content.
4. The archive must support automatic splitting/chunking into multiple smaller files with configurable size limits to allow easy handling of manageable file chunks instead of a single large archive file.
5. The archive (and the low level SDK reading/writing it) must be temper resistant
   1. Having built-in, automatic verification that all required archive chunks exist and have the correct sizes.
   2. Having built-in, automatic hash verification.
6. The low level SDK reading and writing the archive must have measures in place to avoid path traversal attacks
   1. Only allow uniquely named entries
   2. Use normalized absolute paths for each entry inside the archive
   3. Disallow adding entries when their parent directory entries are not present in the archive
7. The archive and the low level SDK creating it must support configurable compression algorithms to let the user decide whether they want to compress the data at all and in case they do, which algorithm should be used.
8. The archive and the low level SDK creating it must have a way to add entries from streams without knowing how large the currently archived entry will be or what the data will look like.
   1. Temp files can be used if necessary for performance reasons, but have a way to archive entries without temp file creation as well to boost single thread archival efficiency.
9. The archive format must allow merging multiple archives into a single archive if necessary to allow merging backups.
   1. Preferably do so without decryption, decompression, compression and re-encryption of the data to keep it as secure and as efficient as possible.

# Solution overview

## The reasons for not using readily available archival tools

As the well-established formats, like ZIP or tar.gz did not match our expectations, since none of them managed to meet all requirements, a new format was designed and implemented from the ground up. The biggest challenges were around configurability and the ability to archive entries from a streaming source at least in case of the previously existing formats. In fairness, the encryption and hash calculation functions could have been added if we did them before putting the entries into the archives, but this raised it's own issues. For example this would mean, that we won't know the exact size of the encrypted data (because of padding and the addition of the IV) and we would be forced to use temp files for each archive entry, making the encryption and compression a two step process. The question of ordering these two operations comes up in an advice [[1]](https://www.linkedin.com/advice/1/how-do-you-balance-data-security-performance#how-to-order-compression-and-encryption-operations?) as well, concluding, that it is essentially a trade-off. Encrypting first means that we are encrypting the repetitive data (encrypting more data) and we compress the "random" cipher data later. This can reduce the speed of the operation as we are working more by encrypting more data end we can face poorer compression percentages as well, because the encryption can scramble the repetitive parts. The following sources can contribute more to the topic: [[2]](https://crypto.stackexchange.com/questions/33737/is-it-better-to-encrypt-before-compression-or-vice-versa), [[3]](https://crypto.stackexchange.com/questions/2921/why-is-ciphertext-from-low-entropy-plaintext-not-compressible), [[4]](https://crypto.stackexchange.com/questions/29972/is-there-an-existing-cryptography-algorithm-method-that-both-encrypts-and-comp/29974#29974), [[5]](https://www.sciencedirect.com/science/article/pii/S2405844023048107). In conclusion, encrypting first is not a great fit for our use case, as we would like to reduce the archive size as much as possible and have some level of secrecy regarding the content.

Regarding the ability to use streaming data, it is very easy to see why ZIP or TAR cannot do this, because they are writing the metadata of the entry first, then the content later. In order to know sizes (before and after compression) and checksums, one would need to use temporary files when streaming data must be added to the archive. This was a challenge, as in case of File BaRJ, the single threaded implementation is intentionally not using any temp files and does everything only with streams. 

## Defining the file format

As a result, the BaRJ Cargo format is only storing the archived (individually compressed, then encrypted) data in the main archive files (plural as the large logical archive is split into smaller chunks on the file system). In order to know which file starts where and ensure their integrity we have introduced an additional archive file containing an archive index with the following data:

* Entry path in the archive
* Entry type (directory, regular file, symbolic link)
* Encryption flag
* Entry content boundary locators (missing in case of directories)
* Entry metadata content boundary locators (can contain arbitrary information which we want to add about the original file, such as permissions, tags, etc.)

Each boundary locator contains the following:

* Original size
* Original hash
* Archived size
* Archived hash
* Start pointer absolute from the start of the logical archive
* End pointer absolute from the start of the logical archive
* Chunk name where the entry's first byte is written
* Chunk name where the entry's last byte is written
* Start pointer relative to the chunk's start where the entry's first byte is written
* End pointer relative to the chunk's start where the entry's last byte is written

The following diagram can illustrate how this works:

![FileFormat](https://github.com/nagyesta/file-barj/assets/308406/f827e0bf-5514-4e2f-b501-a838dfa98bdc)

The archive contents and the index can be written in parallel. The properties file format was selected for the index format in order to further reduce the necessary memory footprint (since the properties file can be written sequentially with ease).

## Security

In order to reduce the amount of information leaked and the risk with it, we have applied the following measures.

### Multiple keys

The low level API supports the use of any number of AES secret keys for the entries. It is even possible to use different keys for each entry if necessary, but such an extreme would potentially put a huge burden on the caller as the secret keys are not managed by the BaRJ archiver SDK. This can help us with limiting the amount of data encrypted per key, which is an important consideration for AES GCM encryption [[6]](https://crypto.stackexchange.com/questions/84029/number-message-limits-of-galois-counter-mode-gcm-per-key).

### Random IV

The archival process makes sure to generate secure random IV values for each entry to reduce the risk of reusing the same key and the same IV for two or more entries. The IV values are written together with the encrypted data.

### Encrypting the index

To avoid leaking the names and locations of the archive entries, we can provide an AES secret key to encrypt the index file as well. This process will use the same, compress then encrypt approach as mentioned earlier in case of the archive entry content. Since the index is encrypted as well, an attacker can waste more time on figuring out how many entries we may have, where do they start and end and what are the IV values used. Each of these can help us protect our valuable data a bit longer.

### Addressing the trade-off

As previously mentioned, the BaRJ Cargo entries are encrypted after the compression step. It is worth noting though, that due to the configurable nature of the archival, the user can easily select no compression and avoid the whole controversy around the order of these operations. It can make sense if we assume that the cypher will not be compressible.

## Performance

The BaRJ Cargo format supports the following features which might help you achieve better performance during archival or accessing archived data.

### Single threaded or parallel writes 

The BaRJ Cargo format's low level SDK provides two implementations for writes:

- The single threaded write is not using any temp files, performing archival in a single step.
- The parallel implementation uses an executor for performing the compression and encryption steps parallel, then a separate thread can merge the generated temp files into the archive sequentially

### Reading a single entry

When reading a single entry, we don't need to read the full archive. This is thanks to the index details which we stored. The performance gain can be even more significant if we have more chunks, as the implementation can make sure, that we are not touching those chunks which are irrelevant for our entry in scope.

### Reading multiple entries sequentially

The implementation, which is recommended for multiple entries, uses an iterator, that can sequentially loop through the selected entries. Of course it tries to limit reads to the relevant files in these cases as well by starting at the first relevant chunk and ending right after the last entry. This restore process has a multi-threaded implementation that can open the archive more than one times and split the workload between the threads.

> [!TIP]
> Based on our internal testing, using 2-3 threads is the sweet spot (both for read and write use-cases), balancing performance and resource use. It is worth noting, that it does not necessarily mean 2x-3x speed, because edge cases, like having one very large file and many small files can cause slow-downs. Feel free to experiment with different options and determine which is best for your data and your needs.

### Configurable, optional operations

The BaRJ Cargo format is configurable, every computation intensive operation can be turned off. As a result, users can make the trade-offs they want between:

- File size and compression speed (using no compression at all in an edge case)
- Security and archival speed (turning off encryption if it is not required)
- Integrity guarantees and speed (using faster, but less reliable hash algorithms, or no hashing at all if it is not important)


