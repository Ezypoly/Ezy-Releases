# Ezy Releases

Public downloads for the Ezy tools. The source code lives in private
repositories; this repository carries only the archives that are published on
the [Ezy Utilities site](https://ezypoly.github.io/EzySites/), together with
their checksums.

## Downloads

| Tool | Version | Download | SHA-256 |
| --- | --- | --- | --- |
| EzyVoice Dictation | 1.4.2 | [EzyVoice-v1.4.2-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezyvoice-v1.4.2/EzyVoice-v1.4.2-win-x64.zip) | `f9ef2323e347491a299fb303b3e2b92082dd83b0bc956bd37065ba68a5a34326` |
| Ezy Cursor | 7.1.0 | [EzyCursor-v7.1.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezycursor-v7.1.0/EzyCursor-v7.1.0-win-x64.zip) | `c1e628306336c51c6920673a0879793e485bad703d7e1aeb8b8244d1e025ab5f` |
| Ezy Key Cast | 1.3.0 | [EzyKeyCast-v1.3.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezykeycast-v1.3.0/EzyKeyCast-v1.3.0-win-x64.zip) | `fcd5f173d33cd57bb9dd1516b58b6ad9a2f3cf1f2497cd4eea6a418a011da605` |
| Ezy Screenshot Frame | 1.3.0 | [EzyScreenshotFrame-v1.3.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezyscreenshotframe-v1.3.0/EzyScreenshotFrame-v1.3.0-win-x64.zip) | `ced9065b6c763954e94bdd1b659422e031eea2164d7383a180b28948b89339fc` |
| Ezy Image Sorter | 0.6.0 | [EzyImageSorter-v0.6.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezyimagesorter-v0.6.0/EzyImageSorter-v0.6.0-win-x64.zip) | `8e0a75521503dfd2d0bbc8be0c4a85aa67284fe87864220d835427b3524b71f9` |
| Ezy CG Soft Migrator | 1.8.1 | [EzyCGMigrator-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezycgsoftmigrator-v1.8.1/EzyCGMigrator-win-x64.zip) | `f81ac700920586e2c2a49fe580c8b7bc3525e327f5e3c8bda73e8359734a2b65` |

Ezy Cursor 7.1.0, Ezy Screenshot Frame 1.3.0 and Ezy Key Cast 1.3.0 update
themselves from these releases on launch after verifying the download. The
links below remain for manual installs.

Every archive is portable: unpack it to a writable folder and run the `.exe`.
Nothing is installed system-wide, and settings stay next to the program.

## Requirements

| Tool | Needs |
| --- | --- |
| EzyVoice Dictation | Windows x64; speech models are downloaded on first use |
| Ezy Cursor | Windows x64, .NET 8 Desktop Runtime (the launch dialog offers the download) |
| Ezy Key Cast | Windows 10/11, no runtime: C++/Win32 build |
| Ezy Screenshot Frame | Windows x64, .NET 10 Desktop Runtime (the launch dialog offers the download) |
| Ezy Image Sorter | Windows 10/11 x64; no runtime: portable PyInstaller bundle |

## Verifying a download

Windows PowerShell:

```powershell
Get-FileHash .\EzyCursor-v7.1.0-win-x64.zip -Algorithm SHA256
```

Compare the result with the SHA-256 column above (the archive hash). Each
release also attaches `SHA256SUMS.txt`: for Ezy Cursor, Ezy Screenshot Frame, Ezy
Key Cast and Ezy Image Sorter it lists the hash of the executable inside the
archive; for EzyVoice Dictation it lists the archive itself.

## How releases are tagged

Each tool uses its own tag prefix and keeps its own release history, so a new
build of one tool never hides another:

| Tool | Tag example |
| --- | --- |
| EzyVoice Dictation | `ezyvoice-v1.4.0` |
| Ezy Cursor | `ezycursor-v7.1.0` |
| Ezy Key Cast | `ezykeycast-v1.3.0` |
| Ezy Screenshot Frame | `ezyscreenshotframe-v1.3.0` |
| Ezy Image Sorter | `ezyimagesorter-v0.6.0` |

Older builds stay available under [Releases](https://github.com/Ezypoly/Ezy-Releases/releases)
and keep working through their permanent download links.
