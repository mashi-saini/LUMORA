<!-- LUMORA-DOWNLOAD-START -->
<div align="center">

[![Download LUMORA](https://img.shields.io/badge/DOWNLOAD_LUMORA-WINDOWS-8B5CF6?style=for-the-badge&logo=windows)](https://github.com/mashi-saini/LUMORA/releases/download/v0.9.8-rc3/LUMORA_Portable_v0.9.8_RC3.zip)

**Free | Windows 10/11 | 64-bit | 52.26 MiB**

[Download ZIP directly](https://github.com/mashi-saini/LUMORA/releases/download/v0.9.8-rc3/LUMORA_Portable_v0.9.8_RC3.zip)

No account, installer or Python required.

</div>
<!-- LUMORA-DOWNLOAD-END -->

## LUMORA v0.9.8 RC3 for Windows

**Download `LUMORA_Portable_v0.9.8_RC3.zip` (52.26 MiB)** from the RC3 **Assets** section on [GitHub Releases](https://github.com/mashi-saini/LUMORA/releases). This is the only file needed to run LUMORA on 64-bit Windows 10 or 11. Python is included.

### Get started

1. Right-click the ZIP and choose **Extract All**. Use a new folder, especially if you tried the earlier beta.
2. Keep the entire `_internal` folder beside `LUMORA.exe`. Open `LUMORA.exe` from the extracted folder.
3. Start a track in Spotify Desktop or another compatible player. Connect to the internet for online lyrics.
4. Press **F8** to restore desktop lyrics or **F11** to toggle full screen.

This release candidate includes synchronized multilingual lyrics, pronunciation support, artwork-based ambient colours and audio visualization. Lyrics timing varies by track. YouTube Music support is limited.

### Check your download

The app is unsigned. To check the ZIP, open PowerShell in the download folder and run the following command.

```powershell
(Get-FileHash -LiteralPath '.\LUMORA_Portable_v0.9.8_RC3.zip' -Algorithm SHA256).Hash
```

Compare the result with `SHA256SUMS_RC3.txt` or the list below. Letter case does not matter. If the values differ, stop and download a fresh copy.

### Third-party software

LUMORA is free for personal, non-commercial use. It uses Qt, PySide6 and Shiboken6 under the GNU LGPL v3. You may replace these libraries with compatible versions and debug your changes. Third-party components retain their own license terms.

Download `LUMORA_RC2_ThirdParty_Notices.zip` for license texts, notices, source references and instructions for replacing the libraries. The four source archives are available separately in Assets.

- **Qt 6.12.1** - `qt-everywhere-src-6.12.1.tar.xz`
- **PySide6 and Shiboken6 6.12.1** - `pyside-setup-everywhere-src-6.12.1.tar.xz`
- **certifi** - `certifi-2026.11.20.tar.gz`
- **uroman** - `uroman-1.3.1.1.tar.gz`

This project uses the universal romanizer software 'uroman' written by Ulf Hermjakob, USC Information Sciences Institute (2015-2020).

<details>
<summary>SHA-256 checksums for all seven release files</summary>

```text
e8b7024d816a4c3149ab7dc374e77c8543a4e9ea226df03a07272d2b5fa8bbd8  LUMORA_Portable_v0.9.8_RC3.zip
36414a93e4b93ad89965e80e093457e2e8d3ab7c0e5d5aa99717574a21115eab  SHA256SUMS_RC3.txt
a95f54f500a998f72a9a126d8d34293ed894f5d1f15543e581a31b6d7c604e0a  LUMORA_RC2_ThirdParty_Notices.zip
cedb7a6dd4aec5d1c9d03df46028a523c9a274869528a6f3041667f47d14966f  qt-everywhere-src-6.12.1.tar.xz
0aa1cc6fccad1a3d326c01a793597d2c7cc9c81a9da2c2dd37e5d0bab04f2300  pyside-setup-everywhere-src-6.12.1.tar.xz
af1cb240a8133f105aa52684a3a3258339d7f2fd0bd4e2812698ff5cf5588c4e  certifi-2026.11.20.tar.gz
6aaf2d5265f24f15201cbbf92c86720b2b804ac53294ce43a3307fcd242387d5  uroman-1.3.1.1.tar.gz
```

</details>

[Report a problem](https://github.com/mashi-saini/LUMORA/issues/new?template=bug_report.md)


