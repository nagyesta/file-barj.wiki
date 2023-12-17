# Data archive format

The data archive of the BaRJ Cargo backup is using the [BaRJ Cargo format](https://github.com/nagyesta/file-barj/wiki/About-the-BaRJ-Cargo-format). Please read the linked page to understand how it stores data. The configuration and the content is detailed by the following sections.

# File types

The backup can use the following components.

| File component       | File name pattern | Occurrence                  | Relevance                                    |
| -------------------- | ----------------- | --------------------------- | -------------------------------------------- |
| RSA Key pair         | *.p12             | 1 per backup job (optional) | Used for decryption of the encrypted backups | 
| Backup configuration | *.json            | 1 per backup job            | Configures the backup                        | 
| Backup manifest      | *.manifest.cargo  | 1 per backup increment      | Configures the backup                        | 

# Storing metadata

# Storing content