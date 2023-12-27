# Data archive format

The data archive of the BaRJ Cargo backup is using the [BaRJ Cargo format](https://github.com/nagyesta/file-barj/wiki/About-the-BaRJ-Cargo-format). Please read the linked page to understand how it stores data. The configuration and the content is detailed by the following sections.

# File types

The backup can use the following components.

| File component       | File name pattern  | Occurrence                  | Relevance                                                       |
| -------------------- | ------------------ | --------------------------- | --------------------------------------------------------------- |
| RSA Key pair         | `*.p12`              | 1 per backup job (optional) | Used for decryption of the encrypted backups                    | 
| Backup configuration | `*.json`             | 1 per backup job            | Configures the backup                                           | 
| Backup manifest      | `*.manifest.cargo`   | 1 per backup increment      | Contains backup metadata                                           | 
| Backup index         | `*.index.cargo`      | 1 per backup increment      | BaRJ Cargo archive index                                        | 
| Backup chunk         | `*.<sequence>.cargo` | N per backup increment      | BaRJ Cargo archive content chunk. Sequence starting from 00001. | 

# Storing metadata

The full set of metadata captured during the backup process is stored in the Backup manifest. The manifest is stored in 2 copies under the backup destination:

1. One under the `.history` folder that contains a GZip archived variant of the JSON manifest without using encryption. This is required in order to allow the scheduled backup to run without the need for the private key of the RSA key pair to be available for the job.
2. The second is stored as a `*.manifest.cargo` file. This is encrypted as well in case the backup configuration defines a KEK. This can be safely stored together with the backup files, for example in case they are transferred to an offline location for increased durability of the backup. These are used during the restore process.

## The contents of the manifest

Each manifest contains a long list of metadata, such as:

- The set of backup increment versions represented by the manifest
- The version of the File BaRJ job generating the backup increment
- The timestamp when the backup was started
- The file name prefix of the backup archive files belonging to the current backup increment
- The actual backup type used when the backup was executed (Can differ from the configuration, for example in case of the first full backup of an incremental backup job)
- The backup configuration JSON used for the creation of the backup
- The set of encrypted DEKs (AES keys) which are used for data encryption in case the backup is encrypted
- The file metadata for each file in scope. These contain details such as:
  - Id (unique Id of each file)
  - The absolute path
  - File system key (a unique Id defined by the file system, e.g. inode)
  - Original size in bytes
  - Access control permissions
    - The POSIX permissions of the file at the time of the backup (Can be partial in case the file system or the OS does not support POSIX)
    - The owner of the file at the time of the backup (optional)
    - The group of the file at the time of the backup (optional)
  - Time stamps of the file as observed at the time of backup
    - Created
    - Last modified
    - Last accessed
  - Hash value, representing the original hash of the file contents using the hash algorithm selected in the configuration. (optional)
  - Change status, indicating what the status of the file is (NEW, DELETED, etc.)
  - The Id of the related archive entry storing the file contents. (optional)
- The archive entry metadata for each archive entry stored for the backup. This contains details like:
  - The unique Id of the archive entry
  - Archive locator. Uses the following components to help identify the archived content
    - Backup increment, the number of the backup increment storing the file contents
    - Entry name, the name of the archived entry storing the file contents
  - Archived hash value, the digest of the archived content using the hash algorithm defined by the backup configuration. (optional)
  - Hash value, representing the original hash of the file contents using the hash algorithm selected in the configuration. (optional)
  - Files, containing the set of Ids which are referencing the related file metadata entries

# Storing content

- mention that names in the archive do not match path
- archive entry path contains backup increment index

