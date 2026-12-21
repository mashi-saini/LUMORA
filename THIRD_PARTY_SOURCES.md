# Third-party sources for LUMORA v0.9.8 RC2

These downloads are for studying, rebuilding or modifying third-party libraries. You can run LUMORA with the Windows portable ZIP alone.

## Source archives

Choose the exact filename below. The Qt links open the publisher's mirror list with file sizes, hashes and download links. On PyPI, choose the source distribution.

| Component | Source download | License |
| --- | --- | --- |
| Qt 6.12.1 | [qt-everywhere-src-6.12.1.tar.xz](https://download.qt.io/official_releases/qt/6.12/6.12.1/single/qt-everywhere-src-6.12.1.tar.xz.mirrorlist) | [LGPL v3](licenses/LGPL-3.0.txt) for the Qt libraries used here |
| PySide6 and Shiboken6 6.12.1 | [pyside-setup-everywhere-src-6.12.1.tar.xz](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/pyside-setup-everywhere-src-6.12.1.tar.xz.mirrorlist) | [LGPL v3](licenses/LGPL-3.0.txt) |
| certifi 2026.11.20 | [certifi-2026.11.20.tar.gz](https://pypi.org/project/certifi/2026.11.20/#files) | [MPL 2.0](licenses/MPL-2.0.txt) |
| uroman 1.3.1.1 | [uroman-1.3.1.1.tar.gz](https://pypi.org/project/uroman/1.3.1.1/#files) | [uroman notice](THIRD_PARTY_NOTICES.txt) |

Compare each download with the matching entry in [SOURCE_SHA256SUMS.txt](SOURCE_SHA256SUMS.txt). These hashes identify the upstream archives. For additional source references, see [Native dependencies](NATIVE_DEPENDENCIES.md).

This project uses the universal romanizer software 'uroman' written by Ulf Hermjakob, USC Information Sciences Institute (2015-2020).

## Replacing Qt libraries in the Windows portable build

LUMORA uses Qt, PySide6 and Shiboken6 under the GNU Lesser General Public License version 3. The distribution includes the [LGPL v3](licenses/LGPL-3.0.txt) and [GPL v3](licenses/GPL-3.0.txt) texts. These components are separate from LUMORA's proprietary application code.

You may modify and replace the LGPL-covered libraries and reverse-engineer the combined application to debug those modifications. The [LUMORA license](LICENSE.txt) preserves these rights.

1. Exit LUMORA from the system tray. Make a copy of the complete extracted folder so you can keep the original build intact.
2. In the copy, locate `_internal\PySide6` and `_internal\shiboken6`. The Qt DLLs and plugins are under the PySide6 directory.
3. Replace the relevant files with an interface-compatible build for 64-bit Windows. Preserve the paths and filenames. Match the Qt plugin interfaces and the Python 3.12 runtime when replacing bindings.
4. Start the copy of `LUMORA.exe`. To revert, close it and return to the original folder.
