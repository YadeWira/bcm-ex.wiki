# FAQ

**Can bcm-ex read my old .bcm files?**

Yes. Everything BCM 1.65 and bcm-ex 1.x wrote decodes byte for byte. That is the
main thing bcm-ex 2 keeps, and the thing BCM 2.03 dropped: it answers
`BCM1 is not supported`. See [Compatibility and format](Compatibility-and-format).

**Can bcm 1.65 read what bcm-ex 2 writes?**

No. v2 writes the `BCM2` container, which 1.x does not know. If you need
byte-identical output to 1.65, use bcm-ex 1.66.1.

**Can bcm-ex 2.0 read what 2.1 writes?**

Only with `-m0`. By default 2.1 writes method 1 (`-m1`), and `-m2` writes
method 2; 2.0 knows only method 0 and answers `Unsupported method 1` instead of
decoding with the wrong model. `bcm -m0` writes exactly what 2.0 wrote. The
other direction always works: 2.1 reads every 2.0 file.

**Which `-m` should I use?**

The default, `-m1`, unless you have a reason:

- `-m1`: 1.7% smaller than BCM 2.03 over Silesia, about 30 s for enwik8 in
  each direction.
- `-m2`: another 0.2-0.4% smaller, about twice the time of `-m1` and about
  110 MB more memory. Worth it for archives you write once and keep.
- `-m0`: BCM's model, 1-2.3% larger than `-m1` but around three times
  faster, and readable by bcm-ex 2.0.

The choice is stored in the file, so `bcm -d` never needs it. See
[Benchmarks](Benchmarks).

**Do the two "BCM2" formats match: bcm-ex and BCM 2.03?**

No. They share the magic and nothing else; neither reads the other. See
[Format](Compatibility-and-format#format).

**Do I have to pass `-b` when decompressing?**

No. The block size is stored in the stream. `bcm -d file.bcm` is enough.

**Why is a 30-byte file 40-odd bytes after compression?**

The `BCM2` header takes 10 bytes, and each block carries a 32-bit length, a
32-bit BWT index, then the end marker and a 32-bit CRC, all coded at p = 0.5.
A 30-byte file comes out at 41 to 43 bytes depending on the model. The block
stream is 1.65's layout; it is kept so the same decoder reads both formats.

**Which block size should I use?**

`-b` trades memory for ratio. The default is 16 MB; on enwik8 that takes
167 MB of RAM with `-m1`, against 554 MB for `-b100`, which gives the best
ratio. Above `-b100` the gains are small. See [Compression levels](Compression-levels)
and [Benchmarks](Benchmarks).

**Is it multithreaded?**

Partly, since 2.1. `-j#` (default 4, `-j0` one per processor up to 8) runs the BWT and
its inverse on several threads through libsais' OpenMP code, and with more
than one block the BWT of the next block runs while the model codes the
current one. The models themselves run on one thread, and they are most of the
time with `-m1` and `-m2`, so the threads help `-m0` most. The output is the
same with any number of threads; coding independent blocks in parallel would
change the stream, and is not done.

**Why does decompression take about as long as compression?**

The model is symmetric: decoding runs the same predictions for every bit as
encoding did, and with `-m1` and `-m2` that is most of the time. Up to 2.0 the
inverse BWT was also slow (a binary search per byte); 2.1 uses libsais'
inverse, and with `-m0 -b100` enwik8 decompresses in 9.6 s against 19 s for
2.0. The [benchmarks](Benchmarks) have the numbers.

**Can I use it for random or already-compressed data?**

You can, but it will expand it a little: on 8 MB of random bytes, by 0.45%
with `-m0` and 0.11% with `-m1` or `-m2`. Use it for text, source code,
logs, and structured data; that is where the context model pays off.

**Does it handle files larger than 2 GB?**

Yes, including on the 32-bit builds (64-bit offsets are forced in
`src/platform.h`). Verified with a 2.2 GB file using the i386 binary. The block
size still caps the memory, so a huge file is processed in blocks.

**Why does `bcm -t damaged.bcm` not tell me where the damage is?**

The CRC covers the whole input and is checked at the end; the format has no
per-block checksums. `-t` tells you whether the file is intact, not where it
broke.

**Is `-9` faster or better?**

It is ignored. BCM has no levels; 1.65 accepted the numbers and ignored them, so
bcm-ex does too and old scripts keep working. Use `-b` instead.

**Windows: why does `bcm - out.bcm < in` work but `type in | bcm - out.bcm`
not?**

`cmd.exe`'s own pipes are text mode: `type` stops at the first `0x1A` and
translates CRLF, so the data is damaged before bcm sees it. Redirection (`<`)
is binary, and bcm itself switches its standard streams to binary mode. Use
`cmd /c` redirection, or a shell that does not rewrite pipes (MSYS, PowerShell
7 with `Get-Content -AsByteStream`).

**Does it run on Windows 7?**

Yes, both x86 and x64, and it was tested there, along with Windows 10:
mingw-w64 with `_WIN32_WINNT=0x0601`, statically linked so there is no
redistributable to install. The `.exe` files import only `KERNEL32` and
`msvcrt`. Since 2.1 the 32-bit one uses `GetThreadId`, which needs Vista, so
Windows 7 SP1 stays the minimum.

**Can I build it with MSVC?**

Probably — the code is C++11 with no POSIX dependency outside `platform.h`,
and the models have MSVC branches for their SSE2 code — but no MSVC build is
tested. The releases are mingw-w64.

**Why is libsais vendored instead of linked from the system?**

Because the system `-lsais` is exactly what made 1.65 annoying to build, and
because pinning the version is what makes the "byte-identical" promise testable:
the version is in the repository and `tests/check-libsais.sh` checks that it
still produces the same BWT.

**Can I use it in a commercial product?**

BCM is Apache-2.0 and libsais is Apache-2.0 with LLVM exceptions, so yes. See
`LICENSE` and `third_party/libsais/LICENSE`.

**Where do I report a bug, and what should I include?**

Open an issue at
[github.com/YadeWira/bcm-ex/issues](https://github.com/YadeWira/bcm-ex/issues).
Include the output of `bcm -V`, the platform (system and 32 or 64 bits), the
exact command line, what you expected and what happened, and the exit status
(`echo $?`, or `echo %errorlevel%` on Windows). For a stream that does not
decode, attach it if it is small and not private, or say how it was made
(version, options). A crash or a hang on a damaged file is always a bug: the
decoder must refuse bad input with exit 1.
