# Format

bcm-ex 2 reads two formats and writes one. This page describes both, well
enough to write a decoder. The authoritative source is `src/bcm.cpp`,
`src/x86f.h`.

## `BCM2`, what v2 writes

```
"BCM2"            4 bytes, the magic (BCM2_ID 0x324D4342, little-endian)
flags             1 byte    bit 0: x86 BCJ filter   bit 1: LZP (reserved)
method            1 byte    must be 0: the BCM context model
block size        4 bytes   little-endian, the size the encoder used
```

Then the block stream, which is **identical in layout to BCM 1.65's**:

```
block:
    block_length  32 bits, coded with p = 0.5
    bwt_index     32 bits, coded with p = 0.5
    data          block_length bytes, each coded by the context model
end:
    0             32 bits, the end marker
    crc32         32 bits, of the whole uncompressed input
```

Why the layout was kept: the model, the arithmetic coder, the encoder and the
decoder are then reused unchanged, and the only new thing in the hot path is
the optional filter. A v2 stream with `flags == 0` differs from a v1 stream
only in the two extra header bytes.

The `block size` field exists so a decoder can allocate before the first block
is read, and so a stream can be inspected without decoding it.

### The flags

| Bit | Name | Meaning |
| --- | --- | --- |
| 0 | `BCM2_FLAG_X86` | An x86 BCJ filter was applied to the block bytes, before the model. |
| 1 | `BCM2_FLAG_LZP` | Reserved. The LZP stage measured worse with the BWT on every sample and is not written; a decoder must refuse it rather than guess. |

The filter is applied **per block**, with its state carried across blocks so a
call whose four offset bytes straddle a boundary is still handled. The CRC and
the block lengths describe the **original** bytes, so the filter is undone
before the CRC is computed.

### Choosing the filter

Encoding looks at the first block of input and decides:

1. A `MZ`, `ELF`, Mach-O or Java class header means machine code: filter.
2. Otherwise the filter is run on a copy of the block and the bytes it changes
   are counted. Above 1% it is engaged.

Measured on Silesia: it rewrites 9.43% of `ooffice` (a Windows DLL), 0.24% of
`mozilla` (a tar of mixed files) and 0% of the text files. The threshold sits
between those, and `-x+` / `-x-` override the decision.

## `BCM!`, what v2 still reads

The BCM 1.65 format, unchanged and still supported for reading:

```
"BCM!"            4 bytes
<the same block stream as above>
```

There is no version field and no header beyond the magic. The first block's
length sets the block size for the whole stream. `-b` is never needed when
decompressing, because the block size travels in the stream.

## The arithmetic coder and the model

Unchanged since 1.65; see the [History](History) page for the design and
`src/bcm.cpp` for the constants. In short:

- A 32-bit range coder, most significant byte first, `low` flushed at the end.
- Each byte is 8 binary decisions over a tree of contexts.
- Probabilities come from an order-0 table, an order-1 table (the previous
  byte), a second order-1 table (the byte before that, mixed in at 2/16), and a
  two-state SSE stage with 17 buckets that refines the mixed probability.
- Counters are 16-bit probabilities with different adaptation rates per table.

The decoder reads a few bytes past the end of the stream at the very end; that
is inherent to how 1.65 flushes, and a decoder must tolerate it.

## Notes

- **Two different formats share the name `BCM2`.** BCM 2.03 also writes a
  `BCM2` magic, with its own variable-length header, an LZP stage and a
  different model. The payloads have no byte in common and neither reads the
  other. If you are writing a decoder, check the `method` byte and the header
  length, not just the magic.
- **An empty input** is a header, then the end marker and the CRC.
- **Memory** when decoding is about 5 bytes per byte of block, plus a few
  hundred KB of model tables; the block size in the header caps it.
