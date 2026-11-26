# Compatibility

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
worth flagging; see the note at the end of [Format](Format).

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
