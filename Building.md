# Building

Requirements: a C++11 compiler and a C compiler. `libsais` is vendored in
`third_party/libsais`, so there is nothing to install and no `-lsais` to find.
OpenMP, for the `-j` threads, is used when the compiler has it and is optional.

## Native build

```sh
make
```

| Variable | Default | What it does |
| --- | --- | --- |
| `CC` | `cc` | C compiler, used for `libsais` |
| `CXX` | `c++` | C++ compiler, used for `bcm.cpp` |
| `CFLAGS` | `-O2` | C flags |
| `CXXFLAGS` | `-O2` | C++ flags; `-std=c++11` and the warnings are added after |
| `LDFLAGS` | empty | link flags (for `-static`, sanitizers, `-m32`) |
| `OUT` | `bcm` | output file name |
| `BUILD` | `build` | object directory, so several targets can coexist |
| `LIBSAIS_DIR` | `third_party/libsais` | where libsais lives |
| `OPENMP` | detected | `1` insists on OpenMP, `0` builds without it |

```sh
make CC=clang CXX=clang++                        # clang
make CXXFLAGS="-O2 -march=native"                # tuned for this machine
make CXXFLAGS="-O2 -g -fsanitize=address,undefined" LDFLAGS="-fsanitize=address,undefined"
make OUT=bcm-debug BUILD=build/debug             # keep several builds side by side
```

> Passing `CFLAGS` or `CXXFLAGS` on the command line replaces the Makefile's
> default, so write `-O2` there yourself: `make CXXFLAGS="-O2 -Werror"`.

## Threads (OpenMP)

The `-j` threads come from OpenMP, in libsais (built with `-DLIBSAIS_OPENMP`)
and in `bcm.cpp`. By default the Makefile tries once to compile and link a
small OpenMP program with the current compiler and `LDFLAGS`, and uses
`-fopenmp` if that works:

```sh
make               # OpenMP if the compiler can build and link it
make OPENMP=0      # without threads
make OPENMP=1      # with threads, or fail
```

Without OpenMP the program is the same and writes the same bytes; it runs on
one thread and accepts `-j` without effect.

Because the test links with your `LDFLAGS`, a static build (`LDFLAGS=-static`)
gets OpenMP only if a static `libgomp` is installed, and otherwise is built
without it. A dynamic Linux build with OpenMP depends on `libgomp.so`; the
Linux binaries attached to the releases are static and have no such
dependency.

## Windows

```sh
make windows      # bcm.exe for Windows x64
make windows32    # bcm.exe for Windows x86
```

Both use mingw-w64 (`x86_64-w64-mingw32-g++` / `i686-w64-mingw32-g++`) and link
statically, OpenMP included, so the result is one `.exe` with no DLL to ship:
it imports only `KERNEL32` and `msvcrt`. `_WIN32_WINNT` is set to `0x0601`
(Windows 7). The 32-bit `.exe` of 2.1 imports `GetThreadId`, which exists from
Vista on, so Windows 7 SP1 is still the minimum, 32- and 64-bit. Both binaries
of 2.1 have been run on a real Windows 7 SP1 and a real Windows 10.

From Windows itself the same commands work inside MSYS2:

```sh
pacman -S make mingw-w64-x86_64-gcc
make CC=x86_64-w64-mingw32-gcc CXX=x86_64-w64-mingw32-g++ OUT=bcm.exe
```

## Linux

| Target | Command |
| --- | --- |
| x86_64 | `make` |
| i386 | `make CC="gcc -m32" CXX="g++ -m32"` |
| ARM64 | `make` on an aarch64 host, or cross-compile below |

On a 32-bit build `off_t` is 64 bits (`_FILE_OFFSET_BITS=64` is defined before
any system header, in `src/platform.h`), so files past 2 GB work; verified on a
2.2 GB file with the i386 binary.

### Cross-compiling

```sh
make CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ \
     OUT=bcm-arm64 BUILD=build/arm64 LDFLAGS="-static -s"
```

`tests/check-cross.sh` builds every target the host has a toolchain for and
verifies that all of them write the same bytes, with each of the three models,
and can read each other's streams.

## macOS

```sh
make CC=clang CXX=clang++
make CXXFLAGS="-O2 -mmacosx-version-min=11.0"    # for an older minimum
```

arm64 is what CI builds and tests. There is nothing platform-specific left in
the code: the few POSIX calls (seek, stat, utime) are in `src/platform.h`.

## What the source is

| File | What it is |
| --- | --- |
| `src/bcm.cpp` | the compressor: BCM's model (method 0), arithmetic coder, container, threads, command line |
| `src/cm1.h` | the method 1 model, logistic mixing (`-m1`, the default) |
| `src/cm2.h` | the method 2 model, logistic mixing with more contexts (`-m2`) |
| `src/cm1_tables.h` | fixed tables shared by both mixing models |
| `src/x86f.h` | the x86 BCJ filter |
| `src/lzp.h` | the LZP stage, implemented and tested but not used |
| `src/platform.h` | the only place with `#ifdef _WIN32`: 64-bit offsets, `stat`, `utime`, binary standard streams |
| `third_party/libsais/` | libsais 2.12.2, unmodified, Apache-2.0 with LLVM exceptions |

The source is deliberately C++11 and has no dependencies beyond the C library
(and OpenMP, when present), so it builds with old toolchains. The mixing
models use SSE2 intrinsics on x86 when the compiler targets SSE2, and plain
C++ elsewhere; the two compute the same values, so the output does not depend
on which one was built.

## Cleaning

```sh
make clean         # removes build/ and the binary
```
