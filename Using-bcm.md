# Using bcm

```
bcm [options] infile [outfile]
```

| Option | Meaning |
| --- | --- |
| `-b#` | block size in MB, 1 to 2047 (default 16) |
| `-d` | decompress (reads `BCM2` and the `BCM!` of 1.x) |
| `-m#` | model: `-m1` mixing (default), `-m2` stronger mixing, `-m0` BCM's model |
| `-j#` | threads for the BWT and its inverse, 1 to 256, `-j0` one per processor (default 4) |
| `-t` | test: decompress, verify the CRC, write nothing |
| `-x` | x86 filter: `-x+` always, `-x-` never, `-x` decide from the data (default) |
| `-f` | overwrite the output without asking |
| `-h`, `--help` | usage, exit 0 |
| `-V`, `--version` | version, exit 0 |
| `-0` … `-9` | accepted and **ignored**, as in BCM 1.65 (the digit after `-b`, `-j` or `-m` is theirs) |

`-` as `infile` reads standard input; `-` as `outfile` writes standard output.

## Output names

With no `outfile`:

| Operation | Input | Output |
| --- | --- | --- |
| compress | `file` | `file.bcm` |
| decompress | `file.bcm` | `file` |
| decompress | `file` (no `.bcm`) | refused (exit 1): give the output name. Up to 2.1, `file.out` |

## Exit status

| Status | Meaning |
| --- | --- |
| 0 | success (for `-t`: the file is intact) |
| 1 | a file could not be processed: missing, not a BCM stream, CRC error, damaged stream, output exists, output is the input |
| 2 | usage error: unknown option, a value out of range, more than two file arguments, no output name for standard input |
| 3 | reserved for an internal error (`This is a bug in bcm-ex ...`); not used yet |
| 130, 143, 129, 141 | killed by SIGINT, SIGTERM, SIGHUP or SIGPIPE (128 + the signal, set by the system) |

Up to 2.1, usage errors also exited with 1; 2 is used since 2.1.1.

Nothing is written to standard output except a requested stream: messages and
progress go to standard error. The last line, `X -> Y in Z sec`, gives the
input and output sizes and the wall-clock time.

## The model

`-m0`, `-m1` (default) and `-m2` choose the model that codes the bytes after
the BWT; it is recorded in the stream, so decompressing never needs it. Their
sizes, speeds and memory are in [Compression levels](Compression-levels).
`-m3` and any other digit are refused:

```console
$ bcm -m3 file
Unknown method: use -m0, -m1 or -m2
```

A file written with `-m1` or `-m2` cannot be read by bcm-ex 2.0, which knows
only method 0. Use `-m0` when a 2.0 decoder has to read the output.

## Threads

`-j#` sets the number of threads for the BWT when compressing and for the
inverse BWT when decompressing. The default is 4 (or fewer, if the machine has
fewer processors), `-j0` uses one per processor, and the range is 1 to 256.

```sh
bcm -j8 file        # 8 threads
bcm -j1 file        # one thread
```

The output is **the same with any number of threads**: libsais computes the
same transform, and the model always runs on one thread over the blocks in
order. With more than one block and at least two threads, the BWT of the next
block runs while the model codes the current one (and, when decompressing, the
inverse BWT of one block while the model decodes the next), at the cost of one
more block buffer.

The models are the slow part with `-m1` and `-m2`, and they do not use the
threads, so `-j` matters most with `-m0`. A build without OpenMP accepts `-j`
and runs on one thread; see [Building](Building).

## The x86 filter

By default `bcm` looks at the input and applies the filter only when it is
worth it: it pays on machine code (−15.8% on a Windows DLL) and costs a
fraction of a percent elsewhere. Two flags override the decision when you know
better:

```sh
bcm -x+ file        # always filter, even if the data does not look like code
bcm -x- file        # never filter
```

The choice is recorded in the stream, so decompressing never needs the flag.

## Verify a file

```sh
bcm -t file.bcm          # decompress in memory, check the CRC, write nothing
```

Exit status is 0 when the file is intact and 1 when it is not, which is what you
want in a script:

```sh
bcm -t backup.bcm || echo "backup.bcm is damaged"
```

## Pipes

`-` means standard input or standard output:

```sh
tar cf - dir | bcm -b64 - dir.tar.bcm
bcm -d dir.tar.bcm - | tar xf -
```

bcm needs to know the input size to size its buffers, so when reading a pipe it
uses the configured block size instead of shrinking to the file size. Set it
with `-b`.

> On Windows, `-` works with redirection (`bcm - out.bcm < in`) and in MSYS
> shells. `cmd.exe`'s own pipes are text mode and cut the stream at the first
> `0x1A`; that is a limitation of `cmd.exe`, not of bcm.

## What 1.65 did

Everything above that is not marked as new behaves as 1.65 did, including the
exact messages:

| Invocation | BCM 1.65 | bcm-ex |
| --- | --- | --- |
| `bcm` | usage on stderr, exit 1 | same, exit 2 |
| `bcm -b0 f` | `Block size is out of range`, exit 1 | same message, plus the valid range, exit 2 |
| `bcm -b f` | `Block size is out of range`, exit 1 | same, exit 2 |
| `bcm -b4096 f` | `Block size is out of range`, exit 1 | same, exit 2 |
| `bcm -b16q f` | `Unknown option '-q'`, exit 1 | same, exit 2 |
| `bcm -9 f` | compresses, ignores the level | same |
| `bcm -t f` | `Unknown option '-t'`, exit 1 | verify and exit |
| `bcm - x` | tries to open a file named `-` | standard input |

## Notes

- **`-b` needs its number in the same argument**: `-b16`, not `-b 16`. That is
  1.65's parser and it is kept, so `-b 16` is refused (no number after `-b`).
  `-j` and `-m` work the same way: `-j8`, `-m2`. Options can be combined in one
  argument, as in `-m2b100`.
- **The block size is in the stream.** You never pass it when decompressing.
- **Timestamps.** When compressing or decompressing to a file, the input file's
  modification time is copied to the output, as 1.65 did. If that fails,
  bcm-ex reports it and continues; 1.65 exited with status 1 and left a
  correctly written file behind, which can look like a failed compression.
- **Overwriting.** Without `-f`, an existing output file prompts
  `File '...' already exists. Overwrite (y/n)?` only when standard input is a
  terminal (and not the data, `-`). Anywhere else, since 2.1.1, it is
  refused at once with exit 1: up to 2.1 the prompt waited on standard input,
  which hung scripts and, with `-` as the input, took its answer from the
  first byte of the data. In a script, pass `-f`.
- **The output is never the input.** Since 2.1.1, an output that is
  the input file itself (the same name, a hard link or a symlink to it, or
  standard input redirected from it) is refused with exit 1, also with `-f`.
  bcm-ex 2.1 and BCM 1.65 truncated the input and wrote an empty stream.

## Examples

```sh
bcm -b100 enwik8                  # enwik8 -> enwik8.bcm, 100 MB blocks
bcm -m2 -b100 enwik8              # the stronger model
bcm -m0 -j0 file                  # BCM's model, every processor
bcm -d enwik8.bcm                 # back to enwik8
bcm -t enwik8.bcm && echo intact  # verify only
bcm -f a.tar a.tar.bcm            # no prompt
cat file | bcm -b16 - -  > f.bcm  # pipe in, pipe out
```
