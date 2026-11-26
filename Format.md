# Format

The `.bcm` stream is BCM 1.65's. This page describes it well enough to write a
decoder; the authoritative source is `src/bcm.cpp`.

There is **no version field**. The file starts with a four-byte magic and then
the coded data, so every stream ever produced by BCM has the same layout.

## Layout

```
"BCM!"            4 bytes, the magic (BCM_ID 0x214D4342, little-endian)
<coded stream>    an arithmetic-coded bit stream, described below
```

The coded stream is a sequence of blocks followed by an end marker:

```
block:
    block_length  32 bits, coded with p = 0.5
    bwt_index     32 bits, coded with p = 0.5
    data          block_length bytes, each coded by the context model
end:
    0             32 bits, the end marker (a block length of zero)
    crc32         32 bits
```

- `block_length` is the number of bytes in the block. **The first block's
  length sets the block size for the whole stream**: later blocks may be
  shorter (a short last block) but never longer. A decoder allocates from the
  first one.
- `bwt_index` is the primary index returned by the BWT: where the original
  string starts in the sorted rotations. It is at least 1 for a non-empty
  block.
- `crc32` is the CRC-32 (the usual reflected polynomial `0xEDB88320`) of the
  whole uncompressed input, not of a block. A decoder can only check it at the
  end, which is why a damaged stream is often detected late.

The four magic bytes are the only thing outside the arithmetic coder. Everything
else, including the block lengths, goes through it, which is why the
compressed size of a tiny file can be a few bytes larger than the input.

## The arithmetic coder

A 32-bit range coder, most significant byte first:

- `low = 0`, `high = 0xFFFFFFFF`.
- To code a bit with probability `p` (scaled so that `p` is out of `2^P_LOG`,
  and `p` is the probability of a 1):
  `mid = low + ((high - low) * p >> P_LOG)`; a 1 sets `high = mid`, a 0 sets
  `low = mid + 1`.
- Renormalise while `(low ^ high) < 2^24`: emit `low >> 24`, shift `low` and
  `high` left by 8 and set the low byte of `high` to `0xFF`.

`low` is flushed as four bytes at the end. The decoder mirrors this: it fills
`code` with four bytes at the start and shifts a byte in whenever it
renormalises. The encoder does not flush the last bytes before the final
`Flush()`, so the decoder reads a few bytes past the end of the stream at the
very end; a decoder must tolerate that (BCM 1.65 does, by reading whatever the
C library returns) or account for it.

## The model

Each byte of a block is coded as 8 binary decisions, most significant bit
first, with a binary tree of contexts (`ctx` starts at 1; a 1 bit makes
`ctx = 2*ctx+1`, a 0 bit `ctx = 2*ctx`). The probabilities come from three
tables combined:

| Table | Size | Adaptation rate | What it captures |
| --- | --- | --- | --- |
| `counter0[256]` | one per tree node | 1/4 | order-0: the bit at this node, any context |
| `counter1[256][256]` | per previous byte | 1/16 | order-1: the previous byte |
| `counter1[c2][ctx]` | per byte before that | 1/16 | order-2, mixed in at weight 2/16 |
| `counter2[2][256][17]` | per node, SSE | 1/64 | refines the mixed probability |

The mixed probability is `p = ((p0 + p1) * 7 + p2 * 2) >> 4`, then a secondary
symbol estimation stage interpolates linearly between 17 buckets over
`[0, 65536)`, and the result is scaled by 4 before coding. `counter2`'s first
index is a run flag: 1 when the last three bytes were equal, 0 otherwise, so
runs get their own statistics.

Counters are 16-bit probabilities with `p = 32768` (0.5) at the start, updated
by `p += (0xFFFF - p) >> rate` on a 1 and `p -= p >> rate` on a 0. The SSE
buckets start linearly spaced over the full range.

## Reconstructing the block

Decoding a block is: read `block_length`, read `bwt_index`, then read
`block_length` bytes (each through the model). What comes out is the BWT of the
original block. To invert it:

1. Count the occurrences of each symbol and turn that into starting offsets
   (`cnt[257]`, with `cnt[i+1]` holding symbol `i`'s count).
2. Build the "next" permutation: for each position `i` in the transformed
   string, `ptr[cnt[c]++] = i - (i < bwt_index)`.
3. Walk: `p = bwt_index - 1`, and for each output byte, find the symbol `c`
   such that `cnt[c] <= p < cnt[c+1]` (BCM does this with a binary search over
   128, 64, 32, ...), emit it, then `p = ptr[p]`.

Step 3 is where BCM 1.65 could crash: on a damaged stream the walk can produce
a `p` of -1 or beyond the block, and `ptr[p]` then reads outside the array.
bcm-ex checks it. See [Safety fixes](Safety-Fixes).

## Notes for an implementer

- The block size is chosen at compression time and stored in the stream, so a
  decoder never needs to be told. `-b100` produces one block of up to 100 MB.
- Memory for decoding is about 5 bytes per byte of the block (the block plus
  one `int` per byte) plus the model's tables, which are a few hundred KB.
- An empty input is legal: one block of length zero does not appear, the stream
  is just the magic, the end marker and the CRC.
