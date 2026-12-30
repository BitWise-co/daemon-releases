# Daemon downloads

<a href="https://daemon.bitwise0x.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://daemon.bitwise0x.com/og-night.png">
    <img src="https://daemon.bitwise0x.com/og.png" alt="Daemon. It lives on the edges of your screen. Talks, plays, has your back" width="600">
  </picture>
</a>

It lives on the edges of your screen. Talks, plays, has your back.

Installers for [Daemon](https://daemon.bitwise0x.com) on macOS, Windows, Linux and Chromebook.

Each version's release holds every installer and a `SHA256SUMS` file with their checksums, with the files the app updates itself from. The `models` pre-release holds the speech models the app downloads. The site's [Download page](https://daemon.bitwise0x.com/download) picks the right file for a computer.

| Platform | File | Install |
|---|---|---|
| macOS, Apple silicon and Intel | `Daemon-<version>-universal.dmg` | open the image and drag Daemon to Applications |
| Windows x64 | `Daemon.Setup.<version>.exe` | run it; SmartScreen asks once |
| Linux x64 and arm64 | `Daemon-<version>-<x86_64 or arm64>.AppImage` | `chmod +x`, then run it |
| Debian and Ubuntu | `Daemon-<version>-<amd64 or arm64>.deb` | `sudo apt install ./Daemon-<version>-<arch>.deb` |
| Chromebook | the `.deb` for its CPU | turn Linux on once in ChromeOS's settings, then open the file in Files and pick Install with Linux |

The macOS build is signed and notarized. The Windows and Linux builds are unsigned.

To check a download, compare its SHA-256 with the line for it in `SHA256SUMS`:

```sh
shasum -a 256 Daemon-<version>-universal.dmg
```
