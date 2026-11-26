# Benchmarks

The point of this line is not to compress better: it is the same compressor.
What matters is that it does not compress worse and does not run slower.

## Size against other compressors

10,000,000 bytes of each kind, one core, percentages are of the original size.

| | Text (synthetic, Zipf words) | Random | Mixed (a source tree, tarred) |
| --- | ---: | ---: | ---: |
| Original | 10,000,000 | 10,000,000 | 819,200 |
| gzip -9 | 5,979,159 (59.79%) | 10,001,560 | 90,801 (11.08%) |
| bzip2 -9 | 4,138,099 (41.38%) | 10,043,326 | 74,152 (9.05%) |
| zstd -19 | 3,509,668 (35.10%) | 10,000,245 | 70,573 (8.61%) |
| xz -9 | 3,524,780 (35.25%) | 10,000,568 | 68,260 (8.33%) |
| 7z -mx9 | 3,528,310 (35.28%) | 10,000,752 | 68,297 (8.33%) |
| **bcm-ex -b16** | **2,844,813 (28.45%)** | 10,044,626 | 72,775 (8.88%) |

How to read it:

- On text BCM wins clearly: 28.45% against 35.10% for zstd -19 and 35.25% for
  xz -9, roughly 19% smaller output than either. That is expected — a strong
  context model on top of the BWT is what BCM is for.
- On incompressible data everything expands slightly (the container has to store
  it), and BCM expands a little more than the LZ compressors: 0.45% against
  0.00-0.01%. Do not use a BWT compressor for random data.
- On this small, very redundant tar (819 KB) BCM is mid-pack; xz and 7z are
  better, and the differences are tenths of a percent. The synthetic text and
  the tiny archive are not a fair fight for a block-sorting compressor and are
  not intended to be: they show the shape of the trade-off, not a winner.

The upstream project's own figure, which is the one to quote for text, is
[enwik8](http://mattmahoney.net/dc/text.html) (100,000,000 bytes):

| | Size |
| --- | ---: |
| GZIP -9 | 36,445,248 |
| BZIP2 -9 | 29,008,758 |
| 7-Zip Ultra | 24,864,804 |
| BCM -b100 | 20,789,667 |

## Speed: this line does not slow the compressor down

The original 1.65 source and bcm-ex, both compiled with `-O2` and the same
`libsais` 2.12.2, on the same machine, same files:

| File | Compress 1.65 | Compress bcm-ex | Decompress 1.65 | Decompress bcm-ex | Output |
| --- | ---: | ---: | ---: | ---: | --- |
| text10m.bin | 1326 ms | 1329 ms | 1989 ms | 2022 ms | identical |
| rand10m.bin | 1645 ms | 1625 ms | 2655 ms | 2749 ms | identical |
| mixed10m.tar | 109 ms | 111 ms | 113 ms | 113 ms | identical |

The differences are within run-to-run noise (a few percent on this machine); the
output is byte-identical in every case. What bcm-ex adds around the loop —
bounds checks in the inverse BWT, a stricter option parser, binary mode on
Windows — is not in the hot path.

## Memory

Roughly **5 bytes of RAM per byte of block**, plus a few hundred KB for the
model. Measured:

| Block size | Input | Peak RSS |
| --- | ---: | ---: |
| `-b16` | 30 MB | 84 MB |
| `-b100` | 30 MB | 145 MB |

The block is capped at the input size, so `-b100` on a 30 MB file behaves like
`-b30`. A `-b100` run on a 100 MB file needs about 500 MB.

## Reproducing

```sh
bcm -b16 -f file file.bcm && stat -c%s file.bcm
/usr/bin/time -v bcm -b16 -f file file.bcm      # peak RSS
```

The comparison figures come from `gzip -9 -c`, `bzip2 -9 -c`, `xz -9 -c`,
`zstd -19 -c` and `7z a -t7z -mx9`, all on the same files. The machine is an
Intel Xeon E5-2697A v4 running Debian 13, gcc 14. Speed on other hardware will
differ, but the ratio between 1.65 and bcm-ex will not: the code is the same.
