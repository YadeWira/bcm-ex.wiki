# Releases

Newest first. "Format" says whether streams written by that version can be
read by the one before it. Every version reads everything earlier versions
wrote. The details of each release are in [History](History#bcm-ex).

| Version | Date | What changed | Format |
| --- | --- | --- | --- |
| [2.3.1](https://github.com/YadeWira/bcm-ex/releases/tag/v2.3.1) | 2026-12-04 | `doc/STREAM.md` now defines models 1 and 2 in full; the library returns `BCMEX_NO_MEMORY` (-2) when memory runs out, apart from a damaged block (-1). The command line is unchanged | `BCM2` unchanged; same bytes as 2.1 |
| [2.3.0](https://github.com/YadeWira/bcm-ex/releases/tag/v2.3.0) | 2026-12-04 | The codec as a library: `src/bcmex.h` compresses and decompresses one block in memory (reentrant, no OpenMP, errors returned); `doc/STREAM.md` specifies the formats byte by byte. The command line is unchanged | `BCM2` unchanged; same bytes as 2.1. New: the raw block of the library |
| [2.2.1](https://github.com/YadeWira/bcm-ex/releases/tag/v2.2.1) | 2026-12-04 | `-j0` uses at most 8 threads (more only spun: ten times the CPU, and slower); paths longer than 260 characters work on Windows (`\\?\` prefix) | `BCM2` unchanged; same bytes as 2.1 |
| [2.2.0](https://github.com/YadeWira/bcm-ex/releases/tag/v2.2.0) | 2026-12-04 | The c-ex command line: `a`, `x`, `t`, `info`, `bench`, `selftest`; atomic writes (temporary file, fsync, rename); compression verified by decoding; several files per run; `-o`, `--output-dir`, `--stdout`, `--max-memory`, `--max-output`, `--json`, `-q`, progress bar; exit 3 for internal errors. The classic syntax still works | `BCM2` unchanged; same bytes as 2.1 |
| [2.1.1](https://github.com/YadeWira/bcm-ex/releases/tag/v2.1.1) | 2026-12-02 | The output can no longer be the input (`bcm -f a a` destroyed it); no overwrite prompt without a terminal; usage errors exit 2; `-d` without `.bcm` asks for the output name | `BCM2` unchanged; same bytes as 2.1 |
| [2.1](https://github.com/YadeWira/bcm-ex/releases/tag/v2.1) | 2026-11-26 | Two mixing models, `-m1` (default) and `-m2`, smaller than BCM 2.03 on every Silesia file; `libsais_unbwt` (2x faster decompression); `-j#` threads; forged headers refused sooner | `BCM2` unchanged; methods 1 and 2 are new, 2.0 refuses them. `-m0` is what 2.0 wrote |
| [2.0](https://github.com/YadeWira/bcm-ex/releases/tag/v2.0) | 2026-11-26 | New `BCM2` container with a method byte and filters; automatic x86 filter (−15.8% on executables); still reads every `BCM!` stream | **changed**: 1.x cannot read `BCM2` |
| [1.66.1](https://github.com/YadeWira/bcm-ex/releases/tag/v1.66.1) | 2026-11-26 | Fixes the release build (the Windows binaries); compressor unchanged from 1.66 | `BCM!`, as 1.65 |
| [1.66](https://github.com/YadeWira/bcm-ex/releases/tag/v1.66) | 2026-11-26 | First release: builds on current systems, vendored libsais, safety fixes for damaged input, `-t`, `-` for pipes | `BCM!`, as 1.65 |
