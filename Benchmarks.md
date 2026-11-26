# Benchmarks

The interesting comparison is with **BCM 2.03**, Muravyov's closed-source 2.x.
Sizes were measured with 100 MB blocks; they do not depend on the machine or
the thread count. Times and memory for bcm-ex 2.1 are from one Linux x86_64
machine (Xeon E5-2697A v4, Debian 13, gcc 14.2) with 4 threads. The 2.03 sizes
come from its binary run natively on Windows 7 SP1 and again under wine; they
agree exactly between the two environments.

## bcm-ex 2.1: Silesia

| file | original | bcm-ex 2.0 / `-m0` | **2.1 `-m1`** | **2.1 `-m2`** | BCM 2.03 | `-m1` vs 2.03 | `-m2` vs 2.03 |
|---|---:|---:|---:|---:|---:|---:|---:|
| dickens | 10,192,446 | 2,243,767 | 2,232,641 | 2,227,860 | 2,234,183 | −0.07% | −0.28% |
| mozilla | 51,220,480 | 15,977,042 | 15,493,830 | 15,419,852 | 15,866,729 | −2.35% | −2.82% |
| mr | 9,970,564 | 2,117,673 | 2,095,030 | 2,091,083 | 2,119,201 | −1.14% | −1.33% |
| nci | 33,553,445 | 1,227,061 | 1,182,089 | 1,176,668 | 1,217,492 | −2.91% | −3.35% |
| ooffice | 6,152,192 | 2,142,069 | 2,091,636 | 2,083,101 | 2,122,685 | −1.46% | −1.86% |
| osdb | 10,085,684 | 2,249,307 | 2,144,964 | 2,132,966 | 2,258,375 | −5.02% | −5.55% |
| reymont | 6,627,202 | 983,197 | 966,733 | 962,857 | 981,901 | −1.54% | −1.94% |
| samba | 21,606,400 | 4,019,312 | 3,822,237 | 3,793,334 | 3,914,416 | −2.35% | −3.09% |
| sao | 7,251,944 | 4,673,307 | 4,649,861 | 4,643,648 | 4,672,743 | −0.49% | −0.62% |
| webster | 41,458,703 | 6,421,332 | 6,364,626 | 6,350,296 | 6,409,233 | −0.70% | −0.92% |
| x-ray | 8,474,240 | 3,657,084 | 3,641,220 | 3,639,428 | 3,656,072 | −0.41% | −0.46% |
| xml | 5,345,280 | 394,647 | 374,593 | 372,977 | 395,886 | −5.38% | −5.79% |
| **TOTAL** | **211,938,580** | **46,105,798** | **45,059,460** | **44,894,070** | **45,848,916** | **−1.72%** | **−2.08%** |

**Both new models are smaller than BCM 2.03 on all 12 files.** The margin is
smallest on `dickens` (−0.07% for `-m1`) and largest on `osdb` and `xml`
(about −5%). The two tar archives that 2.0 lost most on, `samba` and
`mozilla`, are now 2.3-3.1% smaller than 2.03. `-m0` writes exactly what
bcm-ex 2.0 wrote, so its column is 2.0's.

## bcm-ex 2.1: enwik8 (100,000,000 bytes)

| | size | vs 2.03 |
|---|---:|---:|
| bcm-ex 2.0 / `-m0` | 20,789,673 | +0.32% |
| **2.1 `-m1`** | **20,577,437** | **−0.70%** |
| **2.1 `-m2`** | **20,533,317** | **−0.91%** |
| BCM 2.03 | 20,722,105 | |

## bcm-ex 2.1: speed and memory

enwik8, Linux x86_64, 4 threads, wall-clock time and peak memory:

| | compress | decompress | memory |
|---|---:|---:|---:|
| `-m0 -b100` | 11.4 s | 9.6 s | 493 MB |
| `-m0 -b16` | 8.7 s | 9.0 s | 110 MB |
| `-m1 -b100` | 29.5 s | 31.7 s | 554 MB |
| `-m1 -b16` | 29.7 s | 33.2 s | 167 MB |
| `-m2 -b100` | 53.7 s | 54.3 s | 667 MB |
| `-m2 -b16` | 54.7 s | 57.2 s | 279 MB |
| bcm-ex 2.0, `-b100` | 15 s | 19 s | |
| BCM 2.03, `-b100m -l64` (wine) | 15.2 s | 8.9 s | |

What the numbers say:

- **`-m1` takes 2.6x the time of `-m0` to compress and 3.3x to decompress;
  `-m2` 4.7x and 5.7x.** Both are symmetric, since decompressing runs the same
  model. The models run on one thread; the threads only speed up the BWT and
  its inverse, which is why the `-b16` and `-b100` rows of each model are so
  close.
- **`-m0` is faster than 2.0** in both directions. Compression gains from the
  threaded BWT. Decompression gains mostly from the inverse BWT, which is now
  `libsais_unbwt` instead of a binary search per byte: with `-j1` it still
  takes 11.9 s against 2.0's 19 s.
- **Memory** is the block part plus the model. `-m1` adds about 60 MB to
  `-m0` and `-m2` about 170 MB, whatever the block size (the model tables are
  about 58 MB and 182 MB by the source's count). With `-b16` there are
  several blocks, so with threads a second block buffer is held while the next
  block is transformed.
- BCM 2.03 decompresses enwik8 faster than `-m1` and compresses it in about
  half the time, for a file 0.70% larger.

## bcm-ex 2.0 against BCM 2.03

The rest of this page is the comparison as it stood for bcm-ex 2.0, which had
only BCM's model (now `-m0`). It explains what 2.1 had to beat.

### Silesia (211,938,580 bytes)

| file | original | bcm-ex 1.66 | **bcm-ex 2.0** | BCM 2.03 | v2 vs 2.03 |
|---|---:|---:|---:|---:|---:|
| dickens | 10,192,446 | 2,243,761 | 2,243,767 | 2,234,183 | +0.43% |
| mozilla | 51,220,480 | 15,977,036 | 15,977,042 | 15,866,729 | +0.70% |
| mr | 9,970,564 | 2,117,667 | 2,117,673 | 2,119,201 | **−0.07%** |
| nci | 33,553,445 | 1,227,055 | 1,227,061 | 1,217,492 | +0.79% |
| ooffice | 6,152,192 | 2,543,053 | **2,142,069** | 2,122,685 | +0.91% |
| osdb | 10,085,684 | 2,249,301 | 2,249,307 | 2,258,375 | **−0.40%** |
| reymont | 6,627,202 | 983,191 | 983,197 | 981,901 | +0.13% |
| samba | 21,606,400 | 4,019,306 | 4,019,312 | 3,914,416 | +2.68% |
| sao | 7,251,944 | 4,673,301 | 4,673,307 | 4,672,743 | +0.01% |
| webster | 41,458,703 | 6,421,326 | 6,421,332 | 6,409,233 | +0.19% |
| x-ray | 8,474,240 | 3,657,078 | 3,657,084 | 3,656,072 | +0.03% |
| xml | 5,345,280 | 394,641 | 394,647 | 395,886 | **−0.31%** |
| **TOTAL** | **211,938,580** | **46,506,716** | **46,105,798** | **45,848,916** | **+0.56%** |

**bcm-ex 2.0 wins on 4 of the 12 files** (`mr`, `osdb`, `xml`, `sao`) and loses
0.56% overall. The loss is concentrated in two files: `samba` (+2.68%) and
`mozilla` (+0.70%), both tar archives of mixed files.

### enwik8 (100,000,000 bytes)

| | size |
|---|---:|
| bcm-ex 1.66 | 20,789,667 |
| **bcm-ex 2.0** | **20,789,673** |
| BCM 2.03 | 20,722,105 |

0.32% larger than 2.03.

### Where 2.0's gain came from: the x86 filter

bcm-ex 2.0 kept the 1.65 model, so its only change in size was the filter. On
`ooffice`, a Windows DLL:

| | size |
|---|---:|
| no filter | 2,543,053 |
| **filter** | **2,142,069** (−15.77%) |

BCM 2.03 gets −15.63% on the same file, so this filter is slightly better than
theirs. On everything else it is disabled automatically: it rewrites 0.24% of
`mozilla` and 0% of the text files, and forcing it on there costs up to 0.8%.
In 2.1 the filter is the same and works with every model: `ooffice` is
2,091,636 bytes with `-m1`.

### Why 2.03 won overall against 2.0

Two things, and only one of them is the LZP:

1. **A better model.** In `samba`, with the filter disabled and the LZP
   disabled (`-l0 -x-`), 2.03 still writes 4,018,196 bytes against 1.65's model
   at 4,019,306: 1,110 bytes better with no preprocessing at all. Their context
   model was stronger. This is what the 2.1 models address, without an LZP.
2. **Their LZP.** Worth about 0.2-0.3%: on enwik8, `-l0` gives 20,765,524 and
   the optimum `-l64` gives 20,722,105.

The LZP was implemented here and is **not used**, because measured against the
BWT it loses: with our stage enabled, `nci` went from 1,227,055 to 1,521,590
bytes and `xml` from 394,641 to 437,134. The BWT and the context model already
exploit those repetitions, and replacing a run with a length removes the
context they use. `bcm-ex` therefore picks "no LZP" for every sample, which is
why flags bit 1 is reserved rather than in use.

### Speed of 2.0

Same files, 100 MB blocks, one thread, native Windows 7 SP1 x64:

| file | bcm-ex 2.0 | BCM 2.03 |
|---|---:|---:|
| dickens | 1.52 s | 1.51 s |
| samba | 3.04 s | 2.40 s |
| mozilla | 8.55 s | 7.12 s |
| enwik8 | 17.30 s | 16.26 s |
| **total, 13 files** | **50.7 s** | **45.2 s** |

2.03 was about 11% faster and used about 38% more memory (665 MB against
481 MB on enwik8 with 100 MB blocks). Both figures come from
`GetProcessMemoryInfo`, the kernel's own peak.

### Memory of 2.0

About **5 bytes of RAM per byte of block** plus a few hundred KB of model,
single-threaded:

| block | input | peak RSS |
|---|---:|---:|
| `-b16` | 30 MB | 84 MB |
| `-b100` | 30 MB | 145 MB |
| `-b100` | 100 MB | 481 MB |

The block is capped at the input size, so `-b100` on a 30 MB file behaves like
`-b30`. That is still true in 2.1.

## Reproducing

```sh
bcm -m1 -b100 -f file file.bcm && stat -c%s file.bcm
/usr/bin/time -v bcm -m1 -b100 -f file file.bcm    # peak RSS
```

The last line bcm prints, `X -> Y in Z sec`, is wall-clock time.

The BCM 2.03 figures come from `bcm.exe` 2.03
(<https://compressme.net/bcm203.zip>) run with `-b100m -l64`, which is its best
setting on this corpus. Speed on other hardware will differ; the ratios will
not.
