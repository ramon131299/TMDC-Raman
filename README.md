# TMDC Raman

Desktop app (Windows) for calibrating, fitting and identifying Raman spectra of transition-metal dichalcogenides (WS2, WSe2, MoS2, …): neon-lamp or Si-peak calibration, joint Voigt deconvolution across lasers and repeats, batch fitting with review, hand-editable peaks and literature-based peak assignments.

This repository only hosts the released app. Download the newest version under **[Releases](../../releases/latest)**.

## Install

1. Download `TMDC-Raman-<version>-Windows-x64.zip` from the latest release.
2. Extract the whole zip and run `TMDC Raman\TMDC Raman.exe`. Nothing else needs installing.
3. Windows may show "Windows protected your PC" the first time (the app is not code-signed): choose **More info → Run anyway**.

## Updates

The app checks for new versions at startup (Configuration → Check for updates at startup) or on demand (**Configuration → Check for updates…**). Updates are downloaded from this page, checked against the published SHA-256 checksum, and installed after a restart; the previous version is kept as a backup next to the app folder.
