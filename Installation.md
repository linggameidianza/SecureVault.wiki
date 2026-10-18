# Installation

## From the Releases page (recommended)
1. Open the [Releases page](https://github.com/linggameidianza/SecureVault/releases) and download `SecureVault-vX.Y.Z.apk`.
2. Open the file on an Android 8.0+ phone.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Launch SecureVault and unlock it with your fingerprint/biometric or device screen lock.

The release APK is signed with the project's release key, so a newer build installs over a previous SecureVault without uninstalling.

## From GitHub Actions
Every push also builds an APK via GitHub Actions. Download it from the **Actions → Artifacts** tab if you want the very latest build.

## Build it yourself
See [[Building from Source]].

## Requirements
- Android 8.0 (API 26) or newer.
- A device screen lock (PIN, pattern, password) or an enrolled biometric. SecureVault uses it to unlock the vault's encryption key, so a device lock is required to protect your data.
