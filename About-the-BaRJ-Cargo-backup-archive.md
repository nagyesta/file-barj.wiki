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

1. One under the `.history` folder that contains a GZip archived, unencrypted variant of the JSON manifest. This is required in order to allow the scheduled backup to run without the need for the private key of the RSA key pair to be available for the job.
2. The second is stored as a `*.manifest.cargo` file. This is encrypted as well in case the backup configuration defines an RSA public key.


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

