# Platforms

The format does not depend on the platform, and neither does the code: the same
source builds everywhere, with the conditionals confined to `src/platform.h`
(plus the optional SSE2 code of the mixing models, which computes the same
values as the plain C++ next to it). All three models write the same bytes on
every target below, with any number of threads.

## What is built and tested

| Target | Compiler | Same bytes as x86_64 | Reads 1.x | Notes |
| --- | --- | --- | --- | --- |
| Linux x86_64 | gcc, clang | (reference) | yes | 173/173 in `run-tests.sh`; also with ASan+UBSan and `-Werror` |
| Linux i386 | gcc `-m32` | yes, `-m0`/`-m1`/`-m2` | yes | 2.2 GB file verified (2.0) |
| Linux ARM64 | gcc | yes, `-m0`/`-m1`/`-m2` | yes | under qemu in `check-cross.sh`; native runner in CI; 2.0 also on a real aarch64 machine |
| Windows x64 | mingw-w64 | yes, `-m0`/`-m1`/`-m2` | yes | real Windows 7 SP1 and Windows 10; `windows-latest` in CI |
| Windows x86 | mingw-w64 | yes, `-m0`/`-m1`/`-m2` | yes | real Windows 7 SP1 and Windows 10 |
| macOS arm64 | Apple clang | in CI | yes | CI only; not run on a Mac by the author yet |

"Same bytes" is `tests/check-cross.sh`: each cross build compresses a sample
with each model and must match the native x86_64 build, and decode its
streams (24 checks). "Reads 1.x" means the binary decoded the streams recorded
from the official `bcm.exe` 1.65. See [Compatibility and format](Compatibility-and-format) and
[Testing](Testing).

The 2.1 Windows binaries were checked on a real **Windows 7 SP1** and a real
**Windows 10**: both `.exe` files, the three models, with `-j1` and `-j4`,
write the same bytes as the Linux build and decode their own output (92/92
checks on each system). The 2.0 binaries had also been checked on **Windows 7
SP1 Ultimate (6.1.7601)** with a 388,890-byte file full of CRLF and `0x1A`
bytes.

## Minimum versions

| | Minimum | Why |
| --- | --- | --- |
| Windows | Windows 7 SP1 | `_WIN32_WINNT=0x0601`; the newest API used is `GetThreadId` (Vista), in the 32-bit `.exe` |
| macOS | whatever the toolchain targets | built with `-mmacosx-version-min=11.0` in CI |
| Linux | any glibc/musl with a C++11 compiler | no Linux-specific call beyond `fseeko`/`stat`/`utime`; a dynamic build with OpenMP needs `libgomp` |

## Not supported

- **Big-endian targets.** The models and the coder are endian-independent (the
  CRC now reads its words little-endian explicitly), but no big-endian machine
  has been tested and libsais has its own history of endian bugs, so treat it
  as untested rather than supported.
- **16-bit or exotic targets.** Not tried.
- **MSVC.** The code is still valid C++11 and MSVC should compile it, but no
  MSVC build is tested here; use mingw-w64, which is what the releases are
  built with.

## Continuous integration

Every push runs, on GitHub Actions:

- Linux x86_64 with gcc, with clang, with `-Werror` under both, and under
  ASan+UBSan.
- Linux i386 and Linux ARM64 (native runner).
- Windows x86 and x64 (mingw-w64), which run the suite natively.
- macOS arm64.
- A cross job that builds every target and compares the output of all of them,
  for each model, against the native build.

Releases are built from the tag and each binary is tested before it is
attached.
