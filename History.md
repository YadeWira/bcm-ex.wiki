# History

## BCM

BCM is Ilya Muravyov's BWT-based file compressor, first released in 2008 and
last published as **1.65 in May 2021**
([FS-make-simple/bcm](https://github.com/FS-make-simple/bcm)). It is a
"big brother of bzip2": the same Burrows-Wheeler transform and move-to-front-free
design, but with a much stronger binary context model and an arithmetic coder
instead of Huffman coding, which is where the extra 8-9% over bzip2 comes from.

Its releases added mostly the dependency on a faster suffix-array constructor:

| Version | Change |
| --- | --- |
| 1.40, 1.50 | the compressor as it is today |
| 1.51, 1.60 | follow libsais |
| 1.65 | libsais 2.2.0, `-lsais` from the system |

After 1.65 the project stopped. The source still compiles with a 2021 toolchain,
but it expects `libsais` installed system-wide, its Windows build was an MSVC
project, and the code has the rough edges of a compressor written before
fuzzing was routine: see [Safety and robustness](Safety-and-robustness).

## bcm-ex

This line starts at 1.65 with one rule: **the stream does not change**. Every
change is either outside the compressed data or a fix that only affects input
1.65 mishandled.

**1.66** (first release)

- `src/platform.h`: 64-bit file offsets on 32-bit targets (including Windows),
  `stat`/`utime` wrappers, and binary mode for the standard streams, which
  Windows does not set by default.
- `libsais` 2.12.2 vendored and linked statically, so `make` has no
  precondition. Checked that it produces the same BWT as the version 1.65 used
  (`tests/check-libsais.sh`), and the same streams as the official binary
  (`tests/check-compat.sh`).
- Bounds check in the inverse BWT. The original read `ptr[-1]` on a damaged
  stream, which page-faults on Windows; the official `bcm.exe` 1.65 does crash
  on a corrupted or truncated file.
- A block length from the header is capped instead of allocated blindly.
- Unaligned loads in the CRC replaced with byte assembly (undefined behaviour
  in C++, a fault on strict-alignment targets).
- Command line: `-` for standard input and output, `-t` to verify without
  writing, `-h`/`--help`, `-V`/`--version`. Everything 1.65 accepted is still
  accepted with the same meaning, including the ignored `-9`.
- A failure to copy the input timestamps is a warning, not `exit(1)`.
- Tests: round-trip suite, byte-for-byte compatibility against the official
  1.65 values, libsais BWT check, a decoder fuzzer and a cross-build check that
  all targets write the same bytes.
- Builds: Linux x86_64/i386/ARM64, Windows x86/x64 (Windows 7 SP1+), macOS
  arm64.

**2.0**

- **New container, `BCM2`.** Four-byte magic, a flags byte, a method byte and the
  block size, then the same block stream as before, so the model and the coder
  are reused unchanged. This breaks the byte-for-byte compatibility with 1.65
  that 1.66.1 had; see [Compatibility and format](Compatibility-and-format).
- **Reads `BCM!`.** Everything BCM 1.65 and bcm-ex 1.x wrote still decodes,
  which BCM 2.03 does not do.
- **x86 BCJ filter** (`-x`, `-x+`, `-x-`), applied per block with carried state,
  chosen from the data. −15.8% on executables, better than the 2.03 filter on
  the same file.
- **LZP stage implemented and left off.** It is reversible and tested, but
  measured against the BWT it loses on every sample, so the encoder picks none.
- `tests/compat165/` records 1.65 streams so reading them is checked without
  wine or the original binary.

**2.1**

- **Two new models, chosen by the method byte** that 2.0 reserved and always
  wrote as 0. `-m1` (method 1, `src/cm1.h`, the default) and `-m2` (method 2,
  `src/cm2.h`) are logistic-mixing models written for the BWT output: a flag
  for "same as the previous byte" first, then the byte bit by bit. Over
  Silesia with 100 MB blocks `-m1` writes 45,059,460 bytes and `-m2`
  44,894,070, against 45,848,916 for BCM 2.03 and 46,105,798 for bcm-ex 2.0;
  both are smaller than 2.03 on all 12 files and on enwik8. They are slower:
  about 30 s and 54 s on enwik8, against 11 s for `-m0`.
- **`-m0` is BCM's model**, and writes what 2.0 wrote, byte for byte.
- **The container is unchanged.** A 2.0 decoder refuses method 1 or 2
  (`Unsupported method`); 2.1 reads methods 0, 1 and 2 and BCM 1.x, and
  refuses any other method.
- **Threads** (`-j#`, default 4): the BWT and its inverse use libsais'
  OpenMP code, and with several blocks the BWT of the next block overlaps the
  model of the current one. The output does not depend on the thread count.
  The models run on one thread.
- **A faster inverse BWT.** `libsais_unbwt` replaces the binary search per
  byte that 1.65 used. With `-m0 -b100`, enwik8 decompresses in 9.6 s against
  19 s for 2.0 (11.9 s with `-j1`), and compresses in 11.4 s against 15 s.
- **Damaged input stops sooner.** A block longer than the header's block size
  is refused before anything is allocated, and the decoder stops when it reads
  far past the end of its input. A 506-byte BCM 1.x file that declared a
  2047 MB block kept 2.0 decoding garbage for more than two minutes, reserving
  up to 10 GB; 2.1 reports it in 0.5 s, using 11 MB.
- The last line, `X -> Y in Z sec`, shows wall-clock time.
- The Makefile detects OpenMP; `OPENMP=0` and `OPENMP=1` force it off or on.

## Credits

BCM is Ilya Muravyov's work, and this line would not exist without it. The
copyright holders, upstream contributors and the maintainer of this line are
listed in
[AUTHORS](https://github.com/YadeWira/bcm-ex/blob/master/AUTHORS). BCM in
turn stands on:

- **libsais**, Ilya Grebnov's suffix array construction library, which is what
  makes the BWT affordable (Apache-2.0 with LLVM exceptions).
- **Yuta Mori** and **Matt Mahoney**, whose work on suffix sorting and context
  modelling shaped the design.
- **Eugene Shelwien**, **Alexander Rhatushnyak**, **Przemyslaw Skibinski**,
  **Malcolm Taylor** and **LovePimple**, credited by the original author.

The upstream README keeps the full list of acknowledgements.
