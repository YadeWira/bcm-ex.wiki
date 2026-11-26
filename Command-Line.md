# Command line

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
| decompress | `file` (no `.bcm`) | `file.out` |

## Exit status

| Status | Meaning |
| --- | --- |
| 0 | success (for `-t`: the file is intact) |
| 1 | error: bad option, missing file, not a BCM stream, CRC error, damaged stream |

Nothing is written to standard output except a requested stream: messages and
progress go to standard error. The last line, `X -> Y in Z sec`, gives the
input and output sizes and the wall-clock time.

## The model

`-m` chooses the model that codes the bytes after the BWT. It is recorded in
the stream (the method byte, see [Format](Format)), so decompressing never
needs it.

| Option | Model | enwik8, `-b100` | compress | decompress | memory |
| --- | --- | ---: | ---: | ---: | ---: |
| `-m0` | BCM's model, what bcm-ex 2.0 wrote | 20,789,673 | 11.4 s | 9.6 s | 493 MB |
| `-m1` | logistic mixing (default) | 20,577,437 | 29.5 s | 31.7 s | 554 MB |
| `-m2` | logistic mixing, more contexts | 20,533,317 | 53.7 s | 54.3 s | 667 MB |

Times are from one machine (Linux x86_64, 4 threads); see
[Benchmarks](Benchmarks). `-m1` takes about 60 MB more memory than `-m0` and `-m2`
about 170 MB more, at any block size. `-m3` and any other digit are refused:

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

## What 1.65 did

Everything above that is not marked as new behaves as 1.65 did, including the
exact messages:

| Invocation | BCM 1.65 | bcm-ex |
| --- | --- | --- |
| `bcm` | usage on stderr, exit 1 | same |
| `bcm -b0 f` | `Block size is out of range`, exit 1 | same message, plus the valid range |
| `bcm -b f` | `Block size is out of range`, exit 1 | same |
| `bcm -b4096 f` | `Block size is out of range`, exit 1 | same |
| `bcm -b16q f` | `Unknown option '-q'`, exit 1 | same |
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
  `File '...' already exists. Overwrite (y/n)?` and reads one character from
  standard input. In a script, pass `-f`.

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
