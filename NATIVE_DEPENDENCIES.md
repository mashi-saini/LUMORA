# Native dependencies in LUMORA v0.9.8 RC2

The Windows portable build includes the following native components. Version numbers come from the build environment and Windows file properties. The linked upstream sources describe the projects and their notices. Some binaries do not report an exact source revision.

| Component | Version or identification | License and notices |
| --- | --- | --- |
| [CPython](https://www.python.org/downloads/release/python-31210/) | 3.12.10 | [Python license](licenses/Python-3.12.10.txt) |
| [Expat](https://github.com/python/cpython/tree/v3.12.10/Modules/expat) and [libffi](https://github.com/python/cpython-bin-deps/tree/libffi-3.4.4) | Python XML parser and foreign function support | [Expat and libffi notices](licenses/Python-libraries.txt) |
| [OpenSSL](https://github.com/openssl/openssl/tree/openssl-3.0.16) | 3.0.16 | [OpenSSL license](licenses/OpenSSL-3.0.16.txt) |
| [PyAudioWPatch](https://github.com/s0d3s/PyAudioWPatch/tree/v0.2.12.9) and PortAudio | 0.2.12.9 and V19.7.0-devel | [Audio notices](licenses/Audio.txt) and [Apache 2.0](licenses/Apache-2.0.txt) |
| [Qt, PySide6 and Shiboken6](THIRD_PARTY_SOURCES.md) | 6.12.1 | [LGPL v3](licenses/LGPL-3.0.txt) and [GPL v3](licenses/GPL-3.0.txt) |
| [Mesa llvmpipe](https://github.com/qt/qtdoc/blob/v6.12.1/doc/src/legal/licenses.qdoc) | Qt software renderer for Windows, `opengl32sw.dll` | [MIT and Boost notices](licenses/Mesa-llvmpipe.txt) |
| [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) | Bundled numerical library, `libscipy_openblas64_*.dll` | [Package notices](THIRD_PARTY_NOTICES.txt) |
| [Microsoft Visual C++ runtime](https://learn.microsoft.com/en-us/cpp/windows/redistributing-visual-cpp-files) | MSVCP and VCRUNTIME files, 14.40 through 14.44 | Microsoft redistribution terms |

## Audio source reference

The [PyAudioWPatch 0.2.12.9 build notes](https://github.com/s0d3s/PyAudioWPatch/blob/v0.2.12.9/portaudio_v19/README.md) identify [PortAudio commit 8b6d16f](https://github.com/PortAudio/portaudio/commit/8b6d16f26ad660e68a97743842ac29b939f3c0c1). The runtime reports the revision as unknown, so the exact compiled revision remains unconfirmed.

See [Third-party sources](THIRD_PARTY_SOURCES.md) for source archive checksums and instructions for replacing Qt libraries.
