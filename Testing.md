# Testing

Five suites, each answering a different question. All of them run in CI on
every push and they need nothing but a POSIX shell and the binary under test
(Python 3 for the fuzzer).

```sh
make check                              # the library, then the first three below
build/api-test                          # the library: raw blocks, threads, limits (since 2.3)
sh tests/run-tests.sh ./bcm             # behaviour of the program
sh tests/cli-tests.sh ./bcm             # the command line (since 2.2)
sh tests/check-libsais.sh               # the vendored BWT still matches
sh tests/check-compat.sh ./bcm          # reads BCM 1.65; writes BCM2
sh tests/fuzz-decoder.sh ./bcm 300 [M]  # damaged streams do not crash (M: model 0, 1, 2)
sh tests/check-cross.sh                 # every cross build writes the same bytes
```

## `run-tests.sh`: the program behaves

Black-box checks on the binary you pass it, so the same script runs on Linux,
Windows and macOS, on a native binary and on a cross-built one.

- **Inputs of every shape**: empty, one byte, text, a long run, all 256 symbols,
  incompressible random, and a file full of CRLF and `0x1A`.
- **Round trip** on each of them, at the default block size and at `-b1` (which
  forces multi-block streams), with each of the three models.
- **Each model's stream is pinned**: the digest of one `-m0`, one `-m1` and
  one `-m2` stream of a generated text must match a recorded value, so any
  change in what an encoder writes fails here, not just a broken round trip.
  The `-m0` value is what bcm-ex 2.0 wrote.
- **`-t`** accepts intact files and writes nothing.
- **The container**: the stream must start with `BCM2`, the method byte must be
  1 by default, 0 with `-m0` and 2 with `-m2`, and the size must be in the
  expected range. `-m3` is refused, and a stream whose method byte is patched
  to an unknown value is rejected.
- **Threads**: a multi-block file compressed with `-j1`, `-j2`, `-j3` and
  `-j0` must give the same bytes, and decode with each of them.
- **Damage is reported**: one flipped bit, a truncated stream and a foreign file
  must each exit 1. So must hand-crafted block headers (an index of 0, an index
  past the block, a negative index, a block longer than the header's block
  size, an absurd block, a block shorter than its data), which the script
  writes directly because the first two values of a stream are coded at
  p = 0.5.
- **The command line**: `-h`/`-V` exit 0, no arguments and unknown options exit 1,
  `-b0` and an absurd `-b` are rejected, so are `-jx` and `-j9999`, `-9` is
  accepted, an existing output file is left alone when the answer is `n`, the
  derived output names work.
- **Pipes** when the shell can move binary data, which it cannot on MSYS: the
  script checks that first and says so instead of failing.

Currently 173 checks.

## `api-test`: the library keeps its contract

Since 2.3, `tests/api-test.cpp` (620 checks) tests `src/bcmex.h` in every CI
job, Windows included:

- round trips of six samples with models 0, 1 and 2 and the x86 filter off,
  on and decided;
- the CRC-32 of each raw block is pinned, so every target, with SIMD or
  without, writes the same bytes;
- eight calls at once give the same blocks as one at a time;
- `cap` and `out_cap`: exactly the size works, one byte less fails, and
  nothing is written past them;
- invalid arguments, and damaged blocks (bits flipped, cut short, fields
  forced), which must be refused or decode within `out_cap`.

## `cli-tests.sh`: the command line keeps its contract

Since 2.2, 122 black-box checks of the c-ex command line, on the same
platforms as `run-tests.sh`:

- **Commands and the classic syntax**: `a`, `x`, `t` and their 1.65 forms
  (`bcm FILE`, `-d`, `-t`, combined `-m2b1f`) give the same files; a file
  named `a` is reached with `./a` or `--`; options work after the files.
- **Exit status**: 2 for every usage error (unknown options, values out of
  range, three files without `--multiple`, `-o` with several inputs); 1 for
  file errors; a failing file in a list does not stop the others.
- **Writes**: no temporary file is left after success, after a damaged stream
  or after SIGTERM (exit 143, no output); a refused output is untouched; the
  output can never be the input; `--clean-temps` removes a stale temporary.
- **Verify and limits**: `a` reports `verified` and `--no-verify` does not;
  `--dry-run` writes nothing; `--max-output` and `--max-memory` refuse and
  leave no file; `--output-dir` both ways.
- **Streams**: `--stdout` warns that it is not verified, `--stdout --verify`
  writes the same stream, standard input to standard output round-trips.
- **`info`, `--json`, `bench`, `selftest`**, and the presentation: colour only
  with `--color=always` or a terminal, `-q` and `-qq` silent.

`bcm selftest` itself runs on the user's machine: it compresses five generated
samples with each model, decodes them, and compares the CRC-32 of each stream
with the value pinned in `src/cli.h`, so a build that writes different bytes
says so (exit 3).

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
$ sh tests/fuzz-decoder.sh ./bcm 300 2
300 damaged streams: 240 rejected, 60 accepted with the correct output, 0 crashes
```

The third argument is the model the seed stream is written with (`0`, `1` or
`2`; without it, the default `-m1`). For 2.1 it was run on all three, also
under ASan+UBSan, with 0 crashes.

Cases are accepted when the damage lands in bytes the format never reads (the
encoder's final padding, bytes after the end marker). The script checks that
those really decode to the original, so "accepted" can never mean "silently
wrong".

This is the test that found the `ptr[-1]` read in 1.65's inverse BWT. It runs in CI under
ASan+UBSan, where the same bug would be a hard error instead of a page fault
on one platform and a lucky CRC error on another.

## `check-cross.sh`: the format does not depend on the target

Builds every target the host has a toolchain for — Windows x64 and x86 with
mingw-w64, Linux i386, Linux ARM64 — runs each (under wine, qemu or natively),
and requires that all of them compress a sample to the same MD5 as the native
build, **with each of the three models**, and decode the native streams.
Targets whose toolchain is absent are skipped with a message, so it works on a
laptop and in CI alike.

```console
$ sh tests/check-cross.sh
reference -m0: ...
reference -m1: ...
reference -m2: ...
...
all 24 cross-build checks passed (4 binaries built)
```

This is what backs the claim that the mixing models write the same bytes on
every platform: the x86_64 builds run the models' SSE2 code, the i386 and
ARM64 builds the plain C++ code next to it, and all of them must agree.

## On real Windows

The cross check runs the `.exe` files under wine. For 2.1 they were also run
on a real Windows 7 SP1 and a real Windows 10: both `.exe` files, the three
models, `-j1` and `-j4`, each writing the same bytes as the Linux build and
decoding its own output, 92/92 checks on each system.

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
