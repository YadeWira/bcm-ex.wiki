# Compression levels

bcm has no numbered levels: two settings trade size for time and memory, the
**model** (`-m0`, `-m1`, `-m2`) and the **block size** (`-b1` to `-b2047`).
Both are recorded in the stream, so `bcm -d` never needs them. (`-0` to `-9`
are accepted and ignored, as in BCM 1.65.)

## The models

`-m` chooses the model that codes the bytes after the BWT. It is recorded in
the stream (the method byte, see [Compatibility and format](Compatibility-and-format#the-method)), so decompressing never
needs it.

| Option | Model | enwik8, `-b100` | compress | decompress | memory |
| --- | --- | ---: | ---: | ---: | ---: |
| `-m0` | BCM's model, what bcm-ex 2.0 wrote | 20,789,673 | 11.4 s | 9.6 s | 493 MB |
| `-m1` | logistic mixing (default) | 20,577,437 | 29.5 s | 31.7 s | 554 MB |
| `-m2` | logistic mixing, more contexts | 20,533,317 | 53.7 s | 54.3 s | 667 MB |

Times are from one machine (Linux x86_64, 4 threads); see
[Benchmarks](Benchmarks). `-m1` takes about 60 MB more memory than `-m0` and `-m2`
about 170 MB more, at any block size.

## Block size

`-b#` sets the block size in MB. The default is 16 MB, the maximum 2047.

```sh
bcm -b100 file           # 100 MB blocks: smaller output, more memory
```

A larger block means a better ratio and more memory (roughly 5 bytes of RAM per
input byte in the block, plus the model's tables). The block size is recorded in
the stream, so decompression needs no option: `bcm -d` reads a `-b100` file
without being told.

On [enwik8](http://mattmahoney.net/dc/text.html) (100,000,000 bytes):

| | Size |
| --- | ---: |
| GZIP -9 | 36,445,248 |
| BZIP2 -9 | 29,008,758 |
| 7-Zip Ultra | 24,864,804 |
| BCM 1.65 -b100 | 20,789,667 |
| bcm-ex 2.1 -b100 | 20,577,437 |
| bcm-ex 2.1 -m2 -b100 | 20,533,317 |

## Which to pick

| Goal | Settings |
| --- | --- |
| default: good ratio, moderate memory | `bcm file` (`-m1 -b16`) |
| smallest output | `-m2 -b100` or larger, if the memory is there |
| fastest | `-m0`, with `-j0` for every processor |
| readable by bcm-ex 2.0 | `-m0` |
| little memory | a smaller `-b`: `-m1 -b16` uses 167 MB on enwik8, `-b100` 554 MB |

Per-file numbers are in [Benchmarks](Benchmarks).
