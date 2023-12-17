# Data archive format

The data archive of the BaRJ Cargo backup is using the [BaRJ Cargo format](https://github.com/nagyesta/file-barj/wiki/About-the-BaRJ-Cargo-format). Please read the linked page to understand how it stores data. The configuration and the content is detailed by the following sections.

# File types

The backup can use the following components.

| File component       | File name pattern  | Occurrence                  | Relevance                                                       |
| -------------------- | ------------------ | --------------------------- | --------------------------------------------------------------- |
| RSA Key pair         | *.p12              | 1 per backup job (optional) | Used for decryption of the encrypted backups                    | 
| Backup configuration | *.json             | 1 per backup job            | Configures the backup                                           | 
| Backup manifest      | *.manifest.cargo   | 1 per backup increment      | Configures the backup                                           | 
| Backup index         | *.index.cargo      | 1 per backup increment      | BaRJ Cargo archive index                                        | 
| Backup chunk         | *.<sequence>.cargo | N per backup increment      | BaRJ Cargo archive content chunk. Sequence starting from 00001. | 

# Storing metadata

- encrypted
- backup configuration
- encrypted encryption keys
- file metadata
  - absolute path
  - POSIX permissions
  - owner
  - group
  - time stamps
  - hash value
  - change (contains deleted files as well)
- archive entry metadata
  - locator
  - archived hash value

# Storing content

- mention that names in the archive do not match path
- archive entry path contains backup increment index

