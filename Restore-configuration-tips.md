Restoring a backup has plenty of options just like creating them. Please read this article to get a good overview of the available options and the rational behind using them.

## Restore options

| Option | Type | Meaning |
|--------|------|---------|
| `--at-epoch-seconds` | integer | The date and time using UTC epoch seconds at which the content should be restored. |
| `--backup-source` | path | Defines which directory contains the backup files.All relevant `.cargo` files must be directly in the specified folder (including the manifest, index and archive chunks). |
| `--delete-missing` | boolean | Allows deleting the files from the target directory that are matching the backup source patterns but are not present in the backup increment which is being restored. Default: false (off). |
| `--dry-run` | boolean | Only simulates file operations if provided. Default: false (off). |
| `--include-path` | archive path | Path of the file or directory which should be restored from the backup. Optional. If not provided, all files should be restored. The path defined here must use the original path where the files were at the time of the backup. |
| `--key-alias` | string | The alias of the key inside the P12 store containing the key decryption key. Default: default |
| `--key-store` | path | Defines where the P12 key store containing the key decryption key can be found. Required only if the backup was encrypted. |
| `--prefix` | string | Defines the prefix of the backup files inside the backup directory. |
| `--target-mapping` | from_dir=to_dir (mapping) | Defines where the files should be restored to by defining mappings that can specify which from_dir of the backup source should be restored to which to_dir (as if the two were equivalent). Optional.. The from_dir must use the path according to the backup's format, while the to_dir side should specify a folder on the current file system, therefore using valid paths on the restore FS. The option can be repeated, defining multiple mappings as a result. |
| `--threads` | integer | Sets the number of threads to use. Default: 1 |
