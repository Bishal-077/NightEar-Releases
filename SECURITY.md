# Security & Verification Policy

## Verifying NightEar APK Integrity
Every official build published in this repository is signed with the same persistent release key using **APK Signature Scheme v2 & v3** and accompanied by a SHA-256 checksum in `README.md` and `CHANGELOG.md`.

To verify a downloaded APK locally:
```bash
sha256sum NightEar.apk
```
Compare the output against the checksum listed for **v1.3.0**:
```
c558137a65ccb1cb9c1514eea88a59a68179e6e87d311414969b13fd7334f401
```

## OTA Update Security
- NightEar enforces **HTTPS-only** connections (including across redirects) when fetching `version.json` and downloading APKs.
- Downloaded packages are served exclusively from app-private cache via a restricted read-only `ContentProvider` (`ApkFileProvider`) that rejects arbitrary paths.
- Android validates matching APK signing keys before applying any update over an existing installation.

## Reporting Issues
If you discover a bug or security concern, please open an issue on this repository without sharing sensitive personal data.
