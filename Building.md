# Building

Requirements: a C++11 compiler and a C compiler. `libsais` is vendored in
`third_party/libsais`, so there is nothing to install and no `-lsais` to find.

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

```sh
make CC=clang CXX=clang++                        # clang
make CXXFLAGS="-O2 -march=native"                # tuned for this machine
make CXXFLAGS="-O2 -g -fsanitize=address,undefined" LDFLAGS="-fsanitize=address,undefined"
make OUT=bcm-debug BUILD=build/debug             # keep several builds side by side
```

> Passing `CFLAGS` or `CXXFLAGS` on the command line replaces the Makefile's
> default, so write `-O2` there yourself: `make CXXFLAGS="-O2 -Werror"`.

## Windows

```sh
make windows      # bcm.exe for Windows x64
make windows32    # bcm.exe for Windows x86
```

Both use mingw-w64 (`x86_64-w64-mingw32-g++` / `i686-w64-mingw32-g++`) and link
statically, so the result is one `.exe` with no DLL to ship. `_WIN32_WINNT` is
set to `0x0601` (Windows 7), and the code has no API newer than that: it runs
on Windows 7 SP1 and newer, 32- and 64-bit. It has been run on a real Windows 7
SP1 with both binaries.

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
verifies that all of them write the same bytes and can read each other's
streams.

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
| `src/bcm.cpp` | the compressor: model, arithmetic coder, container, command line |
| `src/platform.h` | the only place with `#ifdef _WIN32`: 64-bit offsets, `stat`, `utime`, binary standard streams |
| `third_party/libsais/` | libsais 2.12.2, unmodified, Apache-2.0 with LLVM exceptions |

`bcm.cpp` is deliberately C++11 and has no dependencies beyond the C library,
so it builds with old toolchains and with MSVC.

## Cleaning

```sh
make clean         # removes build/ and the binary
```
