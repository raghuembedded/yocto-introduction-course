# Homework Notes

## Toolchain Used

Cross-compilation toolchain:

aarch64-linux-gnu-gcc

Toolchain prefix:

aarch64-linux-gnu-

Target architecture:

AArch64 (ARM64) Linux

Host architecture:

x86_64 Linux

## Build Command

The project was built using:

export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make

## Runtime Loader Choice

The executable was linked with:

-Wl,-rpath,'$ORIGIN'

This embeds a RUNPATH of:

$ORIGIN

As a result, when the executable (`hello`) and the shared library (`libmessage.so`) are copied into the same directory on an ARM64 Linux system, the runtime dynamic loader can locate the library without requiring an absolute path.

## Dynamic Linking Verification

The executable contains the following shared-library dependencies:

- libmessage.so
- libc.so.6

The symbol `print_message` is:

- Undefined in `hello`
- Defined in `libmessage.so`

This confirms that the executable uses the shared library rather than compiling the implementation directly into the executable.

## Architecture Verification

File inspection confirms:

- `hello` is an AArch64 executable.
- `libmessage.so` is an AArch64 shared object.

The project was cross-compiled for ARM64 and is not intended to run on the x86_64 build host.

## Homework Questions

### Why is -fPIC used?

The `-fPIC` option generates Position Independent Code.

Shared libraries may be loaded at different memory addresses by the dynamic linker. Position-independent code allows the library to execute correctly regardless of where it is loaded in memory.

### Why doesn't successful compilation imply the program can run on the host PC?

The program was compiled for the ARM64 (AArch64) instruction set architecture.

Although compilation was performed on an x86_64 Linux host, the resulting binaries contain ARM64 machine code and therefore require an ARM64 Linux system to execute.

## Problems Encountered

Initially the Makefile attempted to use:

aarch64-linux-gcc

because CROSS_COMPILE was set incorrectly.

After setting:

export CROSS_COMPILE=aarch64-linux-gnu-

the build completed successfully and produced both required artifacts:

- hello
- libmessage.so
