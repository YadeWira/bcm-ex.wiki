# Safety and robustness

BCM 1.65 is a compressor from 2021 that assumes its input was produced by
itself. Feeding it a damaged file is undefined behaviour, and on Windows it is
a crash. This line keeps the format and fixes the behaviour.

## What was wrong

### `ptr[-1]` in the inverse BWT

When decompressing, the inverse BWT walks the "next" permutation:

```c
int p = idx - 1;
for (int i = 0; i < n; ++i) {
    /* find c such that cnt[c] <= p < cnt[c+1] */
    buf[i] = c;
    p = ptr[p];        /* BCM 1.65: no check on p */
}
```

In a valid stream the walk is consistent and reaches `p == -1` exactly on the
last step. In a damaged one, `p` can become `-1` earlier, or larger than the
block, and the next iteration reads `ptr[-1]` or past the array.

This is not theoretical. With the official `bcm.exe` 1.65:

```console
$ wine bcm.exe -d corrupted.bcm out
Decompressing 'corrupted.bcm':
wine: Unhandled page fault on read access to FFFFFFFFFFFFFFFF
```

Same for a truncated stream. On Linux the same file usually happens to hit the
CRC check first and print `CRC error!`, which is why the bug is easy to miss.

**Fixed** in 1.66 by checking `p` before the lookup:

```c
if (p < 0 || p >= n) {
    fprintf(stderr, "Corrupt input!\n");
    exit(1);
}
```

In 2.1 this loop is gone: the inverse BWT is `libsais_unbwt`, which is also
much faster. The decoder checks that the BWT index is in `1..n` and counts the
byte frequencies itself as it decodes, and with those any damaged block makes
libsais follow a permutation of `0..n`, so it cannot read or write outside its
arrays. A damaged block decodes to wrong bytes, which the CRC rejects.

### A block size from the header was allocated unchecked

The first block's length in the stream is used to allocate the decoder's
buffers. A stream claiming a block of 2 GB would make the decoder try to
allocate it. **Fixed** in 1.66: the value is capped at 2047 MB (the encoder's
own maximum) and anything larger is reported as corrupt.

In 2.1 the cap is tighter for `BCM2` streams: their header states the block
size the encoder used, and a block longer than that is refused before any
memory is reserved for it:

```console
$ bcm -t crafted.bcm
Corrupt input: block size 1048577 is out of range
```

### A damaged length kept the decoder running

A cap on the block size is not enough when the input is a few hundred bytes
and the length says 2 GB: the decoder used to keep running the model for as
many bytes as the block claimed, reading past the end of the file (which
returns nothing) and decoding garbage. One case, measured: a 506-byte BCM 1.x
file that declared a 2047 MB block kept the 2.0 binary busy for more than two
minutes, reserving up to 10 GB.

**Fixed** in 2.1: a valid stream is read at most a few bytes past its end, so
the decoder stops with `Unexpected end of file` once it has asked for more
than 1024 bytes past the end. The same file is now rejected in 0.5 s, using
11 MB.

### Unaligned loads in the CRC

The CRC read its words through `*reinterpret_cast<const U32*>(s)`, which is
undefined behaviour in C++ and faults on targets that require aligned access.
**Fixed** by assembling the word from bytes, which compilers turn back into one
load:

```c
static inline U32 LoadU32LE(const U8* p)
{
    return U32(p[0]) | (U32(p[1]) << 8) | (U32(p[2]) << 16) | (U32(p[3]) << 24);
}
```

This was found by running the new binary on a real ARM64 machine; x86 tolerates
unaligned access and would never have shown it.

### Windows standard streams in text mode

Windows opens `stdin` and `stdout` in text mode: reading translates CRLF to LF
and stops at `0x1A`, writing turns every LF into CRLF. A compressed stream
going through a pipe was silently damaged. **Fixed** with `_setmode(_O_BINARY)`
in `src/platform.h`, called when `-` is used.

### `exit(1)` when copying the input's timestamps failed

After writing a correct output file, BCM 1.65 copied the input's modification
time and called `exit(1)` if that failed, leaving a valid file behind and a
failure status. **Fixed**: it reports and continues.

## What is still true

- **A stream is only verified at the end.** The CRC covers the whole input, so
  a damaged file can decode to wrong bytes before the check fails, and the
  partial output has already been written. Use `-t` when you only want to know
  whether a file is intact; it writes nothing.
- **The format has no checksums per block.** That is 1.65's design and changing
  it would break compatibility, which is the one thing this line will not do.
- **A stream that really holds a block of 2047 MB needs the memory for it**
  (about 10 GB with the `int` array of the inverse BWT). That is the format's
  cost, not a bug; the cap stops anything larger, and since 2.1 a stream that
  only *claims* such a block, without the data, stops early (see above).

## The fuzzer

`tests/fuzz-decoder.sh` damages a valid stream in five ways (flipped bit,
random byte, truncation, a run of garbage, appended bytes), decodes each case
and requires that the program either rejects it or produces exactly the
original data, never a crash and never a wrong file accepted. A third argument
picks the model the stream is written with:

```console
$ sh tests/fuzz-decoder.sh ./bcm 300 2
300 damaged streams: 240 rejected, 60 accepted with the correct output, 0 crashes
```

For 2.1 it was run on each of `-m0`, `-m1` and `-m2`, also under ASan+UBSan,
with no crash. It runs in CI under ASan+UBSan and was also run on real ARM64
hardware.

## Writing the output

| Case | What happens |
| --- | --- |
| The output exists, no `-f` | on a terminal, asks `Overwrite (y/n)?` (anything but `y` leaves it alone, exit 1); without a terminal, or with the data on standard input, refused at once with exit 1 (since 2.1.1; 2.1 read the answer from standard input). A file that appears while bcm runs is not replaced either: the final rename refuses it |
| The output is the input (same name, hard link, symlink, or standard input redirected from it) | refused with exit 1, also with `-f` (since 2.1.1; 2.1 truncated the input) |
| The run is interrupted (Ctrl+C, kill), or the disk fills | no file under the final name (since 2.2). The data goes to `.NAME.PID.bcmtmp` beside the output, is fsynced, then renamed, and the directory is fsynced. Ctrl+C, SIGTERM and SIGHUP delete the temporary file; after a `kill -9` or a power cut, `--clean-temps` removes it later |
| The compressor wrote a wrong stream | caught before the rename: `a` decodes the new stream and compares it with the input (since 2.2; `--no-verify` skips it). Exit 3, nothing kept |
| A damaged stream is decompressed | the CRC-32 fails before the rename: no output file, exit 1 (up to 2.1.1 a partial output was left) |
| The output is a device or a FIFO (`/dev/null`, `NUL`) | written in place: no temporary file and no rename, so the device is never replaced by a file (since 2.2) |
| The input changes while it is compressed | detected by its size and modification time; exit 1, nothing kept |
| Writing to a pipe | no temporary file, nothing to clean. A reader that goes away (`| head`) ends bcm with exit 141, and a staging file of `--stdout --verify` is deleted. `x --stdout` warns when a CRC error comes after data was already written |

## What it does not do

- **Repair.** A damaged stream is refused, not patched; there is no recovery
  record.
- **Authenticate.** The CRC-32 detects accidental damage. It is not a
  signature: anyone can write a valid stream with any content.
- **Guess limits for you.** Decoding reserves what the header's block size
  needs (about 5 bytes per byte of block plus the model), bounded by the
  2047 MB maximum. For untrusted files, `--max-memory=SIZE` refuses a stream
  that needs more before anything is reserved, and `--max-output=SIZE` stops a
  stream that decodes to more than SIZE (since 2.2).

Found a crash, a hang or a file that does not round-trip? See
[where to report a bug](FAQ).
