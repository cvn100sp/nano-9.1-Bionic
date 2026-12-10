# GNU Nano 9.1 for Android (Bionic libc)

This repository contains the source code and build configuration for cross-compiling GNU Nano 9.1 for Android using the Android NDK.

The build is performed on a Linux host. The resulting executable is intended for Android devices and command-line environments based on Bionic libc.

## Requirements

- Linux x86_64
- GNU Make
- GCC
- Android NDK with LLVM Toolchain
- GNU Nano 9.1 source code
- ncurses 6.6 compiled for Android (Bionic libc)

Related dependency:

[**ncurses-6.6-for-Bionic-libc**](https://github.com/cvn100sp/ncurses-6.6-for-Bionic-libc)

## 1. Configure the Android NDK

```bash
export NDK="$HOME/Android/Sdk/ndk/29.0.14206865"
export TOOLCHAIN="$NDK/toolchains/llvm/prebuilt/linux-x86_64"

export CC="$TOOLCHAIN/bin/armv7a-linux-androideabi29-clang"
export STRIP="$TOOLCHAIN/bin/llvm-strip"
```

## 2. Configure ncurses

GNU Nano uses ncurses for terminal input and output.

This build requires the wide-character version of ncurses (`ncursesw`), compiled for the same Android target architecture.

Set the path to the ncurses installation directory:

```bash
export NCURSES_PREFIX="$HOME/Android/ncurses-6.6"
```

The directory should contain the following structure:

```text
ncurses-6.6/
├── include/
│   ├── ncurses.h
│   └── ...
└── lib/
    ├── libncursesw.so
    └── ...
```

Set the include and library search paths:

```bash
export CPPFLAGS="-I$NCURSES_PREFIX/include"
export LDFLAGS="-L$NCURSES_PREFIX/lib"
```

The paths can be verified using:

```bash
find "$NCURSES_PREFIX" -name 'ncurses.h'
find "$NCURSES_PREFIX" -name 'libncursesw.so*' -o -name 'libncursesw.a'
```

Make sure that the ncurses headers and libraries were compiled for Android using the same target architecture and a compatible API level.

Do not use ncurses libraries compiled for the Linux host.

## 3. Prepare the Nano Source Code

Navigate to the repository directory:

```bash
cd nano-9.1-Bionic
```

Clean previous configuration files if necessary:

```bash
make distclean
```

## 4. Configure Nano for Android

Run the Autoconf configuration script:

```bash
./configure \
    --host=armv7a-linux-androideabi29 \
    --disable-nls \
    --enable-utf8 \
    --disable-libmagic \
    CC="$CC" \
    CFLAGS="-Oz -flto -fno-unwind-tables -fno-asynchronous-unwind-tables -ffunction-sections -fdata-sections -fno-ident" \
    CPPFLAGS="$CPPFLAGS" \
    LDFLAGS="$LDFLAGS -Wl,-s -Wl,--gc-sections -Wl,--build-id=none -Wl,--no-eh-frame-hdr -Wl,--as-needed -flto" \
    LIBS="-lncursesw" \
    gl_cv_func_strcasecmp_works=yes
```

### Configure options

| Option | Description |
|---|---|
| `--host` | Specifies the Android target platform |
| `--disable-nls` | Disables Native Language Support |
| `--enable-utf8` | Enables UTF-8 support |
| `--disable-libmagic` | Disables libmagic integration |
| `CC` | Specifies the Android NDK compiler |
| `CFLAGS` | Sets compiler optimization flags |
| `CPPFLAGS` | Specifies the ncurses header directory |
| `LDFLAGS` | Specifies the ncurses library directory and linker options |
| `LIBS` | Links the ncurses wide-character library |
| `gl_cv_func_strcasecmp_works=yes` | Supplies a cross-compilation cache result |

### Compiler optimization

| Flag | Purpose |
|---|---|
| `-Oz` | Optimizes for minimum executable size |
| `-flto` | Enables Link-Time Optimization |
| `-ffunction-sections` | Places functions into separate sections |
| `-fdata-sections` | Places data into separate sections |
| `-fno-unwind-tables` | Disables unwind table generation |
| `-fno-asynchronous-unwind-tables` | Disables asynchronous unwind tables |
| `-fno-ident` | Prevents compiler identification information from being emitted |

### Linker options

| Flag | Purpose |
|---|---|
| `-L$NCURSES_PREFIX/lib` | Adds the ncurses library directory |
| `-lncursesw` | Links ncurses wide-character support |
| `-Wl,-s` | Strips symbol information |
| `-Wl,--gc-sections` | Removes unused sections |
| `-Wl,--build-id=none` | Disables build ID generation |
| `-Wl,--no-eh-frame-hdr` | Disables the EH frame header |
| `-Wl,--as-needed` | Links shared libraries only when needed |

## 5. Build Nano

```bash
make -j$(nproc)
```

The resulting executable is:

```text
src/nano
```

## 6. Verify the Executable

Check the generated file:

```bash
file src/nano
```

Inspect the ELF header:

```bash
"$TOOLCHAIN/bin/llvm-readelf" -h src/nano
```

Inspect dynamic dependencies:

```bash
"$TOOLCHAIN/bin/llvm-readelf" -d src/nano
```

Check linked libraries:

```bash
"$TOOLCHAIN/bin/llvm-readelf" -d src/nano | grep NEEDED
```

## 7. Install Nano

Install into a separate directory:

```bash
make DESTDIR="$PWD/android-install" install
```

Alternatively, copy the executable manually:

```bash
mkdir -p android-install/usr/bin
cp src/nano android-install/usr/bin/nano
```

## 8. Deploy to Android

Copy the executable to an Android device:

```bash
adb push src/nano /data/local/tmp/nano
```

Grant execution permissions:

```bash
adb shell chmod 755 /data/local/tmp/nano
```

Run Nano:

```bash
adb shell /data/local/tmp/nano
```

If ncurses is dynamically linked, make sure its shared library is available on the device.

## Notes

- The build host is Linux x86_64.
- The target platform is Android ARMv7 (32-bit).
- The target C library is Bionic.
- The Android NDK provides the Clang cross-compiler.
- ncurses must be compiled for the same target architecture.
- The wide-character ncurses library is required for UTF-8 terminal support.
- Do not reuse object files from builds targeting other platforms.
- `config.log` contains configuration diagnostics.
- `config.h` and `Makefile` are generated according to the selected configuration.

## License

GNU Nano is distributed under the GNU General Public License version 3 or (at your option) any later version, with certain exceptions documented in the source distribution.

See the `COPYING` and `COPYING.DOC` files for license information.

## Related Projects

- [GNU Nano](https://www.nano-editor.org/)
- [ncurses 6.6 for Android (Bionic libc)](https://github.com/cvn100sp/ncurses-6.6-for-Bionic-libc)
