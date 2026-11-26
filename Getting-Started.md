# Getting started

BCM is a BWT-based compressor: it sorts the input into the Burrows-Wheeler
transform, then codes it with a binary context model. That gives sizes close to
bzip2's with a much stronger model — on [enwik8](http://mattmahoney.net/dc/text.html)
it lands near 7-Zip's Ultra setting on text.

bcm-ex is the same compressor with a build that works today, a container that
can carry filters, and the ability to read everything BCM 1.x wrote.

## Build

You need a C++11 compiler and a C compiler. Nothing else: `libsais` is in the
repository.

```sh
git clone https://github.com/YadeWira/bcm-ex
cd bcm-ex
make
```

That produces `./bcm`. Check it:

```sh
make check
```

```console
$ ./bcm -V
bcm-ex 2.0 (writes BCM2, reads BCM 1.x, libsais 2.12.2)
```

## Compress and decompress

```sh
./bcm file                 # -> file.bcm
./bcm -d file.bcm          # -> file
```

The output name is derived from the input when you do not give one: `.bcm` is
added when compressing and removed when decompressing (or `.out` is appended
when the name does not end in `.bcm`).

```sh
./bcm file out.bcm         # explicit output name
./bcm -f file out.bcm      # overwrite without asking
./bcm -d file.bcm -        # write to standard output
```

## Block size

`-b#` sets the block size in MB. The default is 16 MB, the maximum 2047.

```sh
./bcm -b100 file           # 100 MB blocks: smaller output, more memory
```

A larger block means a better ratio and more memory (roughly 5 bytes of RAM per
input byte in the block, plus the block itself). The block size is recorded in
the stream, so decompression needs no option: `bcm -d` reads a `-b100` file
without being told.

On [enwik8](http://mattmahoney.net/dc/text.html) (100,000,000 bytes):

| | Size |
| --- | ---: |
| GZIP -9 | 36,445,248 |
| BZIP2 -9 | 29,008,758 |
| 7-Zip Ultra | 24,864,804 |
| BCM -b100 | 20,789,667 |

## Verify a file

```sh
./bcm -t file.bcm          # decompress in memory, check the CRC, write nothing
```

Exit status is 0 when the file is intact and 1 when it is not, which is what you
want in a script:

```sh
./bcm -t backup.bcm || echo "backup.bcm is damaged"
```

## Pipes

`-` means standard input or standard output:

```sh
tar cf - dir | ./bcm -b64 - dir.tar.bcm
./bcm -d dir.tar.bcm - | tar xf -
```

bcm needs to know the input size to size its buffers, so when reading a pipe it
uses the configured block size instead of shrinking to the file size. Set it
with `-b`.

> On Windows, `-` works with redirection (`bcm - out.bcm < in`) and in MSYS
> shells. `cmd.exe`'s own pipes are text mode and cut the stream at the first
> `0x1A`; that is a limitation of `cmd.exe`, not of bcm.

## Next

- [Building](Building) for every platform and for cross-compiling.
- [Command line](Command-Line) for the rest of the options.
- [Compatibility](Compatibility) for what v2 keeps (reading 1.x) and what it
  gives up (1.x cannot read v2).
