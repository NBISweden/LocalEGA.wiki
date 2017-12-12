User Authentication
==============

* (U.0) User population from Central EGA to LocalEGA
* (U.1) User does not exist
* (U.2) User does not have rights to access this LocalEGA instance because he's a user of another LocalEGA instance
* (U.3) User account has expired -> forward an error message to a user
* (U.4) User authentication failed: password or SSH-key -> forward an error message to a user
* (U.5) User authentication succeeds but user inbox not created: SSH/SFTP access denied -> forward an error message to LocalEGA administrator
* (U.6) Database connection fails, so user information is not available -> forward an error message to LocalEGA administrator
* (U.7) Successful authentication

File Uploading and Ingestion
==============

* (F.0) User uploads the file successfully
* (F.1) User applies the wrong encryption protocol (ie not OpenPGP) -> forward an error message to a user
* (F.2) User uses the wrong GPG key or sends it to the wrong LocalEGA -> forward an error message to a user
* (F.3) Ingestion starts but inbox not created -> forward an error message to LocalEGA administrator
* (F.4) Ingestion starts but file not found in inbox -> forward an error message to LocalEGA administrator
* (F.5) File found but its checksum doesn't match with the supplied one -> forward an error message to LocalEGA administrator
* (F.6) File found but its checksum doesn't match with the companion file -> forward an error message to LocalEGA administrator
* (F.7) File found, no checksum supplied and no companion file -> forward an error message to a user
* (F.8) File found, its checksum is correct but the GPG decryption fails -> forward an error message to LocalEGA administrator
  > To be expanded, e.g.: keyserver communication fails (server is down, SSL encryption channel is not set up, etc.); GPG key not found, GPG key not unlocked, etc.
* (F.9) File found, its checkusum is valid, the GPG decryption succeed but the checksum of the decrypted doesn't match with the supplied one -> forward an error message to a user
* (F.10) File found, ..., but the checksum of the decrypted doesn't match with the companion file -> forward an error message to a user
* (F.11) File found, ..., but re-encryption fails -> forward an error message to LocalEGA administrator
  > To be expanded, e.g.: key is not found.
* (F.12) Re-encryption failure due shortage in the staging area -> forward an error message to LocalEGA administrator
  > To be expanded, e.g.: disk is full, mount failed, etc.
* (F.13) Moving to staging area failed -> forward an error message to LocalEGA administrator
  > To be expanded, e.g.: vault listener is down, vault disk is full, staging area mount failed, etc.
* (F.14) Verification of the copied file in the vault failed -> forward an error message to LocalEGA administrator
  > To be expanded, e.g.: the file was not fully copied, so its checksum failed (calculated at the re-encryption step)
* (F.15) Database connection failed, so information about the file is not available -> forward an error message to LocalEGA administrator

Robustness
==============

* (R.1) Everything works after a system reboot (manually or power outage)
* (R.2) Some components are restarted (especially the database, but also the ingestion workers or the vault)
* (R.3) Stress tests:
  - (R.3a) ingesting a big file
  - (R.3b) ingesting many files
