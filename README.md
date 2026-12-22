# MSGC PPM Inspection

Offline inspection app for MSGC preventive-maintenance visits. Runs in Chrome on the maintenance tablets; no sign-in.

- **No client data in this repository.** Site registers (assets, last-visit findings) are in a private site file that is loaded once on each tablet with *Load site file*.
- All visit data, photos and signatures stay on the tablet. At the end of a visit the technician sends the Word reports, the Visit Summary and a backup file.

Install on a tablet: open the GitHub Pages link in Chrome, then menu → *Add to home screen*.
Release: replace `index.html`, bump `VERSION` in `sw.js`.


## Contract site lists (v2.0)
The contract site lists are built into the app **encrypted** (AES-256-GCM, key derived from the MSGC password with PBKDF2-SHA256, 310,000 rounds). They cannot be read without the password. Each tablet enters the password once on the home screen; later app versions with updated site lists open automatically on that tablet. If the password is changed, tablets ask for the new one. The password is never stored in this repository.
