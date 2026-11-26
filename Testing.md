# Testing

Four suites, each answering a different question. All of them run in CI on
every push and they need nothing but a POSIX shell and the binary under test
(Python 3 for the fuzzer).

```sh
make check                              # the first three below
sh tests/run-tests.sh ./bcm             # behaviour of the program
sh tests/check-libsais.sh               # the vendored BWT still matches
sh tests/check-compat.sh ./bcm          # reads BCM 1.65; writes BCM2
sh tests/fuzz-decoder.sh ./bcm 300      # damaged streams do not crash
sh tests/check-cross.sh                 # every cross build writes the same bytes
```

## `run-tests.sh`: the program behaves

Black-box checks on the binary you pass it, so the same script runs on Linux,
Windows and macOS, on a native binary and on a cross-built one.

- **Inputs of every shape**: empty, one byte, text, a long run, all 256 symbols,
  incompressible random, and a file full of CRLF and `0x1A`.
- **Round trip** on each of them, at the default block size and at `-b1` (which
  forces multi-block streams).
- **`-t`** accepts intact files and writes nothing.
- **The container**: the stream must start with `BCM2`, the method byte must be
  0, and the size must be in the expected range.
- **Damage is reported**: one flipped bit, a truncated stream and a foreign file
  must each exit 1.
- **The command line**: `-h`/`-V` exit 0, no arguments and unknown options exit 1,
  `-b0` and an absurd `-b` are rejected, `-9` is accepted, an existing output
  file is left alone when the answer is `n`, the derived output names work.
- **Pipes** when the shell can move binary data, which it cannot on MSYS: the
  script checks that first and says so instead of failing.

Currently 88 checks.

## `check-libsais.sh`: the BWT did not change

BCM 1.65 linked libsais 2.2.0; this line vendors 2.12.2. The stream only stays
identical because the BWT those versions construct is the same, so the script
compiles a small probe against the vendored source and checks the BWT of
`banana_bandana_banana` byte by byte. If libsais is ever updated, this says
whether the output can change before the compatibility suite does.

## `check-compat.sh`: reads everything 1.x wrote

Decodes the streams recorded in `tests/compat165/` — produced by the official
`bcm.exe` 1.65 — and requires the original bytes back, plus `-t` accepting
them. Then it checks that our own `BCM2` output round-trips, that the header is
what it claims, and that the x86 filter engages on a PE file and not otherwise.

```console
$ sh tests/check-compat.sh ./bcm
all 18 checks passed (reads BCM 1.65; writes BCM2)
```

The recorded streams stay in the repository so this needs neither wine nor a
copy of the original binary.

## `fuzz-decoder.sh`: nothing crashes

A valid stream is damaged in five ways — a flipped bit, a random byte,
truncation, a run of garbage, appended bytes — and each case must either be
rejected or decode to exactly the original data. A crash, a hang or a wrong file
accepted is a failure.

```console
$ sh tests/fuzz-decoder.sh ./bcm 300
300 damaged streams: 238 rejected, 62 accepted with the correct output, 0 crashes
```

Cases are accepted when the damage lands in bytes the format never reads (the
encoder's final padding, bytes after the end marker). The script checks that
those really decode to the original, so "accepted" can never mean "silently
wrong".

This is the test that found the `ptr[-1]` read. It runs in CI under
ASan+UBSan, where the same bug would be a hard error instead of a page fault
on one platform and a lucky CRC error on another.

## `check-cross.sh`: the format does not depend on the target

Builds every target the host has a toolchain for — Windows x64 and x86 with
mingw-w64, Linux i386, Linux ARM64 — runs each (under wine, qemu or natively),
and requires that all of them compress a sample to the same MD5 as the native
build and can decode it. Targets whose toolchain is absent are skipped with a
message, so it works on a laptop and in CI alike.

```console
$ sh tests/check-cross.sh
reference: 62c62dc7943a2737c20a7e05a567e4fc (1109 bytes)
...
all 8 cross-build checks passed (4 binaries built)
```

## What CI adds

- gcc and clang, and both with `-Werror`.
- ASan+UBSan: `-fsanitize=address,undefined -fno-sanitize-recover=all`.
- Linux i386 and Linux ARM64 on native runners.
- Windows x86 and x64 with mingw-w64, running the suite natively (so binary
  mode, 64-bit offsets and CRLF are exercised for real).
- macOS arm64.

## Reproducing the 1.65 reference values

The recorded sizes and MD5s come from the official release, not from this code:

```sh
curl -LO https://github.com/FS-make-simple/bcm/releases/download/1.65/bcm.exe
wine bcm.exe -b1 input.bcm    # then md5sum input.bcm
```

One extra check was done by hand and is not in the suite because it needs the
Windows binary: a 120,000,000-byte file compressed at `-b100` was compared byte
for byte with the same `bcm.exe` and was identical.
