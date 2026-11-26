# Benchmarks

The interesting comparison is with **BCM 2.03**, Muravyov's closed-source 2.x.
Everything here was measured on the same machine (Xeon E5-2697A v4, Debian 13,
gcc 14.2), 100 MB blocks, one core, with the 2.03 binary run natively on
Windows 7 SP1 and again under wine for the cross-checks; sizes agree exactly
between the two environments.

## Silesia (211,938,580 bytes)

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

## enwik8 (100,000,000 bytes)

| | size |
|---|---:|
| bcm-ex 1.66 | 20,789,667 |
| **bcm-ex 2.0** | **20,789,673** |
| BCM 2.03 | 20,722,105 |

0.32% larger than 2.03.

## Where the gain comes from: the x86 filter

bcm-ex 2.0 keeps the 1.65 model, so its only change in size is the filter. On
`ooffice`, a Windows DLL:

| | size |
|---|---:|
| no filter | 2,543,053 |
| **filter** | **2,142,069** (−15.77%) |

BCM 2.03 gets −15.63% on the same file, so this filter is slightly better than
theirs. On everything else it is disabled automatically: it rewrites 0.24% of
`mozilla` and 0% of the text files, and forcing it on there costs up to 0.8%.

## Why 2.03 still wins overall

Two things, and only one of them is the LZP:

1. **A better model.** In `samba`, with the filter disabled and the LZP
   disabled (`-l0 -x-`), 2.03 still writes 4,018,196 bytes against our
   4,019,306: 1,110 bytes better with no preprocessing at all. Their context
   model is stronger.
2. **Their LZP.** Worth about 0.2-0.3%: on enwik8, `-l0` gives 20,765,524 and
   the optimum `-l64` gives 20,722,105.

The LZP was implemented here and is **not used**, because measured against the
BWT it loses: with our stage enabled, `nci` went from 1,227,055 to 1,521,590
bytes and `xml` from 394,641 to 437,134. The BWT and the context model already
exploit those repetitions, and replacing a run with a length removes the
context they use. `bcm-ex` therefore picks "no LZP" for every sample, which is
why flags bit 1 is reserved rather than in use.

## Speed

Same files, 100 MB blocks, native Windows 7 SP1 x64:

| file | bcm-ex 2.0 | BCM 2.03 |
|---|---:|---:|
| dickens | 1.52 s | 1.51 s |
| samba | 3.04 s | 2.40 s |
| mozilla | 8.55 s | 7.12 s |
| enwik8 | 17.30 s | 16.26 s |
| **total, 13 files** | **50.7 s** | **45.2 s** |

2.03 is about 11% faster and uses about 38% more memory (665 MB against 481 MB
on enwik8 with 100 MB blocks). Both figures come from
`GetProcessMemoryInfo`, the kernel's own peak.

## Memory

About **5 bytes of RAM per byte of block** plus a few hundred KB of model:

| block | input | peak RSS |
|---|---:|---:|
| `-b16` | 30 MB | 84 MB |
| `-b100` | 30 MB | 145 MB |
| `-b100` | 100 MB | 481 MB |

The block is capped at the input size, so `-b100` on a 30 MB file behaves like
`-b30`.

## Reproducing

```sh
bcm -b100 -f file file.bcm && stat -c%s file.bcm
/usr/bin/time -v bcm -b100 -f file file.bcm        # peak RSS
```

The BCM 2.03 figures come from `bcm.exe` 2.03
(<https://compressme.net/bcm203.zip>) run with `-b100m -l64`, which is its best
setting on this corpus. Speed on other hardware will differ; the ratios will
not.
