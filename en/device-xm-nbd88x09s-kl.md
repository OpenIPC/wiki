# XiongMai NBD88X09S-KL NVR (XM8536D)
[Table of Content](../README.md)

A network video recorder from XiongMai, built on XiongMai's own XM8536D SoC.
OpenIPC support is in progress: a `xm8536d_lite` board configuration is
proposed in OpenIPC/firmware (see [Status](#status)). This page collects what
is known about the board and the steps to try OpenIPC on it.

Everything below comes from the stock firmware unless a section says
otherwise. Steps marked **not yet tried on this board** have worked on similar
boards but have not run on this one; please report what happens when you try
them.

## Hardware

| System   | Description                                                      |
|----------|------------------------------------------------------------------|
| SoC      | XiongMai XM8536D, dual Cortex-A5 (SMP)                           |
| RAM      | 256 MB DDR3L (Nanya NT5CC128M16JR-EK); Linux gets 136 MB (`mem=136M`) |
| Flash    | 8 MB SPI NOR (XTX XT25F64B-S); the stock update also accepts 16 MB chips |
| Video    | HDMI and VGA outputs; hardware H.264/H.265 decoder               |
| Storage  | one SATA port (the SoC has two AHCI controllers)                 |
| Network  | Ethernet                                                         |
| Other    | USB 2.0, IR receiver, RTC                                        |

The stock firmware identifies the board as `NBD88X09S-KL` (DevID
`C63802351000100000000000`); the circuit board is marked `NBD8016S-XC V3.02`.
It is sold as a 9-channel NVR. As an NVR it records and displays streams from
network cameras; it has no video inputs of its own. The firmware examined
here is `V4.03.R11.Nat.dss.OnvifC.20220811`, from XiongMai's download server
as package `C6380235`.

The XM8536D is close to the XM8520D DVR chip that OpenIPC already supports:
the same kernel machine (`xm580`), the same two SATA controllers, and media
drivers that take the same commands at the same hardware addresses. Its stock
firmware loads no video encoder, as an NVR only decodes.

## Serial console and the stock bootloader

The console is on the 3-pin header J20 near the 12 V input, marked G, RX and
TX, and runs at 115200 8N1. (The 4-pin header marked `TX± RX±` on the back is
the Ethernet's, not a serial port.) The stock U-Boot prints
`Press Ctrl+C to stop autoboot` with a one-second delay; hold Ctrl+C in the
terminal while the board powers on to get the `U-Boot>` prompt.

Several stock environment variables (`da`, `du`, `dr`, `dw`, `dc`, `up`, `ua`,
`dd`) download a file over TFTP and **write it to flash**. Do not `run` any of
them while exploring. `tk` only downloads `uImage` and boots it from RAM.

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

## Trying OpenIPC without flashing

**Not yet tried on this board.** This is the method that works on the
[NBD6808T-PL](device-xm-nbd6808t-pl.md#trying-openipc-without-flashing), with
this board's values. The stock U-Boot boots the OpenIPC kernel and root
filesystem from RAM and the flash is not touched; a power cycle returns to the
stock firmware.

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

| What                                  | State                            |
|---------------------------------------|----------------------------------|
| Board configuration (`xm8536d_lite`)  | proposed, OpenIPC/firmware#3113 |
| Image builds                          | not yet reported                 |
| Boots from RAM under the stock U-Boot | not yet tried                    |
| Ethernet, USB                         | not yet tried                    |
| SATA disk                             | not yet tried                    |
| Media drivers (open modules) load     | not yet tried                    |
| HDMI output                           | not yet tried                    |
| Decoding cameras' streams             | no open decoder software yet     |

The hardware decoder is a VeriSilicon VC8000D. Its open kernel driver exists,
but the software that drives it from user space is part of the stock
application and has no open counterpart, so decoding cameras for display is
not available yet. Recording cameras' streams does not need the decoder.
