# Command line

```
bcm [options] infile [outfile]
```

| Option | Meaning |
| --- | --- |
| `-b#` | block size in MB, 1 to 2047 (default 16) |
| `-d` | decompress |
| `-t` | test: decompress, verify the CRC, write nothing |
| `-f` | overwrite the output without asking |
| `-h`, `--help` | usage, exit 0 |
| `-V`, `--version` | version, exit 0 |
| `-0` … `-9` | accepted and **ignored**, as in BCM 1.65 |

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
progress go to standard error.

## What 1.65 did

Everything above that is not marked as new behaves as 1.65 did, including the
exact messages:

| Invocation | BCM 1.65 | bcm-ex |
| --- | --- | --- |
| `bcm` | usage on stderr, exit 1 | same |
| `bcm -b0 f` | `Block size is out of range`, exit 1 | same message, plus the valid range |
| `bcm -b f` | `Block size is out of range`, exit 1 | same |
| `bcm -b4096 f` | `Block size is out of range`, exit 1 | same |
| `bcm -b16x f` | `Unknown option '-x'`, exit 1 | same |
| `bcm -9 f` | compresses, ignores the level | same |
| `bcm -t f` | `Unknown option '-t'`, exit 1 | verify and exit |
| `bcm - x` | tries to open a file named `-` | standard input |

## Notes

- **`-b` needs its number in the same argument**: `-b16`, not `-b 16`. That is
  1.65's parser and it is kept, so `-b 16` reads as a block size of 0 followed
  by a file named `16`.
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
bcm -d enwik8.bcm                 # back to enwik8
bcm -t enwik8.bcm && echo intact  # verify only
bcm -f a.tar a.tar.bcm            # no prompt
cat file | bcm -b16 - -  > f.bcm  # pipe in, pipe out
```
