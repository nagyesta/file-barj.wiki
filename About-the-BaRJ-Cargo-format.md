# TL;DR

The BaRJ Cargo file format was designed during the implementation of the File BaRJ application to provide a bespoke solution for the use-cases of this backup and restore tool.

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
6. The low level SDK reading and writing the archive must have measures in place to avoid zip-slipping attacks
   1. Only allow uniquely named entries
   2. Use normalized absolute paths for each entry inside the archive
   3. Disallow adding entries when their parent directory entries are not present in the archive
7. The archive and the low level SDK creating it must support configurable compression algorithms to let the user decide whether they want to compress the data at all and in case they do, which algorithm should be used.
8. The archive and the low level SDK creating it must have a way to add entries from streams without knowing how large the currently archived entry will be or what the data will look like.
   1. Temp files can be used if necessary for performance reasons, but have a way to archive entries without temp file creation as well to boost single thread archival efficiency.
9. The archive format must allow merging multiple archives into a single archive if necessary to allow merging backups.
   1. Preferably do so without decryption, decompression, compression and re-encryption of the data to keep it as secure and as efficient as possible.

# Solution overview

![BaRJ Cargo files](https://raw.githubusercontent.com/nagyesta/file-barj/wiki_assets/.github/assets/FileFormat.png)