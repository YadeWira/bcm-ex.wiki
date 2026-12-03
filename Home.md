# Home

**bcm-ex** is a maintained line of [BCM](https://github.com/FS-make-simple/bcm),
Ilya Muravyov's BWT file compressor: two new context-mixing models, the `BCM2`
container, and reading of every `BCM!` stream BCM 1.x wrote. Lossless.

```sh
bcm file              # -> file.bcm
bcm -d file.bcm       # -> file
```

| Set (bcm-ex 2.1, 100 MB blocks) | Original | `-m1` (default) | `-m2` | BCM 2.03 |
| --- | ---: | ---: | ---: | ---: |
| Silesia | 211,938,580 | 45,059,460 | 44,894,070 | 45,848,916 |
| enwik8 | 100,000,000 | 20,577,437 | 20,533,317 | 20,722,105 |

- **Integrity.** Every stream carries the CRC-32 of the original, checked on
  every decompression and by `bcm -t`. A damaged or forged stream is refused
  with exit 1; it never crashes the decoder.
- **Compatibility.** Every stream any version of bcm-ex or BCM 1.x wrote still
  decodes; the BCM 1.65 streams are checked on every push. See
  [Compatibility and format](Compatibility-and-format).
- **Same bytes everywhere.** Linux x86_64, i386 and ARM64, Windows x64 and x86,
  and macOS write the same stream, with any number of threads.

Current release: **[v2.1.1](https://github.com/YadeWira/bcm-ex/releases/tag/v2.1.1)**.

## The c-ex family

bcm-ex is one of the maintained compressor lines that share this wiki layout
and command-line conventions:

| Project | Upstream | Kind |
| --- | --- | --- |
| [bcm-ex](https://github.com/YadeWira/bcm-ex) | BCM (Ilya Muravyov) | BWT + context mixing |
| heatshrink-ex | heatshrink | LZSS for embedded systems |
| lizard-ex | Lizard | LZ77 + Huffman |
| lz5-ex | LZ5 | LZ77 |
| lzham-ex | LZHAM | LZ77 + adaptive Huffman |
| lzfse-ex | LZFSE (Apple) | LZ77 + finite state entropy |
| ultra-fast-lzma2 | fast-lzma2 | LZMA2 library |
| FreeArc-ex | FreeArc | archiver |

## Pages

| Page | What it covers |
| --- | --- |
| [Installing](Installing) | the release archives, checksums, first run |
| [Using bcm](Using-bcm) | every option, output names, pipes, exit status |
| [Compression levels](Compression-levels) | the three models and the block size |
| [Compatibility and format](Compatibility-and-format) | what reads what, and the `BCM2` and `BCM!` streams |
| [Benchmarks](Benchmarks) | size, speed and memory, against BCM 1.65 and 2.03 |
| [Safety and robustness](Safety-and-robustness) | damaged input, fuzzing, what bcm does not do |
| [Platforms](Platforms) | what is built and tested where |
| [Building](Building) | every platform, cross-compiling, the Makefile |
| [Testing](Testing) | the suites, the fuzzer, the cross checks |
| [Source layout](Source-layout) | what each file does |
| [Releases](Releases) | every version in one line |
| [FAQ](FAQ) | short answers, and where to report a bug |
| [History](History) | where BCM comes from and what each release changed |

bcm-ex has no library API; it is a command-line program.
