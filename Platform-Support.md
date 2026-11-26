# Platform support

The format does not depend on the platform, and neither does the code: the same
source builds everywhere, with the conditionals confined to `src/platform.h`.

## What is built and tested

| Target | Compiler | Test suite | Byte-compatible with 1.65 | Notes |
| --- | --- | --- | --- | --- |
| Linux x86_64 | gcc, clang | 87/87 | yes | also with ASan+UBSan and `-Werror` |
| Linux i386 | gcc `-m32` | 87/87 | yes | 2.2 GB file verified |
| Linux ARM64 | gcc | 87/87 | yes | on a real aarch64 machine, plus 300 fuzzed streams |
| Windows x64 | mingw-w64 | 87/87 | yes | run on a real Windows 7 SP1 and on Windows 11 CI |
| Windows x86 | mingw-w64 | 87/87 | yes | run on a real Windows 7 SP1 |
| macOS arm64 | Apple clang | 87/87 | yes | CI only; not run on a Mac by the author yet |

"Byte-compatible" means the binary's output was compared with the recorded
output of the official `bcm.exe` 1.65, not merely round-tripped. See
[Compatibility](Compatibility).

The Windows binaries were additionally checked on **Windows 7 SP1 Ultimate
(6.1.7601)**, both widths: a text file and a 388,890-byte file full of CRLF and
`0x1A` bytes round-trip byte for byte, and the streams they produce are
identical to the ones the same build produces on Linux and on ARM64.

## Minimum versions

| | Minimum | Why |
| --- | --- | --- |
| Windows | Windows 7 SP1 | `_WIN32_WINNT=0x0601`; no API newer than that is used |
| macOS | whatever the toolchain targets | built with `-mmacosx-version-min=11.0` in CI |
| Linux | any glibc/musl with a C++11 compiler | no Linux-specific call beyond `fseeko`/`stat`/`utime` |

## Not supported

- **Big-endian targets.** The model and the coder are endian-independent (the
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
- A cross job that builds every target and compares the output of all of them
  against the native build.

Releases are built from the tag and each binary is tested before it is
attached.
