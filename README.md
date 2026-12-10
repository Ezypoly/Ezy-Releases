# Ezy Releases

Public downloads for the Ezy tools. The source code lives in private
repositories; this repository carries only the archives that are published on
the [Ezy Utilities site](https://ezypoly.github.io/EzySites/), together with
their checksums.

## Downloads

| Tool | Version | Download | SHA-256 |
| --- | --- | --- | --- |
| EzyVoice Dictation | 1.4.1 | [EzyVoice-v1.4.1-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezyvoice-v1.4.1/EzyVoice-v1.4.1-win-x64.zip) | `6a1d3dfdee3cce8de5605e4ae0db1c9b1a3a2ed348ade77f44c9985cc7224442` |
| Ezy Cursor | 7.0.0 | [EzyCursor-v7.0.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezycursor-v7.0.0/EzyCursor-v7.0.0-win-x64.zip) | `e3c7d43cb3368e08d290a7e7e066912f1624f4eba0e107022acf9f5e09828cc8` |
| Ezy Key Cast | 1.2.0 | [EzyKeyCast-v1.2.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezykeycast-v1.2.0/EzyKeyCast-v1.2.0-win-x64.zip) | `1f9b267710f5e6df44af1921dbb881d17c54a21d313191ecc07f1df760a718d6` |
| Ezy Screenshot Frame | 1.2.0 | [EzyScreenshotFrame-v1.2.0-win-x64.zip](https://github.com/Ezypoly/Ezy-Releases/releases/download/ezyscreenshotframe-v1.2.0/EzyScreenshotFrame-v1.2.0-win-x64.zip) | `07a6e4d02cba9644014c09861cb40d87771aa59172d62fd47be363f5905b6025` |

Every archive is portable: unpack it to a writable folder and run the `.exe`.
Nothing is installed system-wide, and settings stay next to the program.

## Requirements

| Tool | Needs |
| --- | --- |
| EzyVoice Dictation | Windows x64; speech models are downloaded on first use |
| Ezy Cursor | Windows x64, .NET 8 Desktop Runtime (the launch dialog offers the download) |
| Ezy Key Cast | Windows 10/11, no runtime: C++/Win32 build |
| Ezy Screenshot Frame | Windows x64, .NET 10 Desktop Runtime (the launch dialog offers the download) |

## Verifying a download

Windows PowerShell:

```powershell
Get-FileHash .\EzyCursor-v7.0.0-win-x64.zip -Algorithm SHA256
```

Compare the result with the SHA-256 column above or with the `SHA256SUMS.txt`
attached to the same release, which lists the hash of the executable inside the
archive.

## How releases are tagged

Each tool uses its own tag prefix and keeps its own release history, so a new
build of one tool never hides another:

| Tool | Tag example |
| --- | --- |
| EzyVoice Dictation | `ezyvoice-v1.4.0` |
| Ezy Cursor | `ezycursor-v7.0.0` |
| Ezy Key Cast | `ezykeycast-v1.2.0` |
| Ezy Screenshot Frame | `ezyscreenshotframe-v1.2.0` |

Older builds stay available under [Releases](https://github.com/Ezypoly/Ezy-Releases/releases)
and keep working through their permanent download links.
