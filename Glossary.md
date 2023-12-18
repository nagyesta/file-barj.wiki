| Term                 | Meaning                                                                                                                |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Backup               | _1._ The process of creating an archive containing the file contents and file metadata of the backup source. _2._ The archive (or archive parts) created as the result of the backup process.                                                                                 |
| Backup configuration | |
| Backup increment     | The result of a full or incremental backup process. Includes the backed up content and the backup metadata which was created as the result of the backup execution. For example, executing 1 full backup and then 2 incremental backups will generate 3 backup increments.      |
| Encrypted backup     | |
| Full backup          | Creating a backup that contains all files in scope regardless of the existence of previous backups of the same job.    |
| Full restore         | The process of restoring all files from a backup.                                                                      |
| Hash algorithm       | See cryptographic hash function: https://en.wikipedia.org/wiki/Cryptographic_hash_function                             |
| Incremental backup   | Creating a backup that contains the changed file content and file metadata since the last successful backup increment (regardless whether it was a full or incremental backup increment).                                                                                         |
| Partial restore      | The process of restoring only some selected files from a backup.                                                       |
| Restore              | The process of unpacking the archived contents of a backup to the configured restore targets.                          |
| Restore target       | The location where the backup content coming from a backup source should be restored to. The restore target is assumed to be equivalent to the root of the backup source, replacing the source root at the beginning of the original absolute paths with the restore target. |
| RSA keypair          | A keypair suitable for the RSA cryptosystem. In case of File BaRJ, this means a 4096 bits RSA key. See: https://en.wikipedia.org/wiki/RSA_(cryptosystem) for more details. |