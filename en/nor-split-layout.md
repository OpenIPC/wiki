# OpenIPC Wiki
[Table of Content](../README.md)

NOR split layout
================

This is how OpenIPC lays out a NOR flash. The kernel and the root filesystem sit
back to back in one partition, `firmware`, as one image, `firmware.bin.<soc>`.
Only their sum has to fit the chip, and your settings get whatever is left.

Every NOR board uses it, and its package is
`openipc.<soc>-nor-<variant>-split.tgz`. The one exception is the GM8126, whose
package is still `openipc.gm8126-nor-lite.tgz`. NAND cameras are laid out
differently, see [NAND flash layouts](nand-rootfs-layouts.md).

> **The old fixed slots are retired.** Until late 2026 OpenIPC kept the kernel and
> the root filesystem in slots of their own, a separate `uImage.<soc>` at `0x50000`
> and `rootfs.squashfs.<soc>` at `0x250000` or `0x350000`
> (`2048k(kernel),5120k(rootfs)` in `mtdparts=`). That layout is no longer
> supported and its packages, `openipc.<soc>-nor-<variant>.tgz`, are no longer
> published. A guide that names those files, those addresses, `run uknor` or
> `run setnor16m` is out of date. To move a camera that still runs it, see
> [Moving a camera to the split layout](#moving-a-camera-to-the-split-layout).

### Where the firmware starts

| SoC | Boot area | Firmware from |
|-----|-----------|---------------|
| Every SoC not named below | 256K boot + 64K env | `0x50000` |
| Axera AX620E | | `0x60000` |
| Hi3519DV500 | 512K boot + 256K env | `0xc0000` |
| Ambarella S3L | | `0xf0000` |

Some SoCs share one package: Hi3516CV610 and Hi3516CV608 use `hi3516cv6xx`;
GK7205V500, GK7205V510 and GK7205V530 use `gk7205v500`; XM550 uses `xm530`. The
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest) lists
what is published.

### What is on the flash

```
0x000000  u-boot    boot      U-Boot (on Hi3516CV6xx/Hi3519DV500 the signed
                              boot image, with the board's memory setup)
          env       env       U-Boot environment
firmware  firmware  rest      one image, divided by the kernel at boot:
            kernel       a uImage: the kernel, with its device tree where it
                         has one (appended on 32-bit parts; on Hi3519DV500 a
                         multi-file uImage carrying it), and a CRC32 in the
                         header
            rootfs       the squashfs, from the next 64 KiB block
            rootfs_data  your settings (the overlay), from the end of the
                         squashfs to the end of the chip
```

The image is `firmware.bin`. The layout lives in the kernel, not on the command
line: the device tree names `u-boot`, `env` and `firmware`, and the kernel's
`mtdsplit` finds where the uImage ends and the squashfs begins, then adds the
`kernel`, `rootfs` and `rootfs_data` partitions itself. A bigger or smaller
image simply moves where `rootfs_data` starts.

The 3.0 and 3.4 kernels of the Hi3516CV100 family, Hi3520DV200 and
GK7102/GK7102S have no device tree. Their flash driver reads the same two
headers, the uImage at `0x50000` and the squashfs after it, and registers the
same partitions, with the boot partition called `boot`.

Because of that, the kernel ignores whatever `mtdparts=` and `root=` the
bootloader passes when the flash holds a split image. Any U-Boot that can read
a uImage from the start of the firmware partition boots it, the factory one
included. When the flash holds the fixed slots instead, the command line is
honoured, so a camera that has not been moved yet keeps booting.

The kernel is still read by the bootloader in one go, so it has a limit of its
own: 2 MiB on most SoCs, 3 MiB or a little more on the RV1103, RV1106 and Novatek
boards, and 6 MiB on Hi3519DV500. The build refuses a kernel larger than that.

### What it needs

**A bootloader that loads a uImage from the firmware offset.** The OpenIPC
U-Boot from the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest) is
the simplest: it looks at what is at the firmware offset on every boot, boots
either layout, and checks the uImage CRC before it starts the kernel:

```
   Verifying Checksum ... OK
```

On most SoCs it is `u-boot-<soc>-nor.bin`. Hi3516CV610, Hi3516CV608
and Hi3519DV500 boot a signed image -- the first-stage loader, the DDR table and
U-Boot -- published once per board, because the DDR table is the board's:

| Board | Boot image |
|-------|------------|
| Hi3516CV610, DDR2 64 MB (QFN) | `u-boot-hi3516cv610-10b-nor.bin` |
| Hi3516CV610, DDR3 128 MB (QFN) | `u-boot-hi3516cv610-20s-nor.bin` (`-20g` alike) |
| Hi3516CV610, DDR3 512 MB (BGA) | `u-boot-hi3516cv610-00s-nor.bin` (`-00g` alike) |
| Hi3516CV608, DDR2 64 MB | `u-boot-hi3516cv608-nor.bin` |
| Hi3519DV500, DDR4 2 GB, 6-layer board | `u-boot-hi3519dv500-dmeb-nor.bin` |
| Hi3519DV500, DDR4 2 GB, 4-layer fly-by board | `u-boot-hi3519dv500-dmebpro-nor.bin` |

The wrong DDR table does not train the memory: the camera stops in the boot
ROM and has to be recovered over UART (for example with
[defib](https://github.com/OpenIPC/defib)).

On Hi3516CV6xx and Hi3519DV500 these bootloaders also work out the size of the
DRAM at boot, and the kernel measures it again and lays out the media memory
itself; nothing about memory has to be set in the environment.

**The split firmware package** for your SoC from the same release:
`openipc.<soc>-nor-<variant>-split.tgz`, holding `firmware.bin.<soc>`. One
build serves Hi3516CV610 and Hi3516CV608 (`openipc.hi3516cv6xx-nor-lite-split.tgz`,
`-ultimate-split.tgz`) and one Hi3519DV500 (`openipc.hi3519dv500-nor-ultimate-split.tgz`;
there is no Lite).

### Which layout is my camera using?

```sh
cat /proc/cmdline
cat /proc/mtd
```

On the split layout `/proc/mtd` shows `firmware` with the three partitions the
kernel added, and the kernel log says where they came from:

```
sfc: split NOR layout, device tree partitions
```

The kernels without a device tree name the offsets instead:

```
hi_sfc: split NOR layout, kernel 0x50000-0x220000, rootfs 0x220000-0x710000, rootfs_data from 0x710000
```

On a T31 the line comes from `jz_sfc`:

```
jz_sfc: split NOR layout, kernel 0x50000-0x210000, rootfs 0x210000-0x960000, rootfs_data from 0x960000
```

```
dev:    size   erasesize  name
mtd0: 00040000 00010000 "u-boot"
mtd1: 00010000 00010000 "env"
mtd2: 00fb0000 00010000 "firmware"
mtd3: 001e0000 00010000 "kernel"
mtd4: 00dd0000 00010000 "rootfs"
mtd5: 00730000 00010000 "rootfs_data"
```

On Hi3519DV500 `u-boot` is `00080000`, `env` `00040000`, and `firmware` starts
at `0xc0000`.

### Moving a camera to the split layout

1. **Optionally, install the OpenIPC U-Boot.** Run this from the U-Boot console
   with a TFTP server, using the file for your SoC (and board). It erases the
   boot partition only, and leaves the environment where it is. The boot
   partition is `0x40000` on all but Hi3519DV500, where it is `0x80000`:

   ```
   tftp ${baseaddr} u-boot-gk7205v300-nor.bin
   sf probe 0
   sf erase 0x0 0x40000
   sf write ${baseaddr} 0x0 ${filesize}
   reset
   ```

   On Hi3519DV500, with the image for your board:

   ```
   tftp ${baseaddr} u-boot-hi3519dv500-dmeb-nor.bin
   sf probe 0
   sf erase 0x0 0x80000
   sf write ${baseaddr} 0x0 ${filesize}
   reset
   ```

   The camera boots its fixed slots as before.

2. **Upgrade with `sysupgrade -k -r`**, without `-z`. `sysupgrade` first fetches its
   own newest version, which downloads the `-split` package and writes
   `firmware.bin` at the firmware offset, which it reads from the camera's
   partitions. Your settings move with it (see below). Where the bootloader's
   saved `mtdparts=` has to change, it changes that too.

   Do not cut the power during this. If the bootloader's settings are lost, the
   camera needs a serial console. On firmware too old to do this by itself, see
   [Firmware from before the split layout](sysupgrade.md#firmware-from-before-the-split-layout).

To set a camera up on the split layout from scratch, erasing its settings:

- **[openipc.org](https://openipc.org):** open your SoC's page
  (`/cameras/vendors/<vendor>/socs/<soc>`, e.g.
  [GK7205V300](https://openipc.org/cameras/vendors/goke/socs/gk7205v300)).
  Hi3516CV6xx and Hi3519DV500 have a page per board, named for its boot image:
  [Hi3516CV610 DDR3 128 MB](https://openipc.org/cameras/vendors/hisilicon/socs/hi3516cv610-ddr3-128m),
  [Hi3519DV500 dmeb](https://openipc.org/cameras/vendors/hisilicon/socs/hi3519dv500-dmeb)
  and the rest. The page installs the bootloader and writes `firmware.bin` at the
  firmware offset, with the rest of the chip erased.
- **[defib](https://github.com/OpenIPC/defib):** `defib install` with the
  `-split` package, over UART.
- **A full flash image** from the
  [image release](https://github.com/OpenIPC/firmware/releases/tag/image): the
  boot image at 0 and `firmware.bin` at the firmware offset, e.g.
  `openipc-hi3516cv610-ddr3-128m-nor-lite.bin` or
  `openipc-hi3519dv500-dmeb-nor-ultimate.bin`, for a programmer.

### Upgrades and your settings

`sysupgrade -k -r`, `--url`, `--channel` and `--archive` work as on any other
camera.

A new image that is bigger than the running one needs no repartitioning. The
image is not written into `rootfs`, whose size is that of the running image. It
is written into `firmware`, which always runs from the firmware offset to the
end of the chip. `kernel`, `rootfs` and `rootfs_data` are not a partition table
on the flash. The kernel works them out from the image on every boot, from the
uImage header and the squashfs size. On an 8 MB camera:

```
mtd2: 007b0000 "firmware"      the image is written here, 7872K
mtd3: 001e0000 "kernel"        worked out at boot from the image
mtd4: 005d0000 "rootfs"
mtd5: 000d0000 "rootfs_data"
```

An image 100K bigger than the running one moves the start of `rootfs_data` on by
two 64 KiB blocks, and the overlay is 128K smaller after the reboot. Because the
overlay starts wherever the new image ends, `sysupgrade` does more than write the
image:

1. It checks that the new image leaves room for the settings, and refuses
   before writing anything if it does not.
2. It packs the overlay into RAM.
3. It writes `firmware.bin` into `firmware`, over the old image and the old
   overlay.
4. It works out where the new `rootfs_data` will start (the uImage and the
   squashfs, each rounded up to 64 KiB), and stages the settings there:

   ```
   Writing /tmp/firmware.bin.gk7205v300 at 0x50000
   Settings staged at 0x8d0000 for the first boot
   ```

On the first boot, before the overlay is mounted, the camera restores them:

```
Restoring settings carried over by an upgrade...
Settings restored.
```

`sysupgrade -n` stages nothing to restore. The first boot then starts from
defaults:

```
Clearing settings after an upgrade...
```

From 2026-10-21 to 10-24, `sysupgrade` (1.0.76 from OpenIPC/firmware#2648
on) staged an empty settings blob on a split upgrade, and those cameras came
back on defaults (fixed in #2677). 1.0.77 and later carry the settings; the
ones lost then cannot be recovered.

The 3.x kernels (the Hi3516CV300 and Hi3519V101 families, Hi3536CV100, and the
3.0 and 3.4 kernels above) give no partition offsets in sysfs. From 1.0.78
(OpenIPC/firmware#2683) `sysupgrade` works them out from the order of the
partitions, and takes them only when `kernel` starts with a uImage and `rootfs`
with a squashfs; before that it refused the split package on these cameras.
`sysupgrade` updates itself before an upgrade, so nothing has to be done on the
camera.

`sysupgrade` reads every write back from the flash before it reboots. It refuses
the following before writing anything, and the camera keeps running:

- a `firmware.bin` for another SoC;
- an image that leaves no room for the settings;
- a separate kernel and root filesystem (`--kernel=`, `--rootfs=`, or an old plain
  package) on a camera already on the split layout.

### Recovery from U-Boot

The OpenIPC U-Boot recovers a split camera from a TFTP server or an SD card,
given a build with the split scan: any current `u-boot-<soc>-nor.bin` or boot image,
except that the Hi3516CV100 family and Hi3520DV200 need one from
OpenIPC/u-boot#77 on, and GK7102 and GK7102S one from #87 on. Earlier builds for
those boot the split image, but their `fwupd` installs only the fixed-slot pair
and they do not check the split kernel.

`run fwupd` fetches `firmware.bin.<soc>` from the TFTP server in `serverip`
(after `run srcmmc`, from an SD card) and writes it over the whole firmware
area. The file must be there under that name. Without it `fwupd` goes on to look
for `rootfs.squashfs.<soc>` and `uImage.<soc>`, the files of the retired layout: do
not leave old copies of those on the server or the card.

The settings are gone afterwards: the overlay is part of the firmware area. On a
camera that still boots, upgrade with `sysupgrade` instead, which carries them.

The bootloader also checks the split kernel's CRC on every boot. A kernel that
fails it counts as missing firmware, and the camera runs `fwupd` by itself, with
the same result:

```
Firmware is absent/corrupt (kernel at 0x50000 fails its CRC)
```

### Writing the image from U-Boot

This replaces everything after the environment and erases the settings. The
erase size is the chip size minus the firmware offset: with `0x50000`, `0x7b0000`
on 8 MB flash and `0xfb0000` on 16 MB; on Hi3519DV500 (`0xc0000`), `0xf40000` on
16 MB. Check that the download ended with `Bytes transferred` before you erase.

```
tftp ${baseaddr} firmware.bin.gk7205v300
sf probe 0
sf erase 0x50000 0xfb0000
sf write ${baseaddr} 0x50000 ${filesize}
reset
```

```
tftp ${baseaddr} firmware.bin.hi3519dv500
sf probe 0
sf erase 0xc0000 0xf40000
sf write ${baseaddr} 0xc0000 ${filesize}
reset
```

### Keeping the factory U-Boot

The factory bootloader of the GK7205V200-family cameras (XM U-Boot 2016.11) has
no FIT support and its own idea of the partitions, but it reads a uImage from
flash and boots it. Only `bootcmd` has to change, to read the first 2 MiB at
`0x50000`; the kernel finds the rest by itself:

```
setenv bootcmd 'setenv setargs setenv bootargs ${bootargs};run setargs;sf probe 0;sf read 0x42000000 0x50000 0x200000;bootm 0x42000000'
saveenv
```

Then write `firmware.bin` as in [Writing the image from U-Boot](#writing-the-image-from-u-boot).
The factory `root=/dev/mtdblock1` and `mtdparts=` stay on the command line and
are ignored:

```
VFS: root=/dev/mtdblock1 ignored, the flash names its own root
```

The factory U-Boot keeps its environment at `0x30000`, inside its own 256K,
while `fw_printenv` on the camera reads `0x40000`. Change the boot settings
from the U-Boot console, not with `fw_setenv`. `sysupgrade` works as usual.

The same goes for a vendor U-Boot on Hi3516CV6xx or Hi3519DV500, as long as it
reads the kernel from the firmware offset: 2 MiB from `0x50000`, or 6 MiB from
`0xc0000` on Hi3519DV500. Its boot image has to match the board's DDR, as above.

A Hi3516CV300 or Hi3516EV100 camera still running the older OpenIPC U-Boot
2010.06 boots the split image unchanged: its `bootcmdnor` reads 3 MiB from
`0x50000`, and the kernel ignores the `root=` and the fixed `mtdparts=` it
passes. That U-Boot is no longer published; for the scan, `fwupd` and SD/USB
recovery, install `u-boot-<soc>-nor.bin` (U-Boot 2022.10).
