# Compatibility and format

Version 2 changed what this project promises. This page says exactly what it
keeps and what it gives up, because the two are not the same thing.

## What v2 keeps

**Every `BCM!` stream ever written can still be read.** Files from BCM 1.65 and
from bcm-ex 1.x decode to the original bytes, byte for byte, and `-t` verifies
them.

That is checked on every push against streams recorded from the official
`bcm.exe` 1.65, kept in `tests/compat165/` so the test needs neither wine nor a
copy of the original binary:

```console
$ sh tests/check-compat.sh ./bcm
all 18 checks passed (reads BCM 1.65; writes BCM2)
```

BCM 2.03 does **not** do this. Give it any 1.x file and it answers:

```
file.bcm: BCM1 is not supported
```

and patching the magic to `BCM2` gives `Corrupt input`, so there is no 1.x
decoder inside it: only the refusal. Every 2.0x version behaves the same.

## What v2 gives up

**It no longer writes streams that BCM 1.65 can read.** The output starts with
`BCM2` and carries a header that 1.x does not understand. This is the price of
adding a preprocessing stage and a method field, and it is the same trade BCM
itself made when it went from 1.65 to 2.00.

bcm-ex 1.66 wrote byte-identical output to BCM 1.65. That property is gone, and
`check-compat.sh` no longer tests it, because it would be testing something the
project no longer does. What replaced it is the reading direction.

If you need byte-identical output to BCM 1.65, pin bcm-ex 1.66.1.

## 2.1 and 2.0

bcm-ex 2.1 keeps the `BCM2` container as it is and gives meaning to the method
byte, which 2.0 reserved and always wrote as 0:

- **2.1 reads everything 2.0 wrote.** A 2.0 file is method 0, which 2.1 still
  decodes with the same model.
- **2.1 with `-m0` writes what 2.0 wrote**, byte for byte. That is pinned in
  `tests/run-tests.sh` by the digest of a stream.
- **2.0 cannot read 2.1's default output.** `-m1` and `-m2` write method 1 and
  2, and 2.0 answers `Unsupported method 1` (or `2`) rather than decoding
  them with the wrong model. Use `-m0` when a 2.0 decoder has to read the
  file.
- A method that 2.1 does not know (3 and up) is refused the same way, so a
  later model will not be decoded by mistake.

## Who can read what

Rows are what wrote the file, columns what reads it:

| | BCM 1.65 | bcm-ex 1.x | bcm-ex 2.0 | **bcm-ex 2.1** | BCM 2.03 |
|---|:--:|:--:|:--:|:--:|:--:|
| BCM 1.65 (`BCM!`) | ✓ | ✓ | ✓ | **✓** | ✗ |
| bcm-ex 1.x (`BCM!`) | ✓ | ✓ | ✓ | **✓** | ✗ |
| bcm-ex 2.0 (`BCM2`, method 0) | ✗ | ✗ | ✓ | **✓** | ✗ |
| **bcm-ex 2.1 `-m0`** (method 0) | ✗ | ✗ | ✓ | **✓** | ✗ |
| **bcm-ex 2.1 `-m1`, `-m2`** (method 1, 2) | ✗ | ✗ | ✗ | **✓** | ✗ |
| BCM 2.03 (`BCM2`, theirs) | ✗ | ✗ | ✗ | ✗ | ✓ |

The two `BCM2` formats are **not** the same format. bcm-ex 2 and BCM 2.03
share the magic and the idea of a header, nothing else: their payloads have no
byte in common and neither can read the other. Naming it `BCM2` was a mistake
worth flagging; see the note at the end of [Format](Compatibility-and-format#format).

## The old promise, for reference

Up to 1.66.1 this project could say:

> For the same input and block size, bcm-ex writes exactly the same bytes as
> bcm 1.65.

That was verified with size and MD5 of recorded streams, and it is why
`libsais` is pinned and why `tests/check-libsais.sh` exists. All of that history
is still in the repository and in the tags; it is simply no longer the promise
of the current version.

## Upstream

The upstream repository is kept as a remote (`upstream`). BCM 1.65 is imported
in this repository's history, and the tests decide whether a change is safe.

## Format

bcm-ex 2 reads two formats and writes one. This section describes both, well
enough to write a decoder. The authoritative source is `src/bcm.cpp`,
`src/x86f.h`, and for the models of methods 1 and 2 `src/cm1.h` and
`src/cm2.h`.

### `BCM2`, what v2 writes

```
"BCM2"            4 bytes, the magic (BCM2_ID 0x324D4342, little-endian)
flags             1 byte    bit 0: x86 BCJ filter   bit 1: LZP (reserved)
method            1 byte    0: BCM's model   1: mixing, fast   2: mixing, strong
block size        4 bytes   little-endian, the size the encoder used
```

Then the block stream, which is **identical in layout to BCM 1.65's**:

```
block:
    block_length  32 bits, coded with p = 0.5
    bwt_index     32 bits, coded with p = 0.5
    data          block_length bytes, each coded by the method's model
end:
    0             32 bits, the end marker
    crc32         32 bits, of the whole uncompressed input
```

Why the layout was kept: BCM's model, the arithmetic coder, the encoder and
the decoder are then reused unchanged, and a new model only has to code the
bytes of a block. A v2 stream with `flags == 0` and `method == 0` differs from
a v1 stream only in the extra header bytes. The block layout is the same for
every method; only the model that codes `data` changes.

The `block size` field exists so a decoder can allocate before the first block
is read, and so a stream can be inspected without decoding it. It is also a
limit: no block in the stream is longer, and bcm-ex 2.1 refuses a block that
claims to be, before allocating anything for it.

#### The method

| Value | Model | Written by |
| --- | --- | --- |
| 0 | BCM's model, as in 1.65 | bcm-ex 2.0 (always), 2.1 with `-m0` |
| 1 | logistic mixing, fast (`src/cm1.h`) | bcm-ex 2.1, the default |
| 2 | logistic mixing, strong (`src/cm2.h`) | bcm-ex 2.1 with `-m2` |

bcm-ex 2.0 reserved this byte and always wrote 0, so it refuses methods 1 and
2 with `Unsupported method`. 2.1 reads 0, 1 and 2, and refuses any other value
the same way rather than guess. A decoder must do the same: the models share
nothing but the arithmetic coder.

#### The flags

| Bit | Name | Meaning |
| --- | --- | --- |
| 0 | `BCM2_FLAG_X86` | An x86 BCJ filter was applied to the block bytes, before the model. |
| 1 | `BCM2_FLAG_LZP` | Reserved. The LZP stage measured worse with the BWT on every sample and is not written; a decoder must refuse it rather than guess. |

The filter is applied **per block**, with its state carried across blocks so a
call whose four offset bytes straddle a boundary is still handled. The CRC and
the block lengths describe the **original** bytes, so the filter is undone
before the CRC is computed.

#### Choosing the filter

Encoding looks at the first block of input and decides:

1. A `MZ`, `ELF`, Mach-O or Java class header means machine code: filter.
2. Otherwise the filter is run on a copy of the block and the bytes it changes
   are counted. Above 1% it is engaged.

Measured on Silesia: it rewrites 9.43% of `ooffice` (a Windows DLL), 0.24% of
`mozilla` (a tar of mixed files) and 0% of the text files. The threshold sits
between those, and `-x+` / `-x-` override the decision.

### `BCM!`, what v2 still reads

The BCM 1.65 format, unchanged and still supported for reading:

```
"BCM!"            4 bytes
<the same block stream as above>
```

There is no version field and no header beyond the magic. The first block's
length sets the block size for the whole stream. `-b` is never needed when
decompressing, because the block size travels in the stream.

### The arithmetic coder and the models

The arithmetic coder is unchanged since 1.65 and is shared by all methods: a
32-bit range coder, most significant byte first, `low` flushed at the end. The
block length, the BWT index, the end marker and the CRC are coded with
p = 0.5 whatever the method.

#### Method 0: BCM's model

Unchanged since 1.65; see `src/bcm.cpp` for the constants.

- Each byte is 8 binary decisions over a tree of contexts.
- Probabilities come from an order-0 table, an order-1 table (the previous
  byte), a second order-1 table (the byte before that, mixed in at 2/16), and a
  two-state SSE stage with 17 buckets that refines the mixed probability.
- Counters are 16-bit probabilities with different adaptation rates per table.

#### Method 1: logistic mixing, fast

New in bcm-ex 2.1 (`src/cm1.h`). Each byte is coded in two steps:

1. A flag: is this byte the same as the previous one? In BWT output that is
   true for about two bytes in three, and then nothing else is coded.
2. Otherwise the byte is coded bit by bit, knowing that it differs from the
   previous one.

The contexts are order 0 (with a bit history and a slow counter beside the
fast one), order 1, sparse order 1 (the bytes 2, 3 and 4 back), order 2, a
hashed order 3, and a run model that bets on the previous byte while the bits
so far agree with it. Many are taken over the "run-collapsed" history (the
previous byte, the byte before its run, and so on), which in BWT output says
more than the raw bytes. Two mixers with 16-bit weights are averaged and then
refined by two SSE stages. The tables take about 58 MB.

#### Method 2: logistic mixing, strong

New in bcm-ex 2.1 (`src/cm2.h`). The same design with more contexts: hashed
orders 3 and 4, two sparse order-2 contexts, bit-history states for orders 1
and 2, a second run model for the byte before the run, and two match models
(the byte that last followed the same 4 run-collapsed bytes, or the same 6 raw
bytes). Four mixers instead of two. The tables take about 182 MB.

#### Determinism

Methods 1 and 2 use integer arithmetic and fixed tables only, so every build
writes the same bytes: the SSE2 path and the plain C++ path compute the same
values, and x86, x86_64 and ARM64 builds are compared in the tests. The thread
count does not enter the model either.

The decoder reads a few bytes past the end of the stream at the very end; that
is inherent to how 1.65 flushes, and a decoder must tolerate it. bcm-ex 2.1
tolerates up to 1024 bytes past the end and then stops with `Unexpected end of
file`: a damaged block length would otherwise keep the model decoding for as
many bytes as the block claims.

### Notes

- **Two different formats share the name `BCM2`.** BCM 2.03 also writes a
  `BCM2` magic, with its own variable-length header, an LZP stage and a
  different model from any of bcm-ex's. The payloads have no byte in common and neither reads the
  other. If you are writing a decoder, check the `method` byte and the header
  length, not just the magic.
- **An empty input** is a header, then the end marker and the CRC.
- **Memory** when decoding is about 5 bytes per byte of block, plus the
  model: a few hundred KB for method 0, about 58 MB for method 1, about 182 MB
  for method 2. With threads and more than one block, a second block buffer is
  added. The block size in the header caps the block part.
