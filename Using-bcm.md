# Using bcm

```
bcm [command] [options] FILE...
bcm [options] infile [outfile]          # the classic syntax, unchanged
```

Since 2.2, bcm follows the command line shared by the c-ex family; the full
reference is [doc/CLI.md](https://github.com/YadeWira/bcm-ex/blob/master/doc/CLI.md).
Everything BCM 1.65 accepted still works.

## Commands

| Command | What it does | Classic form |
| --- | --- | --- |
| `a FILE...` | compress to `FILE.bcm`; the default with no command | `bcm FILE` |
| `x FILE.bcm...` | decompress to `FILE` | `bcm -d FILE.bcm` |
| `t FILE.bcm...` | decode in memory, check the CRC-32, write nothing | `bcm -t FILE.bcm` |
| `info FILE...` | format, model, filter, block size, memory needed to decode | none |
| `bench FILE...` | compress and decompress through a temporary file, report speeds | none |
| `selftest` | built-in samples through all three models, each stream compared with the one this version must write | none |
| `-V`, `--version` | version, compiler, architecture, OpenMP, SIMD, system | |
| `-h`, `--help` | help; `bcm x --help` for one command | |

There is no `list`: a `.bcm` holds one file and does not store its name.

If the first bare argument is a command name, it is the command. A file named
`a`, `x`, `t`, `info`, `bench` or `selftest` is given as `./a` or after `--`:

```sh
bcm a -- a          # compresses the file "a"
bcm ./x             # compresses the file "x"
```

## Options

Options go anywhere on the line, before or after the files; `--` ends them.
Short options combine as in 1.65 (`-m2b100f`). BCM's own options take their
value glued (`-b16`); the new ones take it apart (`-o FILE`, `--threads 8` or
`--threads=8`). On Windows, bcm expands wildcards such as `*.bcm` itself.

| Option | Meaning |
| --- | --- |
| `-m0`, `-m1`, `-m2` | model: BCM's, mixing (default), strong mixing |
| `-b#` | block size in MB, 1 to 2047 (default 16) |
| `-x`, `-x+`, `-x-` | x86 filter: decide from the data (default), always, never |
| `-j#`, `--threads=N` | threads, 0 to 256 (default 4, `0` one per processor up to 8) |
| `-o FILE` | output name (one input) |
| `--output-dir=DIR` | outputs in DIR |
| `-c`, `--stdout` | write to standard output |
| `-f`, `--force` | replace an existing output (never the input) |
| `--multiple` | every argument is an input (for more than two) |
| `--no-verify`, `--verify` | skip, or force, the check after compressing |
| `--no-sync` | skip the fsync (faster, less safe on power loss) |
| `--max-output=SIZE`, `--max-memory=SIZE` | limits for `x` and `t` (SIZE: bytes, or with `K`, `M`, `G`) |
| `--clean-temps` | remove temporary files over an hour old left by killed runs |
| `-n`, `--dry-run` | say what would be done, write nothing |
| `-q`, `-qq` | no reports or warnings; `-qq`: no errors either |
| `--json` | `info` as one JSON object per line |
| `--color=`, `--progress=` | `auto` (default: only on a terminal), `always`, `never`; `--no-progress` |
| `-0` … `-9` | accepted and **ignored**, as in BCM 1.65 |

## Inputs and output names

| Operation | Input | Output |
| --- | --- | --- |
| compress | `file` | `file.bcm` |
| decompress | `file.bcm` | `file` |
| decompress | `file` (no `.bcm`) | refused (exit 1): give `OUT` or `-o OUT` |

- Two file arguments are `IN OUT`, as in 1.65; `OUT` may be `-`.
- More than two need `--multiple` or `--output-dir` (otherwise exit 2).
- With several files bcm goes on after one fails and exits 1 at the end.
- Standard input (`-`) needs an output name or `--stdout`.

## What a write guarantees

- **Atomic.** The output is written to `.NAME.PID.bcmtmp` beside it, fsynced,
  then renamed; the directory is fsynced too. An interrupted run (Ctrl+C,
  kill, power loss) leaves no file under the final name, and Ctrl+C or SIGTERM
  delete the temporary file. Without `-f` the rename never replaces a file.
- **Verified.** `a` decodes the new stream and compares it byte by byte with
  the input before the rename. A mismatch would be a bug in bcm-ex: nothing
  is kept and the exit status is 3. This about doubles the time (one more
  decompression; on 24.6 MB of text: `-m0` 2.9 → 5.9 s, `-m1` 7.3 → 14.3 s,
  `-m2` 13.0 → 27.2 s); `--no-verify` skips it.
- **Checked.** `x` checks the CRC-32 before the output gets its name; a
  damaged stream leaves no output.
- **Kept.** An existing output is replaced only with `-f`. On a terminal bcm
  asks; anywhere else it refuses with exit 1.
- **The input is never the output**: the same name, a hard link, a symlink,
  or standard input redirected from it are refused, also with `-f`.
- **Timestamps** of the input are copied to the output.
- **Devices and FIFOs** (`/dev/null`, a named pipe, `NUL` on Windows) are
  written in place, without a temporary file or `-f`: nothing is replaced.
- **A file that changes while it is compressed** (a growing log) fails with
  exit 1 and nothing is kept. A pipe given by name (`/dev/stdin`, `<(...)`)
  cannot be read twice, so its output is checked by its CRC-32 instead.

## Exit status

| Status | Meaning |
| --- | --- |
| 0 | success (for `t`: every file is intact) |
| 1 | a file could not be processed: missing, not a BCM stream, CRC error, damaged, output exists, output is the input, over a `--max-*` limit |
| 2 | usage error: unknown option, a value out of range, wrong number of files |
| 3 | internal error: `This is a bug in bcm-ex`; please report it with `bcm -V` (see the [FAQ](FAQ)) |
| 130, 143, 129, 141 | killed by SIGINT, SIGTERM, SIGHUP or SIGPIPE (128 + the signal) |

Up to 2.1, usage errors also exited with 1; 2 is used since 2.1.1, 3 since 2.2.

## Messages and progress

- Errors and warnings go to standard error as `bcm: FILE: message`.
- The one-line report of each file goes to standard output, or to standard
  error when the data goes to standard output. **Changed in 2.2**: up to 2.1.1
  everything went to standard error. `-q` silences it.
- A progress bar is drawn on standard error only when it is a terminal and
  neither `-q` nor `--json` is given.
- Colour only on a terminal, never with `NO_COLOR` or `TERM=dumb`; on Windows
  only where the console accepts VT sequences (Windows 10 and later).
- On Windows the arguments and file names are Unicode on any code page, and
  paths longer than 260 characters work (since 2.2.1).

## Info

```console
$ bcm info enwik8.bcm
bcm: enwik8.bcm: BCM2 stream, mixing (-m1), no filter, 100 MB blocks (104857600 bytes), decoding needs about 704.6 MB, readable by bcm-ex 2.1 or newer, 20.6 MB
$ bcm info --json enwik8.bcm
{"file":"enwik8.bcm","size":20577437,"bcm":true,"format":"BCM2","method":1,"x86_filter":false,"block_size":104857600,"decode_memory":704643072,"needs":"bcm-ex 2.1"}
```

A file that is not a bcm stream is reported as such with exit 0; exit 1 only
when a file cannot be read.

## The model

`-m0`, `-m1` (default) and `-m2` choose the model that codes the bytes after
the BWT; it is recorded in the stream, so decompressing never needs it. Their
sizes, speeds and memory are in [Compression levels](Compression-levels).
`-m3` and any other digit are refused:

```console
$ bcm -m3 file
bcm: Unknown method: use -m0, -m1 or -m2
Try 'bcm --help' for more information.
```

A file written with `-m1` or `-m2` cannot be read by bcm-ex 2.0, which knows
only method 0. Use `-m0` when a 2.0 decoder has to read the output.

## Threads

`-j#` sets the number of threads for the BWT when compressing and for the
inverse BWT when decompressing (`--threads=N` is the same). The default is 4
(or fewer, if the machine has fewer processors), `-j0` uses one per processor
but at most 8 (since 2.2.1: past 8 the BWT gets no faster and the extra threads
only spin), and the range is 0 to 256.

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
bcm t file.bcm           # decode in memory, check the CRC, write nothing
bcm t *.bcm              # all of them; exit 1 if any is damaged
bcm t backup.bcm || echo "backup.bcm is damaged"
```

## Pipes

`-` means standard input or standard output, and `-c`/`--stdout` sends the
output there:

```sh
tar cf - dir | bcm a -b64 - -o dir.tar.bcm
bcm x --stdout dir.tar.bcm | tar xf -
```

bcm needs to know the input size to size its buffers, so when reading a pipe it
uses the configured block size instead of shrinking to the file size. Set it
with `-b`.

> On Windows, `-` works with redirection (`bcm - out.bcm < in`) and in MSYS
> shells. `cmd.exe`'s own pipes are text mode and cut the stream at the first
> `0x1A`; that is a limitation of `cmd.exe`, not of bcm.

`a --stdout` does not verify by default, because the stream is already gone
when the check would end; it says so on standard error. `a --stdout --verify`
writes the stream to a temporary file first, verifies it, and then copies it
out. `x --stdout` writes while it decodes: a CRC error at the end gives exit 1
and a warning that part of the output was already written.

## What 1.65 did

| Invocation | BCM 1.65 | bcm-ex 2.2 |
| --- | --- | --- |
| `bcm` | usage on stderr, exit 1 | same, exit 2 |
| `bcm -b0 f` | `Block size is out of range`, exit 1 | same message, plus the valid range, exit 2 |
| `bcm -9 f` | compresses, ignores the level | same |
| `bcm f` | compresses `f` | same, and verifies the output |
| `bcm -d f.bcm` | decompresses | same |
| `bcm -t f` | `Unknown option '-t'`, exit 1 | test |
| `bcm - out` | tries to open a file named `-` | standard input |
| `bcm a`, `bcm x` | compresses the file `a` or `x` | the command; use `./a` |
| `bcm -b16q f` | `Unknown option '-q'`, exit 1 | quiet |
| `bcm f f` | truncates `f` | refused, exit 1 |

## Notes

- **`-b` needs its number in the same argument**: `-b16`, not `-b 16`, as in
  1.65. `-j` and `-m` work the same way (`--threads=8` takes a separate value).
- **The block size is in the stream.** You never pass it when decompressing.
- **`--max-memory`** is checked against the header before anything is
  allocated: about 5 bytes per block byte, one more block buffer with two or
  more threads, plus the model (about 1 MB for `-m0`, 75 MB for `-m1`, 200 MB
  for `-m2`).

## Examples

```sh
bcm a -b100 enwik8                  # enwik8 -> enwik8.bcm, 100 MB blocks, verified
bcm a -m2 -b100 enwik8              # the stronger model
bcm a -m0 -j0 file                  # BCM's model, every processor
bcm x enwik8.bcm                    # back to enwik8
bcm t enwik8.bcm && echo intact     # verify only
bcm a --multiple -q *.log           # one .bcm per log
bcm a --output-dir=/backup *.db     # outputs in /backup
bcm x --max-memory=512M --max-output=10G untrusted.bcm
bcm -f a.tar a.tar.bcm              # the classic syntax
```
