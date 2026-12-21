<!-- LUMORA-DOWNLOAD-START -->
<div align="center">

[![Download LUMORA](https://img.shields.io/badge/DOWNLOAD_LUMORA-WINDOWS-8B5CF6?style=for-the-badge&logo=windows)](https://github.com/mashi-saini/LUMORA/releases/download/v0.9.8-rc3/LUMORA_Portable_v0.9.8_RC3.zip)

**Free | Windows 10/11 | 64-bit | 52.26 MiB**

[Download ZIP directly](https://github.com/mashi-saini/LUMORA/releases/download/v0.9.8-rc3/LUMORA_Portable_v0.9.8_RC3.zip)

No account, installer or Python required.

</div>
<!-- LUMORA-DOWNLOAD-END -->

# Install LUMORA on Windows

LUMORA v0.9.8 RC3 runs on 64-bit Windows 10 and 11. Python is included.

## Choose the right file

RC3 is in private testing. If you have access to the [release](https://github.com/mashi-saini/LUMORA/releases), look for **LUMORA_Portable_v0.9.8_RC3.zip** (54,790,224 bytes). A draft may only be visible to maintainers. The older beta has a different filename and checksum.

The source archives and license files are separate downloads. You only need the portable ZIP to run the app.

## Check the ZIP

LUMORA is unsigned. Use a trusted download and compare its SHA-256 with the entry for the same filename in [SHA256SUMS.txt](../SHA256SUMS.txt). Open PowerShell in the folder containing the ZIP and run the following command.

```powershell
(Get-FileHash -LiteralPath '.\LUMORA_Portable_v0.9.8_RC3.zip' -Algorithm SHA256).Hash
```

Uppercase and lowercase letters are equivalent. If the values differ, discard the download and obtain a fresh copy. A matching checksum confirms the file contents. It does not verify the publisher's identity.

## Start listening

1. Right-click the ZIP and select **Extract All**. Choose a new folder.
2. Open the extracted folder. Keep `LUMORA.exe` and the entire `_internal` folder together.
3. Double-click `LUMORA.exe` and play a track in Spotify Desktop or another compatible player. Online lyrics require internet access.
4. Press **F8** to restore desktop lyrics or **F11** to switch full-screen mode.

If the app fails to start, see [Troubleshooting](TROUBLESHOOTING.md).

## Remove LUMORA

Exit LUMORA from the system tray, then delete the extracted folder. Saved preferences may remain on your computer.

[Third-party sources and library replacement](../THIRD_PARTY_SOURCES.md)

