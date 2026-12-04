# Installing

Every [release](https://github.com/YadeWira/bcm-ex/releases/latest) has one
archive per platform. Each holds a single `bcm` executable (`bcm.exe` on
Windows), statically linked against libsais, plus the README, `AUTHORS`,
`NOTICE` and the licenses, in a folder named after the archive.
Nothing else is needed.

| Archive | Platform |
| --- | --- |
| `bcm-ex-2.2.1-linux-x86_64.tar.gz` | Linux x86_64 |
| `bcm-ex-2.2.1-linux-i386.tar.gz` | Linux i386 |
| `bcm-ex-2.2.1-linux-arm64.tar.gz` | Linux ARM64 |
| `bcm-ex-2.2.1-windows-x64.zip` | Windows 7 SP1 or newer, 64 bits |
| `bcm-ex-2.2.1-windows-x86.zip` | Windows 7 SP1 or newer, 32 bits |
| `bcm-ex-2.2.1-macos-arm64.tar.gz` | macOS on Apple silicon |
| `SHA256SUMS` | the SHA-256 of each archive |

All of them write the same bytes; see [Platforms](Platforms).

## Linux

```sh
sha256sum -c --ignore-missing SHA256SUMS     # in the folder with the archive and SHA256SUMS
tar xzf bcm-ex-2.2.1-linux-x86_64.tar.gz
sudo install -m 755 bcm-ex-2.2.1-linux-x86_64/bcm /usr/local/bin/
```

## Windows

Check the archive in PowerShell and compare with the line in `SHA256SUMS`:

```powershell
Get-FileHash bcm-ex-2.2.1-windows-x64.zip -Algorithm SHA256
```

Unzip it and put `bcm.exe` in a folder on `PATH`. It needs no installer and
no runtime: it imports only `KERNEL32.dll` and `msvcrt.dll`.

## macOS

```sh
shasum -a 256 -c --ignore-missing SHA256SUMS
tar xzf bcm-ex-2.2.1-macos-arm64.tar.gz
cd bcm-ex-2.2.1-macos-arm64
xattr -d com.apple.quarantine bcm            # the binary is not signed
```

## Check the install

```sh
bcm -V                                      # bcm-ex 2.1.1 (writes BCM2, reads BCM 1.x, libsais 2.12.2)
bcm -f /etc/hosts /tmp/hosts.bcm && bcm -t /tmp/hosts.bcm && echo intact
```

A built-in `selftest` command is planned with the common c-ex command line.
To build from source instead, see [Building](Building).
