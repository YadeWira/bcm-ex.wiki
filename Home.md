# Home

**bcm-ex** is the extended line of [BCM](https://github.com/FS-make-simple/bcm),
Ilya Muravyov's BWT-based compressor: the BCM 1.65 code base, kept alive and
made to build and run on current systems.

Version 2 changes what the project promises. Instead of writing a stream that
BCM 1.65 can read, it **keeps reading everything 1.x wrote** and writes a new
container that can carry a preprocessing stage. See
[Compatibility](Compatibility) for why, and what is lost and gained.

- **Reads BCM 1.x.** `BCM!` streams from BCM 1.65 and from bcm-ex 1.x decode
  byte for byte. BCM 2.03 does not do this: it answers `BCM1 is not supported`.
- **Writes `BCM2`.** A four-byte magic, flags, a method byte and the block size,
  followed by the same block stream the compressor has always produced.
- **An x86 filter that decides for itself.** −15.8% on executables, and it
  stays out of the way on everything else.
- **Builds where BCM 1.65 does not.** Linux x86, x86_64 and ARM64; Windows x86
  and x64 (Windows 7 SP1 or newer); macOS arm64.
- **Safer on damaged input.** A corrupted or truncated stream is reported
  instead of trusted.

Current release: **[v2.0](https://github.com/YadeWira/bcm-ex/releases/tag/v2.0)**.

## Pages

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | build, the `bcm` command line, a first file |
| [Building](Building) | every platform, cross-compiling, the Makefile variables |
| [Compatibility](Compatibility) | what v2 keeps, what it drops, and why |
| [Format](Format) | the `BCM2` stream and the `BCM!` one it still reads |
| [Command line](Command-Line) | every option |
| [Platform support](Platform-Support) | what is tested where |
| [Safety fixes](Safety-Fixes) | what was wrong in 1.65 and how it behaves now |
| [Testing](Testing) | the suites, the fuzzer, the cross checks |
| [Benchmarks](Benchmarks) | size and speed against 1.65 and against BCM 2.03 |
| [History](History) | where BCM comes from and what this line changed |
| [FAQ](FAQ) | short answers |
