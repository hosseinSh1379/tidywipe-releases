# TidyWipe Desktop — downloads

This repository hosts the official **TidyWipe Desktop** installers as GitHub Releases. It contains release
documentation only; the application's source code is not published here.

- Website: https://tidywipe.app
- Download page (same files, with a mirror): https://tidywipe.app/download
- Latest release: https://github.com/hosseinSh1379/tidywipe-releases/releases/latest

TidyWipe finds caches, build leftovers and unused files on your computer, shows what each item is and how safe it is
to remove, and removes nothing without a preview and your confirmation.

## Files in each release

| File | For |
|---|---|
| `TidyWipe-<version>-windows-x64.msi` | Windows 10 / 11, 64-bit. Installs per user; no administrator rights needed. |
| `TidyWipe-<version>-linux-x64.deb` | Debian, Ubuntu and derivatives (x86_64) |
| `TidyWipe-<version>-linux-x64.rpm` | Fedora, RHEL and compatible (x86_64) |
| `TidyWipe-<version>-linux-x64.tar.gz` | Any 64-bit desktop Linux (portable, no installation) |
| `SHA256SUMS` | SHA-256 checksums of the files above |

The Java runtime is included; nothing else needs to be installed.

## Verify your download

Download `SHA256SUMS` together with the package, then:

```sh
# Linux
sha256sum --ignore-missing -c SHA256SUMS
```

```powershell
# Windows (PowerShell): compare with the line for the .msi in SHA256SUMS
Get-FileHash .\TidyWipe-<version>-windows-x64.msi -Algorithm SHA256
```

The same checksums are shown on https://tidywipe.app/download.

## Signing status

- The Windows installer is **not code-signed** yet, so Windows SmartScreen may show a warning. The Windows build is
  labelled beta until it has been verified on real Windows 10/11 machines.
- The Linux packages are **not GPG-signed**. Verify them with the SHA-256 checksums above.
- Updates are manual: install a newer release over the older one. Settings, history and license are kept.

## Server Agent

The open-source TidyWipe Server Agent lives in its own repository:
https://github.com/hosseinSh1379/tiywipe-server-agent

## Support

Report problems through the contact page: https://tidywipe.app/contact
