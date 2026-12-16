# HW02: U-Boot on Raspberry Pi 4B

## Summary

- Board: Raspberry Pi 4 Model B (BCM2711), 64-bit AArch64.
- U-Boot: upstream v2026.07, commit `ece349ade2973e220f524ce59e59711cc919263f`.
- Defconfig: `rpi_4_defconfig`; out-of-tree build in `u-boot/build/`.
- Cross-toolchain: `aarch64-linux-gnu-` (GCC 15.2.0, GNU ld 2.46).
- QEMU: 10.2.1, machine `raspi4b`.
- Result: U-Boot starts in QEMU and accepts commands at its prompt. The saved serial log records `version` and `mmc info`.

## Files

| File | Description |
|---|---|
| `u-boot.bin` | Built U-Boot image loaded by QEMU |
| `bcm2711-rpi-4-b.dtb` | Pi 4B device tree built with U-Boot |
| `uboot.config` | Copy of the build configuration |
| `build-uboot.log` | Build output |
| `uboot-serial-qemu.log` | QEMU serial transcript |

The QEMU run uses the built device tree explicitly because this configuration has
`CONFIG_OF_BOARD=y`. QEMU uses the second emulated serial port for the U-Boot
console, hence `-serial null -serial stdio`.

## Build

From the course repository root, after obtaining the upstream U-Boot source:

```sh
git clone --depth=1 --branch v2026.07 \
  https://source.denx.de/u-boot/u-boot.git
cd u-boot
export CROSS_COMPILE=aarch64-linux-gnu-
make O=build rpi_4_defconfig
make O=build -j"$(nproc)" 2>&1 | tee build-uboot.log
```

The relevant outputs are:

```text
build/u-boot.bin
build/arch/arm/dts/bcm2711-rpi-4-b.dtb
build/.config
```

The saved configuration confirms `CONFIG_TARGET_RPI_4=y`, `CONFIG_ARM64=y`,
`CONFIG_DEFAULT_DEVICE_TREE="bcm2711-rpi-4-b"`, and `CONFIG_OF_BOARD=y`.

## QEMU test

The 64 MiB FAT image at `/tmp/rpi4-sd.img` was created with an MBR partition
table and a FAT32 partition starting at 1 MiB. It currently contains
`u-boot.bin`.

Run from the U-Boot source directory:

```sh
qemu-system-aarch64 \
  -M raspi4b \
  -kernel build/u-boot.bin \
  -dtb build/arch/arm/dts/bcm2711-rpi-4-b.dtb \
  -drive file=/tmp/rpi4-sd.img,if=sd,format=raw \
  -display none \
  -serial null -serial stdio
```

At the `U-Boot>` prompt, the recorded checks were:

```text
version
mmc info
```

Observed results in `uboot-serial-qemu.log`:

- U-Boot 2026.07 starts and identifies `RPI 4 Model B`.
- The `version` command reports GCC 15.2.0 and GNU ld 2.46.
- `mmc info` detects a QEMU SD card with 64 MiB capacity.
- QEMU reports that several BCM2711 devices are disabled; U-Boot still reaches
  its prompt. These warnings are expected for devices QEMU does not emulate.

The saved transcript does not include a `fatls` command, so the FAT file listing
has not been verified from the U-Boot prompt in this log. To check it during a
QEMU run, enter:

```text
fatls mmc 0:1
fdt print / model
```

No operating system is installed on the virtual card; booting an OS is not part
of this U-Boot prompt test.

QEMU loads U-Boot directly and does not execute the Raspberry Pi 4 EEPROM
bootloader or VideoCore firmware. It is useful for checking the U-Boot build,
console, device tree, and emulated SD access, but does not validate the board's
firmware boot sequence or physical hardware.

## Assignment questions

### Task 1.1 — Full clone versus shallow clone

A full clone includes the repository's commit history, which supports
operations such as `git log`, `git blame`, and `git bisect`, but takes longer
and uses more disk space. A shallow clone of a specific release is smaller and
faster when the goal is to build that release; it does not include the full
history unless the clone is later deepened.

### Task 1.2 — Architecture and defconfig

The Pi 4B's Cortex-A72 processor supports 64-bit ARMv8-A. This build uses
`rpi_4_defconfig`, the U-Boot 64-bit defconfig specifically for the Pi 4B.
`rpi_arm64_defconfig` is another 64-bit option that supports several Raspberry
Pi models and uses the device tree supplied by firmware.

### Task 1.3 — Cross-toolchain

This 64-bit build uses the AArch64 cross-compiler prefix
`aarch64-linux-gnu-`. A 32-bit ARM build would use a 32-bit ARM toolchain, such
as `arm-linux-gnueabihf-`.

### Task 1.6 — Device-tree file naming

The Pi 4B device tree is `bcm2711-rpi-4-b.dtb`. The name identifies the SoC
family (`bcm2711`) and board model (`rpi-4-b`). For comparison, the Pi 2 Model
B tree is `bcm2836-rpi-2-b.dtb`.

### Task 2.2 — Pi 4 boot files and firmware

For a physical Pi 4B, the firmware boot partition typically needs
`start4.elf`, its matching `fixup4.dat`, the Pi 4 firmware device tree
`bcm2711-rpi-4-b.dtb`, `u-boot.bin`, and a `config.txt` that selects U-Boot,
for example:

```ini
enable_uart=1
arm_64bit=1
kernel=u-boot.bin
dtoverlay=disable-bt
```

The Pi 4B does not need `bootcode.bin` on the SD card: its bootloader is stored
in onboard EEPROM. The `start4.elf`/`fixup4.dat` pair is for the Pi 4's
VideoCore VI firmware; older Pi models use differently named firmware files.
The GPU firmware loads U-Boot before the ARM cores run it.

These firmware files are for booting a physical board. They are not required
for this QEMU test, which loads `u-boot.bin` directly and passes the built DTB
with `-dtb`.
