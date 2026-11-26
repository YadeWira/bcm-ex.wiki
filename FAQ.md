# FAQ

**Can bcm-ex read my old .bcm files?**

Yes. Everything BCM 1.65 and bcm-ex 1.x wrote decodes byte for byte. That is the
main thing bcm-ex 2 keeps, and the thing BCM 2.03 dropped: it answers
`BCM1 is not supported`. See [Compatibility](Compatibility).

**Can bcm 1.65 read what bcm-ex 2 writes?**

No. v2 writes the `BCM2` container, which 1.x does not know. If you need
byte-identical output to 1.65, use bcm-ex 1.66.1.

**Do the two "BCM2" formats match: bcm-ex and BCM 2.03?**

No. They share the magic and nothing else; neither reads the other. See
[Format](Format).

**Do I have to pass `-b` when decompressing?**

No. The block size is stored in the stream. `bcm -d file.bcm` is enough.

**Why is a 30-byte file 40 bytes after compression?**

The stream is arithmetic-coded from the first byte and has a 4-byte magic, so
small files grow a little. That is 1.65's format; changing it would break the
compatibility that this line exists for.

**Which block size should I use?**

`-b` trades memory for ratio. The default is 16 MB (about 84 MB of RAM); `-b100`
is about 500 MB and gives the best ratio BCM can. Above `-b100` the gains are
small. See [Getting started](Getting-Started).

**Is it multithreaded?**

No. BCM 1.65 is single-threaded and this line does not change the compressor.
The multi-threaded entry point of libsais was measured on 16 MB blocks and came
out **slower** (0.25x to 0.46x on this machine), so it is not used. Parallelism
would have to be across independent blocks, which would change the stream, so
it is out of scope.

**Why does decompression take longer than compression on some files?**

Decompressing has to run the model for every bit and then invert the BWT, and
the inverse in this format is a serial pointer walk. It is the same in 1.65;
the [benchmarks](Benchmarks) table has the numbers.

**Can I use it for random or already-compressed data?**

You can, but it will expand it by about 0.4%. Use it for text, source code,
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

Yes, both x86 and x64, and it was tested there: mingw-w64 with
`_WIN32_WINNT=0x0601`, no newer API, statically linked so there is no
redistributable to install.

**Can I build it with MSVC?**

Probably — the code is C++11 with no POSIX dependency outside `platform.h` —
but no MSVC build is tested. The releases are mingw-w64.

**Why is libsais vendored instead of linked from the system?**

Because the system `-lsais` is exactly what made 1.65 annoying to build, and
because pinning the version is what makes the "byte-identical" promise testable:
the version is in the repository and `tests/check-libsais.sh` checks that it
still produces the same BWT.

**Can I use it in a commercial product?**

BCM is Apache-2.0 and libsais is Apache-2.0 with LLVM exceptions, so yes. See
`LICENSE` and `third_party/libsais/LICENSE`.
