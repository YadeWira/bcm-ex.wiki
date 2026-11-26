# Safety fixes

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

**Fixed** by checking `p` before the lookup:

```c
if (p < 0 || p >= n) {
    fprintf(stderr, "Corrupt input!\n");
    exit(1);
}
```

### A block size from the header was allocated unchecked

The first block's length in the stream is used to allocate the decoder's
buffers. A stream claiming a block of 2 GB would make the decoder try to
allocate it. **Fixed**: the value is capped at 2047 MB (the encoder's own
maximum) and anything larger is reported as corrupt.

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
- **A malicious stream can still make the decoder allocate up to 2 GB** (one
  block of 2047 MB, which needs about 10 GB of RAM with the `int` array). That
  is the format's cost, not a bug; the cap stops anything larger.

## The fuzzer

`tests/fuzz-decoder.sh` damages a valid stream in five ways (flipped bit,
random byte, truncation, a run of garbage, appended bytes), decodes each case
and requires that the program either rejects it or produces exactly the
original data, never a crash and never a wrong file accepted:

```console
$ sh tests/fuzz-decoder.sh ./bcm 300
300 damaged streams: 238 rejected, 62 accepted with the correct output, 0 crashes
```

It runs in CI under ASan+UBSan and was also run on real ARM64 hardware.
