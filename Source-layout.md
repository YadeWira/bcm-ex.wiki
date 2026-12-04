# Source layout

| File | What it is |
| --- | --- |
| `src/bcm.cpp` | the compressor: container, block loop, threads, file input and output |
| `src/codec.h` | the codec (since 2.3): arithmetic coder, BCM's model (method 0), CRC, x86 detection, BWT calls; no globals, shared by the command line and the library |
| `src/bcmex.h`, `src/bcmex.cpp` | the library (since 2.3): one block in memory, reentrant, no OpenMP; `make lib` |
| `src/cli.h` | the command line (since 2.2): commands, options, atomic writes, verify, messages, progress, `info`, `bench`, `selftest` |
| `src/sys.h` | the operating system (since 2.2): UTF-8 paths and wide APIs on Windows, exclusive create, rename without replacing, fsync, cancel handler, console colour and width |
| `src/cm1.h` | the method 1 model, logistic mixing (`-m1`, the default) |
| `src/cm2.h` | the method 2 model, logistic mixing with more contexts (`-m2`) |
| `src/cm1_tables.h` | fixed tables shared by both mixing models |
| `src/x86f.h` | the x86 BCJ filter |
| `src/lzp.h` | the LZP stage, implemented and tested but not used |
| `src/platform.h` | the only place with `#ifdef _WIN32`: 64-bit offsets, `stat`, `utime`, binary standard streams |
| `third_party/libsais/` | libsais 2.12.2, unmodified, Apache-2.0 with LLVM exceptions |

The source is deliberately C++11 and has no dependencies beyond the C library
(and OpenMP, when present), so it builds with old toolchains. The mixing
models use SSE2 intrinsics on x86 when the compiler targets SSE2, and plain
C++ elsewhere; the two compute the same values, so the output does not depend
on which one was built.

## Tests

| File | What it checks |
| --- | --- |
| `tests/run-tests.sh` | round trips of every model, fixed stream digests, damaged input, the command line (`make check`) |
| `tests/check-compat.sh` | every recorded BCM 1.65 stream in `tests/compat165/` decodes |
| `tests/check-libsais.sh` | the vendored libsais computes the BWT 1.65 used |
| `tests/check-cross.sh` | every cross build writes the same bytes and reads the others |
| `tests/fuzz-decoder.sh` | damaged streams never crash the decoder |
| `tests/stage-tests.cpp` | unit tests of the filter and LZP stages |
| `tests/lib.sh` | helpers shared by the scripts |

See [Testing](Testing).
