The backup configuration has the following options.

| Option                | Type                               | Meaning |
| --------------------- | ---------------------------------- | ------- |
| backup_type           | Enum (FULL/INCREMENTAL)            | Defines whether the job should always produce full backups or should perform incremental backups after the initial full backup. |
| hash_algorithm        | Enum (NONE/MD5/SHA1/SHA256/SHA512) | Defines which hash algorithm should be used for ensuring file integrity and finding duplicated files.                          |
| compression_algorithm | Enum (NONE/BZIP2/GZIP)             | Selects the compression algorithm which should be used for the archive.                                                                  
                                                   |
| encryption_key        | Base64 String (nullable)           | The KEK (RSA public key) that should be used for key encryption.                                   
                                                   |
| duplicate_strategy    | Enum (KEEP_EACH/KEEP_ONE_PER_INCREMENT/KEEP_ONE_PER_BACKUP) | Instructs the backup algorithm to keep each duplicated version as is, store only one of the per the current backup increment, or eliminate duplications even across multiple backup increments. Using KEEP_EACH is expected to produce the biggest archives, but the benefit of the other two options can depend on the number of duplicaitons in the file set. |
| chunk_size_mebibyte   | int (larger than 0)                | Sets an upper threshold for the size of each archive chunk. Can be useful in case the archive will be transferred to a file system or online storage service where the file size is limited. Also, partial restores can benefit from only reading the relevant chunks if there are multiple of them. | 
| file_name_prefix      | String                             | The prefix of each backup archive file. Must use characters which are allowed by the file system and OS. Can be a good idea to use only alphanumeric characters, dashes and underscores for simplicity. |
| destination_directory | String (Absolute path)             | The absolute path of a directory where we want to store the backup archives. 
                                                                             |
| sources               | Set (Backup source)                | Defines the source folders/files and the relevant match criteria |
TBD
