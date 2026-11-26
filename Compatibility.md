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

## Who can read what

| | BCM 1.65 | bcm-ex 1.x | **bcm-ex 2.0** | BCM 2.03 |
|---|:--:|:--:|:--:|:--:|
| BCM 1.65 writes | ✓ | ✓ | **✓** | ✗ |
| bcm-ex 1.x writes (`BCM!`) | ✓ | ✓ | **✓** | ✗ |
| **bcm-ex 2.0 writes (`BCM2`)** | ✗ | ✗ | **✓** | ✗ |
| BCM 2.03 writes (`BCM2`, theirs) | ✗ | ✗ | ✗ | ✓ |

The two `BCM2` formats are **not** the same format. bcm-ex 2.0 and BCM 2.03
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
