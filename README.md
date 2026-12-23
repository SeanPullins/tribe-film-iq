# Tribe Film IQ
Mechanicsburg varsity football film room and historical archive, 2022–2026.
 
## Deploy
Enable GitHub Pages using the main branch and root folder. Open the Pages URL over HTTPS in a current browser. The unlock page uses Web Crypto to derive an AES-256-GCM key from the coach password (PBKDF2-SHA256, 600,000 iterations, unique salt). The archive is encrypted before being uploaded. The password itself is not stored in Git. All decryption occurs on the coach's device. The application template has no student data.

This is a shared-password encrypted archive, not an individual-account or server-side access control system. Anyone who has the password can decrypt the archive; if it is shared or lost, republish a newly encrypted archive with a new password. Previous ciphertext snapshots may remain in Git history. Keep the password outside this repository. The password does not protect tags or video on an unlocked device; tags live in local browser storage and video is selected locally. No trained AI football recognition model is included; motion detection suggests clip windows.

## Files
- `index.html`: password unlock screen
- `app.template.html`: coach application source without the archive
- `archive.enc.json`: authenticated encrypted archive
