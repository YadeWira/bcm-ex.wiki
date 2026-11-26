# Compatibility

The promise of this line is one sentence long: **a `.bcm` file is a `.bcm`
file**. Anything that writes the format writes the same bytes, and anything
that reads it accepts the same bytes.

## What is guaranteed

- **bcm-ex writes what BCM 1.65 writes.** For the same input and the same block
  size, the output is byte-for-byte identical.
- **Both read each other.** A file from bcm-ex decodes with `bcm` 1.65 and the
  other way round, including files compressed with `-b100`.
- **No format version bump.** The four-byte magic is still `BCM!` and there is
  no version field to interpret: the stream bcm-ex writes is the stream 1.65
  defined, so older decoders keep working by construction.

## How it is checked

`tests/check-compat.sh` regenerates a corpus of inputs with every interesting
shape — empty, one byte, text, a long run, all 256 symbols, incompressible
random — compresses each at `-b1` and compares the result with **size and MD5
recorded from the official `bcm.exe` 1.65**. Those values must never be
updated:

```console
$ sh tests/check-compat.sh ./bcm
all 21 compatibility checks passed (byte-identical to BCM 1.65)
```

A failure there means the format changed, and the script says so.

The values were produced with
[bcm.exe 1.65](https://github.com/FS-make-simple/bcm/releases/download/1.65/bcm.exe)
under wine. Independently, a 120,000,000-byte file compressed with `-b100` was
compared with the same `bcm.exe`: identical.

`tests/check-libsais.sh` covers the other half of the risk. BCM 1.65 linked
`libsais` 2.2.0 and bcm-ex vendors 2.12.2, which is only safe because the BWT
those versions construct is the same; the script checks that directly instead
of assuming it, so a future update of libsais says immediately whether the
stream would change.

`tests/check-cross.sh` checks that this holds across builds: the Windows
binaries, the i386 one and the ARM64 one all compress a sample to the same MD5
as the native build, and each of them decodes it.

## What did change

Nothing in the stream. Everything else:

| | BCM 1.65 | bcm-ex |
| --- | --- | --- |
| `libsais` | 2.2.0, `-lsais` from the system | 2.12.2, vendored and static |
| Linux x86 / x86_64 / ARM64 | source tarball, build took work | built and tested |
| Windows x86 / x64 | one prebuilt `.exe`, MSVC project | mingw-w64, Windows 7 SP1+, both widths |
| macOS arm64 | — | built and tested |
| Files > 2 GB on 32-bit | `fseeko64`/`stat64` not portable | 64-bit offsets everywhere |
| Damaged input | read `ptr[-1]`, crash on Windows | reported, exit 1 |
| Standard input / output | — | `-` |
| Verify without writing | — | `-t` |
| `--help`, `--version` | — | `-h`, `-V` |
| Input timestamps copied | yes, `exit(1)` if that fails | yes, warning if that fails |

The block size range and the messages for a bad `-b` are 1.65's, so a script
that relies on them keeps working. `-9` and the other level numbers are still
accepted and ignored, because 1.65 accepted them and ignored them too.

## Upstream

The `master` branch is BCM 1.65 as published, with these changes on top. The
upstream repository is kept as a remote (`upstream`), so new commits there can
be merged; the tests are what decide whether a merge is safe.
