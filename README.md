# Cadence AI — Official Android Releases

Binary distribution repository for **Cadence AI** Android releases.

## Latest Release: v1.0.0 (2026-12-30)

- **Application ID:** `com.cadence.interview`
- **Version:** `1.0.0` (versionCode `2`)
- **Compatibility:** Android 7.0+ (minSdk `24`, targetSdk `36`)
- **Download:** [Cadence-AI-1.0.0.apk](https://github.com/Niru-re/cadence-releases/releases/download/v1.0.0/Cadence-AI-1.0.0.apk)
- **File Size:** 24,689,372 bytes (23.55 MB)
- **APK SHA-256:** `A61F994EF380DD9B889C56D872051C0F49284EA01A4B59582E438D5CBAD1A58B`
- **Signing Certificate SHA-256:** `a30488cbe2f94456b82aea7e3b2decf83731488f8c8c230b224caa200f652804`

## Installation Instructions

1. Download **Cadence-AI-1.0.0.apk** from the [v1.0.0 GitHub Release](https://github.com/Niru-re/cadence-releases/releases/tag/v1.0.0) (or via [Cadence Downloads](https://cadence-api-z520.onrender.com/download)).
2. Open the downloaded `.apk` file on your Android device.
3. If prompted by Android, allow your browser or Files app to **Install unknown apps** for this installation.
4. Confirm installation and launch **Cadence**.

> Note: If you previously installed an unsigned or debug developer build, Android requires uninstalling the debug package first because release builds use a different signing certificate.

## Verify APK Integrity

Linux / macOS:
```bash
sha256sum -c SHA256SUMS.txt
```

Windows PowerShell:
```powershell
(Get-FileHash .\Cadence-AI-1.0.0.apk -Algorithm SHA256).Hash
# Expected: A61F994EF380DD9B889C56D872051C0F49284EA01A4B59582E438D5CBAD1A58B
```
