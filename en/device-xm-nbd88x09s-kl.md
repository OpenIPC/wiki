# XiongMai NBD88X09S-KL NVR (XM8536D)
[Table of Content](../README.md)

A network video recorder from XiongMai, built on XiongMai's own XM8536D SoC.
OpenIPC now boots on this board (via an SPI programmer, below); the
`xm8536d_lite` board configuration is proposed in
[OpenIPC/firmware#3113](https://github.com/OpenIPC/firmware/pull/3113), and the
device notes and hardware-evidence thread are in
[OpenIPC/firmware#3112](https://github.com/OpenIPC/firmware/issues/3112) (see
also [Status](#status)). This page collects what is known about the board and
how to run OpenIPC on it.

Everything below comes from the stock firmware unless a section says
otherwise. Steps marked **not yet tried on this board** have worked on similar
boards but have not run on this one; please report what happens when you try
them.

## Hardware

| System   | Description                                                      |
|----------|------------------------------------------------------------------|
| SoC      | XiongMai XM8536D, dual Cortex-A9 (SMP, ARMv7, MIDR 0x414fc091)   |
| RAM      | 256 MB DDR3L (Nanya NT5CC128M16JR-EK); Linux gets 136 MB (`mem=136M`) |
| Flash    | 8 MB SPI NOR (XTX XT25F64B-S); the stock update also accepts 16 MB chips |
| Video    | HDMI and VGA outputs; hardware H.264/H.265 decoder               |
| Storage  | one SATA port (the SoC has two AHCI controllers)                 |
| Network  | Ethernet                                                         |
| Other    | USB 2.0, IR receiver, RTC                                        |

The stock firmware identifies the board as `NBD88X09S-KL` (DevID prefix
`C6380235`, which matches the update package; the rest is omitted as it may be
per-unit); the circuit board is marked `NBD8016S-XC V3.02`.
It is sold as a 9-channel NVR. As an NVR it records and displays streams from
network cameras; it has no video inputs of its own. The firmware examined
here is `V4.03.R11.Nat.dss.OnvifC.20220811`, from XiongMai's download server
as package `C6380235`.

The XM8536D is the NVR sibling of the XM8520D DVR chip that OpenIPC already
supports: the same kernel machine (`xm580`), the same two SATA controllers and
the same media blocks, so OpenIPC reuses the XM8520D's kernel configuration and
open modules. As an NVR, its stock firmware loads no video encoder.

## Serial console and the stock bootloader

The console is on the 3-pin header J20 near the 12 V input, marked G, RX and
TX, and runs at 115200 8N1. (The 4-pin header marked `TX± RX±` on the back is
the Ethernet's, not a serial port.) The stock U-Boot prints
`Press Ctrl+C to stop autoboot` with a one-second delay and then asks for a
**password** (`Password:`). On this board family that password is per-device:
the bootloader derives it from values stored in its own environment, so none of
the published Xiongmai U-Boot passwords open it and the interactive `U-Boot>`
console is effectively locked. This was confirmed on hardware. Because the
console is locked, the install route below uses an SPI programmer instead.

The stock TFTP-to-flash variables (`da`, `du`, `dr`, `dw`, `dc`, `up`, `ua`,
`dd`) and `tk` (download `uImage`, boot from RAM) all need that locked console,
so they are not usable here without the password.

The stock environment sets `ipaddr=192.168.1.10` and `serverip=192.168.1.107`.
A board that has been used may have saved other values: check with `printenv`.

## Stock flash layout

From the stock `bootargs`
(`mtdparts=xm_sfc:256K(boot),2496K(romfs),3392K(user),1664K(custom),64K(logo),320K(mtd)`):

| Partition | Offset   | Size  | Contents                                 |
|-----------|----------|-------|------------------------------------------|
| boot      | 0x000000 | 256K  | U-Boot                                   |
| romfs     | 0x040000 | 2496K | squashfs root, kernel at `/boot/uImage`  |
| user      | 0x2B0000 | 3392K | squashfs, vendor application and drivers |
| custom    | 0x600000 | 1664K | squashfs, product settings               |
| logo      | 0x7A0000 | 64K   | cramfs, boot logo                        |
| mtd       | 0x7B0000 | 320K  | jffs2, user settings                     |

The stock kernel command line is
`mem=136M console=ttyAMA0,115200 root=/dev/mtdblock1 rootfstype=squashfs`
plus the `mtdparts` above.

## Backing up the stock firmware

Back up the whole 8 MB flash before trying anything else. XiongMai's update
package does not replace a backup: it does not contain the `mtd` partition with
your settings, and your board may carry a different version.

[Backing up your stock firmware](backup-stock-firmware.md) lists the routes.
Because this board's U-Boot console is locked (above), the SPI-programmer route
is the practical one here, and it is also how OpenIPC is installed below.
It is not yet known whether this U-Boot's `tftp` can upload a file (`help tftp`
shows it), which would make the [U-Boot over TFTP](backup-stock-firmware.md#c-u-boot-over-tftp)
method quick. [U-Boot over the serial line](backup-stock-firmware.md#e-u-boot-over-the-serial-line)
works with any U-Boot, slowly.

To check the dump, each squashfs partition should begin with the signature
`hsqs`, at 0x40000, 0x2B0000 and 0x600000 (if XiongMai's updater kept a
64-byte image header, 64 bytes later instead), and the logo with the cramfs
magic `45 3d cd 28` at 0x7A0000. A dump that is `0xFF` where one of these
should be was not read in full. See also
[Check the dump before you trust it](backup-stock-firmware.md#check-the-dump-before-you-trust-it).

## Building the image

Until the board configuration is merged, build it from the pull request's
branch (on Debian or Ubuntu; `make deps` installs the build dependencies):

```
git clone https://github.com/OpenIPC/firmware.git
cd firmware
git fetch origin pull/3113/head:xm8536d
git checkout xm8536d
make deps
make BOARD=xm8536d_lite
```

The images are in `output/images/`: `uImage` (the kernel),
`rootfs.squashfs` (the root filesystem) and `firmware.bin` (both, in one
image for flashing).

## Installing with an SPI programmer

Because the stock U-Boot console is locked (above), OpenIPC is put on this board
with an SPI flash programmer (for example a CH341A) clipped to the NOR chip,
with the board powered off. **Back up the stock flash first** (see above); the
backup restores the board if anything goes wrong.

The stock Xiongmai U-Boot is kept. Two things are written:

1. `firmware.bin` at the firmware offset `0x40000`.
2. The U-Boot environment (a 64 KiB block at `0x30000`) is rewritten so autoboot
   boots the image directly, without entering the locked console. U-Boot's
   password only guards *interrupting* autoboot, so a `bootcmd` that boots
   straight through is never asked for it:

   ```
   bootcmd=sf probe 0; sf read 0x81000000 0x40000 0x4f0000; bootm 0x81000000
   bootargs=mem=136M console=ttyAMA0,115200 panic=20 init=/init root=/dev/mtdblock2 rootfstype=squashfs mtdparts=xm_sfc:256k(boot),1408k(kernel),-(rootfs)
   bootdelay=0
   ```

Confirmed on hardware: the board boots OpenIPC to a login prompt.

Notes:

- The explicit `256k(boot),1408k(kernel),-(rootfs)` layout is used because the
  kernel's `MTD_SPLIT_LAYOUT` did not auto-split the single `firmware` partition
  on this board. The squashfs begins at `0x1a0000` (firmware + `0x160000`), which
  is why `root=/dev/mtdblock2`.
- No `rootfs_data` partition is carved yet, so the overlay is on tmpfs and
  settings do not persist across reboots. Carving one is a follow-up.

## Trying OpenIPC without flashing

**Not available on this board as it stands.** This RAM method needs the
`U-Boot>` console, which is password-gated here (see above), so it cannot be
used unless that console is opened; it is kept for reference and in case a
console password is recovered. It is the method that works on the
[NBD6808T-PL](device-xm-nbd6808t-pl.md#trying-openipc-without-flashing): the
stock U-Boot would boot the OpenIPC kernel and root filesystem from RAM without
touching the flash, and a power cycle returns to the stock firmware.

Wrap the root filesystem as a U-Boot ramdisk image:

```
mkimage -A arm -O linux -T ramdisk -C none -d rootfs.squashfs rootfs-initrd.img
```

Put `uImage` and `rootfs-initrd.img` on a TFTP server
([installation-tftpd](installation-tftpd.md)) on the board's network, then at
the `U-Boot>` prompt, with your server's address:

```
setenv serverip 192.168.1.107
tftp 0x81000000 uImage
tftp 0x82000000 rootfs-initrd.img
setenv bootargs mem=136M console=ttyAMA0,115200 panic=20 root=/dev/ram0 rootfstype=squashfs ramdisk_size=16384 init=/init mtdparts=xm_sfc:8192k(stock)ro
bootm 0x81000000 0x82000000
```

Do not `saveenv`: the changed variables then last only until the next power
cycle. Marking the whole flash read-only in `mtdparts` keeps anything from
writing to it during the test.

As on the NBD6808T-PL, the root filesystem is read-only this way, so the
first-login password cannot be saved; that page shows how to give the test
image a RAM overlay.

## Status

| What                                   | State                                        |
|----------------------------------------|----------------------------------------------|
| Board configuration (`xm8536d_lite`)   | proposed, OpenIPC/firmware#3113               |
| Image builds                           | yes                                          |
| Boots OpenIPC (SPI programmer + env)   | yes, to a login prompt                       |
| Boots from RAM under the stock U-Boot  | not available (U-Boot console password-gated) |
| Open modules load                      | yes (mmz, vb, vo, vi, vpss, var, vdec, h265d, …) |
| Ethernet                               | `eth0` comes up; not yet traffic-tested      |
| USB                                    | host driver loads; not yet device-tested     |
| SATA disk                              | both controllers detected; no disk attached in test |
| HDMI/VGA output                        | not yet (no open display/decoder user space) |
| Decoding cameras' streams              | no open decoder software yet                 |

The hardware decoder is a VeriSilicon VC8000D. Its open kernel driver exists,
but the software that drives it from user space is part of the stock
application and has no open counterpart, so decoding cameras for display is
not available yet. Recording cameras' streams does not need the decoder.
