# OpenIPC Wiki
[Table of Content](../README.md)

NAND flash layouts
==================

A camera with SPI NAND flash (usually 128 MiB) cannot run OpenIPC the way a NOR
camera does. NAND has bad blocks, wears out, and flips bits that ECC has to
correct, so OpenIPC puts almost everything on NAND inside
[UBI](https://docs.kernel.org/filesystems/ubifs.html). UBI is a volume manager
that hides bad blocks, spreads wear, and moves data off a block before its bit
errors become uncorrectable.

### The layout on u-boot-xmedia SoCs

GK7205V500, GK7205V510, GK7205V530, Hi3516EV200, Hi3516EV300, Hi3518EV300 and
Hi3516DV200 all boot the bootloader built by
[u-boot-xmedia](https://github.com/OpenIPC/u-boot-xmedia). On NAND they use this
layout:

```
0x000000  boot   768K   U-Boot
0x0C0000  env    256K   U-Boot environment
0x100000  ubi    rest   one UBI device, to the end of the chip:
            rootfs       UBIFS, the root filesystem with the kernel inside it
            rootfs_data  UBIFS, your settings (the overlay)
```

The kernel isn't kept in a partition or volume of its own. It is a file in the
root filesystem, `/boot/fitImage`: the kernel and its device tree, each with a
CRC32 and a SHA-1 hash. U-Boot mounts the root filesystem, loads that file, checks
both hashes, and refuses to start a kernel the flash has corrupted. During boot
this looks like:

```
Loading file '/boot/fitImage' to addr 0x42000000...
   Verifying Hash Integrity ... crc32+ sha1+ OK
```

No flash is set aside for a kernel, so there is no kernel size to outgrow. The
`rootfs` volume is exactly as big as its image, and `rootfs_data` takes all the
rest. Both sizes change on every upgrade (see below), so a bigger kernel or root
filesystem in a later release simply takes a little more of the flash.

The root filesystem is mounted **read-only** at `/rom`. Everything you change on
the camera goes into `rootfs_data`, which is mounted on top as an overlay. A
factory reset (`firstboot`, or `sysupgrade -n`) empties `rootfs_data` and leaves
the rest alone.

The bootloaders are published per flash type in the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest):
`u-boot-<soc>-nor.bin` and `u-boot-<soc>-nand.bin`.

### Which layout is my camera using?

```sh
cat /proc/cmdline
ls /boot
```

`root=ubi0:rootfs` with `/boot/fitImage` present is the layout above. Anything
else on one of these SoCs is a retired layout (see the end of this page), and
the camera needs reinstalling before it can be upgraded.

### Upgrading with sysupgrade

`sysupgrade` recognises the layout and fetches the NAND package,
`openipc.<soc>-nand-<variant>.tgz`. It writes one image, `rootfs.ubifs`, which
carries the kernel too, so `-k` and `-r` both mean writing it. A local
`--kernel=FILE` on its own is refused: the kernel has to come inside a
`--rootfs=` image.

The root filesystem is in use for as long as the camera runs, and UBI only lets a
volume be rewritten when nothing else has it open. So the upgrade works much like
OpenWrt's. The camera stops its services, moves into a small copy of itself in
RAM and lets go of the flash. Then it:

1. copies your settings out of `rootfs_data` into RAM,
2. removes `rootfs_data`,
3. resizes `rootfs` to the new image,
4. writes the image,
5. creates `rootfs_data` again on everything that is left,
6. puts your settings back, and reboots.

Your console and SSH session end when the camera moves into RAM, and it doesn't
come back until it reboots.

If the settings can't be read or don't fit in RAM, or the new image and the
settings together don't fit the flash, the upgrade stops before anything is
written and the camera reboots as it was. Adding `-n` to the upgrade,
`sysupgrade -r -n`, writes the new image and starts it with empty settings
instead. (`-n` on its own writes no firmware; it only empties `rootfs_data`.)

A power cut while the volumes are being rebuilt costs you the settings, not the
camera: it boots with its overlay in RAM, as after a factory reset. A cut while
the root filesystem itself is being written leaves no kernel to boot, as on any
camera, and the camera has to be reinstalled from U-Boot.

### Backing up the stock firmware

Save what the camera came with before the first install. A camera's vendor
firmware is often available nowhere else, and installing OpenIPC overwrites it.
openipc.org's installation page for the SoC gives these commands with your
addresses and file names filled in, and an SD card variant for cameras without
Ethernet.

A 128 MiB NAND chip doesn't fit in the camera's RAM, so the backup reads it in 16
pieces of 8 MiB and sends each one to the TFTP server as a file of its own. From
the camera's U-Boot, whatever bootloader it has, with a TFTP server that accepts
uploads (tftpd-hpa needs `-c`), run these one line at a time:

```
setenv ipaddr 192.168.1.10; setenv serverip 192.168.1.254
nand read 0x42000000 0x0 0x800000 && tftpput 0x42000000 0x800000 backup-00.bin
nand read 0x42000000 0x800000 0x800000 && tftpput 0x42000000 0x800000 backup-01.bin
...
nand read 0x42000000 0x7000000 0x800000 && tftpput 0x42000000 0x800000 backup-14.bin
if nand read 0x42000000 0x7800000 0x800000; then tftpput 0x42000000 0x800000 backup-15.bin; elif nand read 0x42000000 0x7800000 0x7e0000; then tftpput 0x42000000 0x7e0000 backup-15.bin; elif nand read 0x42000000 0x7800000 0x7c0000; then tftpput 0x42000000 0x7c0000 backup-15.bin; elif nand read 0x42000000 0x7800000 0x7a0000; then tftpput 0x42000000 0x7a0000 backup-15.bin; elif nand read 0x42000000 0x7800000 0x780000; then tftpput 0x42000000 0x780000 backup-15.bin; fi
```

The offsets step by `0x800000`. `0x42000000` is RAM on all the SoCs above. A
U-Boot without `tftpput` uploads with `tftp 0x42000000 backup-00.bin 0x800000`;
the size as the third argument is what makes `tftp` upload.

- **Bad blocks.** `nand read` skips bad blocks. A piece with a bad block in its
  range holds 8 MiB of the good blocks from its offset, so it runs past its own
  end into the next piece's range. The pieces are therefore not one image of the
  chip. Don't join them, and don't write them with a programmer. They go back
  piece by piece onto the camera they came from, whose bad blocks are in the same
  places. Keep all 16 together.
- **The last piece** has no blocks after it to run on to. With a bad block in it,
  an 8 MiB read would pass the end of the chip, which U-Boot refuses. So its
  line tries one block (128 KiB) less at a time, for up to four bad blocks. If
  no `backup-15.bin` arrives, there are more than four. Count the ones `nand
  bad` lists from `0x7800000` on, and run the read and `tftpput` with `0x20000`
  less per bad block. Restore it with a `nand write.trimffs` of that same size.
- **The chip size.** These commands cover a 128 MiB chip, the size U-Boot prints
  as it starts (`Chipsize:128 MiB`, or `NAND: 128 MiB`). On a bigger chip they
  leave out everything past the first 128 MiB.

### Restoring the backup

The pieces go back in order, from U-Boot, with the 16 files on the TFTP server:

```
setenv ipaddr 192.168.1.10; setenv serverip 192.168.1.254
tftpboot 0x42000000 backup-00.bin && nand erase 0x0 0x1000000 && nand write 0x42000000 0x0 0x100000 && nand write.trimffs 0x42100000 0x100000 0x700000
tftpboot 0x42000000 backup-01.bin && nand erase 0x800000 0x1000000 && nand write.trimffs 0x42000000 0x800000 ${filesize}
...
tftpboot 0x42000000 backup-14.bin && nand erase 0x7000000 0x1000000 && nand write.trimffs 0x42000000 0x7000000 ${filesize}
mw.b 0x42000000 0xff 0x800000; if tftpboot 0x42000000 backup-15.bin && nand erase 0x7800000 0x800000; then if nand write.trimffs 0x42000000 0x7800000 0x800000; then echo restored; elif nand write.trimffs 0x42000000 0x7800000 0x7e0000; then echo restored; elif nand write.trimffs 0x42000000 0x7800000 0x7c0000; then echo restored; elif nand write.trimffs 0x42000000 0x7800000 0x7a0000; then echo restored; elif nand write.trimffs 0x42000000 0x7800000 0x780000; then echo restored; fi; fi
```

- **Each line erases two pieces' worth**, its own range and the next one. A
  piece that skipped bad blocks on the way out runs into the next range on the
  way back, and that range has to be erased before the write. The next line
  erases it again and writes the same data there.
- **The first 1 MiB of piece 0 goes on with a plain `nand write`**, as an
  install's bootloader step does. That MiB holds the bootloader and its
  environment. The boot ROM does not accept a bootloader with unprogrammed
  pages in it: written with `write.trimffs`, the camera never gets as far as
  U-Boot.
- **Everything after it uses `write.trimffs`**, the rest of piece 0
  (`0x42100000` is 1 MiB into the loaded file) and every later piece, because
  most of it is UBI (see [Installing](#installing)). It needs a bootloader that
  has it, and the u-boot-xmedia one does.
- **The split at 1 MiB assumes no bad block below `0x100000`.** `nand bad`
  lists them. If one is there, the plain write runs past `0x100000`, so write
  piece 0 with a plain `nand write 0x42000000 0x0 ${filesize}` instead.
- **The last line** writes the longest piece that fits before the end of the
  chip. A write that doesn't fit fails before it writes anything.

This was checked end to end on a Hi3516EV300 with a 128 MiB SPI NAND that has five
bad blocks:

1. Back up the chip.
2. Erase all of it with `nand erase.chip`.
3. Restore it.
4. Back it up again.

All 16 pieces of the second backup were identical to the first.

### Installing

From U-Boot, with a TFTP server holding the files: the bootloader first, then
`rootfs.ubifs.<board>`, unpacked from the NAND package.

```
setenv ipaddr 192.168.1.10; setenv serverip 192.168.1.254
mw.b 0x42000000 0xff 0xc0000
tftpboot 0x42000000 u-boot-<soc>-nand.bin && nand erase 0x0 0xc0000 && nand write 0x42000000 0x0 0xc0000
reset
```

Stop the new bootloader with Ctrl-C, then:

```
setenv ipaddr 192.168.1.10; setenv serverip 192.168.1.254; saveenv
nand erase.part ubi
setenv urfile rootfs.ubifs.<board>; run fwupd
reset
```

The address is written out rather than taken from `${baseaddr}`. The first step
runs on the camera's stock bootloader, which usually has no such variable.

`<board>` is the name in the package: `gk7205v500` for the whole GK7205V500
family, otherwise the SoC itself.

- **`nand erase.part ubi`** erases the UBI partition by name, so to the end of
  the chip, whatever its size. Don't skip it on a camera that had other firmware:
  UBI does not attach over the old data, and `run fwupd` stops with
  `UBI init error 22`.
- **`run fwupd`** fetches the file `urfile` names, creates the `rootfs` and
  `rootfs_data` volumes and writes the image into `rootfs`. Packages no longer
  carry `rootfs.ubi`, the whole-partition image older instructions write.
- **`nand write.trimffs`**, never a plain `nand write`, if you write a UBI image
  you made yourself. A UBI image pads each block with empty pages. A plain write
  programs those pages, ECC included, and when UBIFS later writes real data into
  one of them the page has been programmed twice and its ECC no longer matches.
  This is the failure reported in
  [#2519](https://github.com/OpenIPC/firmware/issues/2519).

These steps were checked in QEMU on the Hi3516EV300 and GK7205V510, over a chip
filled with other data, and not on a camera.

Rewriting the bootloader, and restoring piece 0 of a backup, are the steps here
that can leave the camera unable to start at all. Have a way back before you do it, such as a UART adapter and a tool
that loads U-Boot over the SoC's boot ROM, like
[defib](https://github.com/OpenIPC/defib).

### Installing on SigmaStar

SSC325DE, SSC337DE and SSC338Q use the layout at the top of this page, with the
kernel as `/boot/uImage`. Their RAM address is `0x21000000`.

> [!WARNING]
> This erases the whole chip, bootloader and settings included. If the power goes
> between the erase and the end of the write, the camera does not start, and only a
> [programmer](sigmastar-unbrick.md) brings it back. Make a full backup first.

Put two files on the TFTP server:

- `u-boot-<soc>-nand.bin` from the
  [SigmaStar U-Boot release](https://github.com/OpenIPC/u-boot/releases/tag/sigmastar).
  It has to be U-Boot 2022.10: the 2015.01 one cannot read this layout.
- `rootfs.ubifs.<soc>`, unpacked from `openipc.<soc>-nand-<variant>.tgz`.

From the camera's current U-Boot, one line at a time, on a 128 MiB chip:

```
setenv ipaddr 192.168.1.10; setenv serverip 192.168.1.254
mw.b 0x21000000 0xff 0xc0000
tftpboot 0x21000000 u-boot-<soc>-nand.bin
```

Go on only if that printed `Bytes transferred`:

```
nand erase 0 0x8000000
nand write 0x21000000 0 0xc0000
reset
```

The new U-Boot finds no firmware and fetches `rootfs.ubifs.<soc>` by itself, from
`192.168.1.107`, with the camera at `192.168.1.10`. If your server has another
address, stop it with Ctrl-C and run:

```
setenv ipaddr 192.168.1.10; setenv serverip 192.168.1.254; saveenv
run ur
reset
```

These steps were checked in QEMU on the SSC338Q, starting from OpenIPC's U-Boot
2015.01, and not yet on a camera.

### The bootloader

The u-boot-xmedia NAND build boots the layout above and nothing else. Its boot
command mounts `ubi0:rootfs` and loads `/boot/fitImage`, or `/boot/uImage` on an
image built without a FIT, and boots it with `root=ubi0:rootfs`.

The environment survives a reinstall. When the bootloader finds an environment
saved by an earlier OpenIPC bootloader and the new layout is already on the
flash, it brings that environment up to date once:

- it replaces the old stock boot command;
- in `bootargs` it replaces only the hard-coded `root=` arguments, keeping
  everything else, including the memory settings firmware writes there;
- it removes a saved `verify=n`, so the kernel is always checked.

A boot command you edited yourself is left as it is. Until the new layout is
written, a camera keeps the boot command it had, so loading this bootloader into
RAM on a camera you aren't reinstalling doesn't stop it booting what it has.

### Retired layouts

Cameras on these layouts keep booting, but `sysupgrade` refuses to upgrade them
and links to the installation page. They have to be reinstalled as above.

- **Split layout** (HiSilicon): a uImage in a raw `kernel` partition
  (`hinand:1024k(boot),1024k(env),8192k(kernel),-(ubi)`), a UBIFS root beside it.
- **Squashfs over ubiblock** on the SoCs above: a uImage in a `kernel` volume,
  the NOR package's squashfs in a `rootfs` volume (`root=/dev/ubiblock0_1`).
- **The first FIT layout** (GK7205V500 family): the FIT in a `kernel` volume of
  its own, a fixed-size UBIFS `rootfs` volume.
- **Squashfs behind gluebi** (SigmaStar): `kernel`, `rootfs` (squashfs),
  `rootfs_data` and `other` volumes, `root=/dev/mtdblock5`. `sysupgrade` stops with
  "not a split-layout firmware.bin" and writes nothing. Reinstall as in
  [Installing on SigmaStar](#installing-on-sigmastar).

All of them set flash aside for a kernel, which the current layout does not.

Hi3516AV100, Hi3516AV200, Hi3516DV100, Hi3516CV300 and Hi3518EV200 no longer
get NAND builds. None of them has a bootloader that can install or boot this
layout.

### Building a NAND package

There is no separate NAND build or script. A board whose defconfig enables UBI
produces the NAND package from the ordinary build, next to the NOR one when the
board has squashfs enabled as well. On a SigmaStar board that looks like this:

```
BR2_TARGET_ROOTFS_UBI=y
BR2_TARGET_ROOTFS_UBI_SUBSIZE=2048
BR2_TARGET_ROOTFS_UBI_USE_CUSTOM_CONFIG=y
BR2_TARGET_ROOTFS_UBI_CUSTOM_CONFIG_FILE="$(EXTERNAL_VENDOR)/board/$(OPENIPC_SOC_FAMILY)/ubinize-nand.cfg"
BR2_TARGET_ROOTFS_UBIFS_LEBSIZE=0x1f000
```

The custom config file picks the volume layout: `board/<family>/ubinize-nand.cfg`
in the vendor tree, beside a `nand-fit.its` on the families whose kernel is a FIT.

From [OpenIPC/firmware](https://github.com/OpenIPC/firmware):

```sh
make BOARD=ssc338q_ultimate
ls output/images/openipc.*-nand-*.tgz
```

From [OpenIPC/builder](https://github.com/OpenIPC/builder), for a device profile
or one of the shared `devices/common` builds such as `ssc338q_wfbng`:

```sh
./builder.sh ssc338q_wfbng
ls archive/ssc338q_wfbng/*/
```

builder runs the same firmware build, so it produces the same
`openipc.<soc>-nand-<variant>.tgz`. Its `repack.sh` is a different tool: it
writes Wi-Fi credentials into a whole-flash **NOR** image and has no NAND
counterpart.

What the package holds depends on the vendor:

| Boards | Package contents | Kernel |
|---|---|---|
| u-boot-xmedia SoCs (above), Rockchip | `rootfs.ubifs`, `fitImage` | `/boot/fitImage` inside the root filesystem |
| SigmaStar | `rootfs.ubifs`, `uImage` | `/boot/uImage` inside the root filesystem |

The kernel file beside `rootfs.ubifs` is what `sysupgrade` reads the SoC from.
Every file is named after the build, so `rootfs.ubifs.ssc338q` and so on. The build
fails if `rootfs.ubifs` is over the size a fresh install can load into RAM: 24 MiB
on SigmaStar and most others.

No build produces a raw image of the whole chip, boot loader included. The
`ssc338q-fpv.bin` that [the SSC338Q NAND guide](fpv-sigmastar.md) writes with
`nandwrite` is a one-off image from that guide's download, not the output of a
build.

### See also

- [Upgrade firmware](sysupgrade.md)
- [Factory reset and the unclaimed camera](first-boot.md)
- [#2524](https://github.com/OpenIPC/firmware/issues/2524): NAND layout follow-ups
