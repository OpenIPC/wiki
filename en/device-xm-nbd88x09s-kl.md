# XiongMai NBD88X09S-KL NVR (XM8536D)
[Table of Content](../README.md)

A network video recorder from XiongMai, built on XiongMai's own XM8536D SoC.
OpenIPC runs on it from its own flash, with OpenIPC's U-Boot, and its image
includes [vigil](https://github.com/OpenIPC/vigil), the recorder application.
The image cannot show cameras on the recorder's screen yet, and it does not
have the latest USB and HDMI fixes: see [Status](#status) before you replace
the stock firmware. Installing needs an SPI programmer.

The board's test reports are in
[OpenIPC/firmware#3112](https://github.com/OpenIPC/firmware/issues/3112).

## Hardware

| System   | Description                                                      |
|----------|------------------------------------------------------------------|
| SoC      | XiongMai XM8536D, dual Cortex-A9 (SMP, ARMv7, MIDR 0x414fc091)   |
| RAM      | 256 MB DDR3L (Nanya NT5CC128M16JR-EK); Linux gets 136 MB (`mem=136M`) |
| Flash    | 8 MB SPI NOR (XTX XT25F64B-S); the stock update also accepts 16 MB chips |
| Video    | HDMI and VGA outputs; hardware H.264/H.265 decoder               |
| Audio    | line output and microphone input                                 |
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
the same media blocks, so OpenIPC uses the XM8520D's kernel configuration and
open modules, some of them built as XM8536D variants. As an NVR, its stock firmware loads no video encoder.

## Serial console and the stock bootloader

The console is on the 3-pin header J20 near the 12 V input, marked G, RX and
TX, and runs at 115200 8N1. (The 4-pin header marked `TX± RX±` on the back is
the Ethernet's, not a serial port.)

The stock U-Boot prints `Press Ctrl+C to stop autoboot` and then asks for a
password, which is different on each device. None of the published XiongMai
passwords opened it on the board tested, so OpenIPC cannot be installed from
this console. OpenIPC's U-Boot has no password.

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

Back up the whole 8 MB flash with the SPI programmer before trying anything
else. Read it twice and check that the two files are identical. XiongMai's
update package does not replace a backup: it does not contain the `mtd`
partition with your settings, or the device's own MAC address, which is in the
stock U-Boot environment.

[Backing up your stock firmware](backup-stock-firmware.md) describes the
programmer.

To check the dump, each squashfs partition should begin with the signature
`hsqs`, at 0x40000, 0x2B0000 and 0x600000 (if XiongMai's updater kept a
64-byte image header, 64 bytes later instead), and the logo with the cramfs
magic `45 3d cd 28` at 0x7A0000. A dump that is `0xFF` where one of these
should be was not read in full. See also
[Check the dump before you trust it](backup-stock-firmware.md#check-the-dump-before-you-trust-it).

## Building the image

OpenIPC's U-Boot has to include
[OpenIPC/u-boot#290](https://github.com/OpenIPC/u-boot/pull/290). Without it,
this board stops after `Starting kernel ...`.

The `u-boot-xm8536d-nor.bin` in OpenIPC's
[latest release](https://github.com/OpenIPC/firmware/releases/tag/latest) has
it since 13 December 2026 (`U-Boot 2022.10-g2e82d6d4`). The one released on 8
December (`U-Boot 2022.10-g07f846c3`) does not, so do not use an older
download. `strings u-boot-xm8536d-nor.bin | grep "U-Boot 2022"` shows the
version.

Build both on Debian or Ubuntu. U-Boot needs an ARM cross-compiler
(`gcc-arm-linux-gnueabi`):

```sh
git clone -b openipc-xm https://github.com/OpenIPC/u-boot.git
cd u-boot
./build.sh xm8536d
cd ..

git clone https://github.com/OpenIPC/firmware.git
cd firmware
make deps
make BOARD=xm8536d_lite
cd ..
```

Then put them into one 8 MB image:

| Contents                             | Offset   | Maximum size |
|--------------------------------------|----------|--------------|
| `u-boot-xm8536d-nor.bin`             | 0x000000 | 256K         |
| U-Boot environment, left erased      | 0x040000 | 64K          |
| `uImage`                             | 0x050000 | 2048K        |
| `rootfs.squashfs`                    | 0x250000 | 5120K        |
| settings (`rootfs_data`), left erased| 0x750000 | 704K         |

```sh
head -c 8388608 /dev/zero | tr '\0' '\377' > nor.bin
dd if=u-boot/output/u-boot-xm8536d-nor.bin of=nor.bin conv=notrunc
dd if=firmware/output/images/uImage of=nor.bin bs=64K seek=5 conv=notrunc
dd if=firmware/output/images/rootfs.squashfs of=nor.bin bs=64K seek=37 conv=notrunc
ls -l nor.bin u-boot/output/*.bin firmware/output/images/
```

Check in the listing that each file fits its maximum size and that `nor.bin` is
exactly 8388608 bytes.

## Installing with an SPI programmer

**Back up the stock flash first** (see above). Writing this image replaces all
of it.

With the board powered off, clip an SPI programmer (for example a CH341A) to
the NOR chip and write the image:

```sh
flashrom -p ch341a_spi -w nor.bin
```

Remove the clip and power the board on. U-Boot finds the kernel and the root
filesystem, saves its environment, and boots to the `openipc-xm8536d login:`
prompt. Settings survive a reboot. Ctrl-C during U-Boot's one-second countdown
gives its `OpenIPC #` prompt.

To go back to the stock firmware, write the backup the same way.

Notes:

- On the board tested, U-Boot used a random MAC address, so the recorder's
  DHCP address can change after a reboot. Look for it in your router.
- `open_at24c` fails to load, because no such EEPROM answers on this board.
  Nothing tested so far needs it.
- The image has no USB Wi-Fi support: it was left out to make room for vigil in
  8 MB.
- The released `openipc.xm8536d-nor-lite-split.tgz` includes vigil too, but
  packs the kernel and root filesystem differently. It has **not been tried on
  this board**.

## Formatting a disk

Until [OpenIPC/firmware#3142](https://github.com/OpenIPC/firmware/pull/3142)
is merged, **do not format a disk from vigil's Disk Manager**: the image's
`mkfs.ext4` makes a filesystem that its own 3.10 kernel cannot mount. Use this
command instead, which turns the newer features off. It **erases** the
partition, so check its name first:

```sh
mkfs.ext4 -O ^metadata_csum,^metadata_csum_seed,^orphan_file,^huge_file,^64bit /dev/sda1
```

## Status

As of 18 December 2026. "Works" is what was seen on one board, with test
builds; OpenIPC's own image with vigil has not been booted on it yet.

| What | Works? | In OpenIPC's image? |
|------|--------|---------------------|
| Booting from flash, keeping settings | yes | yes, with a U-Boot that has [u-boot#290](https://github.com/OpenIPC/u-boot/pull/290) |
| Ethernet | yes | yes |
| SATA disk | yes | yes, in images built since 13 December ([linux#426](https://github.com/OpenIPC/linux/pull/426)) |
| USB | yes, with a fix | not yet: [openxiongmai#119](https://github.com/OpenIPC/openxiongmai/pull/119) |
| HDMI and VGA output, 1080p | yes | yes |
| HDMI at 1440x900 and 1280x1024 | yes, with a fix | not yet: [openxiongmai#124](https://github.com/OpenIPC/openxiongmai/pull/124) |
| HDMI and VGA at 1024x768 and 800x600 | yes, with a fix (VGA retested with it; the monitor may need its auto adjust) | not yet: openxiongmai#124; vigil does not offer these two |
| Sound, line output | yes | yes |
| Sound, HDMI | yes, with a fix | not yet: [openxiongmai#123](https://github.com/OpenIPC/openxiongmai/pull/123) |
| Microphone input | partly: it can lock up when something is plugged in | yes |
| vigil: recording cameras, menus on the screen, mouse pointer | yes | yes, since 12 December ([firmware#3208](https://github.com/OpenIPC/firmware/pull/3208)) |
| vigil: showing cameras and recordings on the screen | partly | no: the decoder is still being written |

The three openxiongmai fixes were merged on 14 December 2026. The firmware
still builds an older openxiongmai: they arrive when
`XIONGMAI_OPENSDK_DVR_VERSION` in
[xiongmai-opensdk-dvr.mk](https://github.com/OpenIPC/firmware/blob/master/general/package/xiongmai-opensdk-dvr/xiongmai-opensdk-dvr.mk)
is no longer `628aa8b`.

Known limits:

- **Cameras on the screen:** vigil's tiles stay black without the decoder. The
  version in development shows H.265 cameras on this board, with some freezes.
- **Automatic resolution:** the EDID reads as zeros with the three screens
  tried, so vigil's "auto" falls back to 1280x720. Choose the resolution in the
  menu.
- **4K:** HDMI gives a signal at 4K30, but the video hardware fetches at most
  2047 pixels a line, so a picture has to be scaled up. vigil offers up to
  1080p60.
- **Disks:** re-plugging the SATA data cable while recording worked; pulling
  the power was not tested. One 3.0 Gbps disk (Samsung HM250HI) does not link
  reliably, with the stock kernel either.
