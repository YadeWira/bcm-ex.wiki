# bcm-ex

**bcm-ex** is the extended line of [BCM](https://github.com/FS-make-simple/bcm),
Ilya Muravyov's BWT-based compressor: the BCM 1.65 code base, kept alive and
made to build and run on current systems, with **the compressed stream
unchanged**.

- **Byte-compatible with BCM 1.65.** Same `.bcm` files in both directions: a
  stream written here decodes with `bcm` 1.65 and the other way round. For the
  same input and block size, both write the same bytes — checked against the
  official `bcm.exe` 1.65 on every push. See [Compatibility](Compatibility).
- **Builds where BCM 1.65 does not.** Linux x86, x86_64 and ARM64; Windows x86
  and x64 (Windows 7 SP1 or newer); macOS arm64. See [Building](Building).
- **No external dependencies.** `libsais` is vendored and linked statically, so
  `make` produces a single self-contained executable.
- **Safer on damaged input.** A corrupted or truncated stream is reported
  instead of trusted. See [Safety fixes](Safety-Fixes).
- **Files past 2 GB on 32-bit builds**, including the Windows ones.

Current release: **[v1.66.1](https://github.com/YadeWira/bcm-ex/releases/tag/v1.66.1)**.

## Pages

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | build, the `bcm` command line, a first file |
| [Building](Building) | every platform, cross-compiling, the Makefile variables |
| [Compatibility](Compatibility) | the byte-for-byte guarantee and how it is checked |
| [Format](Format) | the `.bcm` stream, in enough detail to write a decoder |
| [Command line](Command-Line) | every option, and what 1.65 did with it |
| [Platform support](Platform-Support) | what is tested where, and what is not |
| [Safety fixes](Safety-Fixes) | what was wrong in 1.65 and how it behaves now |
| [Testing](Testing) | the suites, the fuzzer, the cross checks |
| [Benchmarks](Benchmarks) | size and speed against 1.65 and other compressors |
| [History](History) | where BCM comes from and what this line changed |
| [FAQ](FAQ) | short answers |
