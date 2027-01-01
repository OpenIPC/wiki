# XiongMai NBD88X09S-KL NVR (XM8536D)
[Table of Content](../README.md)

A network video recorder from XiongMai, built on XiongMai's own XM8536D SoC.
OpenIPC runs on it from its own flash, with OpenIPC's U-Boot, and its image
includes [vigil](https://github.com/OpenIPC/vigil), the recorder application.
With an image of 27 December 2026 or newer it records network cameras, shows
them on the recorder's screen, plays recordings back and formats its own disk.
See [Status](#status) for what does not work yet before you replace the stock
firmware. Installing needs an SPI programmer.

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
[latest release](https://github.com/OpenIPC/firmware/releases/tag/latest) (the
same file is in OpenIPC/u-boot's
[xiongmai release](https://github.com/OpenIPC/u-boot/releases/tag/xiongmai))
has it since 13 December 2026. The one released on 8 December
(`U-Boot 2022.10-g07f846c3`) does not, so do not use an older download. The
build of 22 December (`U-Boot 2022.10-g8f27f49b`) runs on the board tested.
`strings u-boot-xm8536d-nor.bin | grep "2022.10"` shows the version.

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

The firmware build makes `firmware.bin`: the kernel, then the root filesystem
at the next 64 KiB boundary. This is OpenIPC's split NOR layout. The kernel
finds its root filesystem inside `firmware.bin` by itself, and keeps the
settings (`rootfs_data`) in the rest of the chip. The image in the latest
release, `openipc.xm8536d-nor-lite-split.tgz`, holds the same file as
`firmware.bin.xm8536d`. Put U-Boot and `firmware.bin` into one 8 MB image:

| Contents                             | Offset   | Maximum size |
|--------------------------------------|----------|--------------|
| `u-boot-xm8536d-nor.bin`             | 0x000000 | 256K         |
| U-Boot environment, left erased      | 0x040000 | 64K          |
| `firmware.bin`                       | 0x050000 | 7872K        |
| settings (`rootfs_data`), left erased| after `firmware.bin` | the rest |

```sh
head -c 8388608 /dev/zero | tr '\0' '\377' > nor.bin
dd if=u-boot/output/u-boot-xm8536d-nor.bin of=nor.bin conv=notrunc
dd if=firmware/output/images/firmware.bin of=nor.bin bs=64K seek=5 conv=notrunc
ls -l nor.bin u-boot/output/*.bin firmware/output/images/firmware.bin
```

Check in the listing that each file fits its maximum size and that `nor.bin` is
exactly 8388608 bytes. The image grows as vigil does: on 22 December 2026 it
left 1280K for settings, on 27 December 384K and on 31 December 320K.

Earlier versions of this page put the kernel and the root filesystem into
fixed slots of 2048K and 5120K. Current root filesystems no longer fit 5120K
(5181K on 22 December), so use `firmware.bin`.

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
- An installed board can be updated from vigil's web page. Done on the board
  tested with the image of 27 December: the settings were kept, although their
  partition became smaller. Do not leave backup files in `/etc`: they use up
  the little space there is for settings.
- The image has no USB Wi-Fi support: it was left out to make room for vigil in
  8 MB.
- On the board tested, the image of 22 December was installed with
  `sysupgrade` over an earlier OpenIPC install that used the old fixed slots,
  not with a programmer. A current `sysupgrade` moved it to the split layout
  and changed U-Boot's `mtdparts` to match. The board's own `sysupgrade` was
  older, so a copy of master's was run, with `-z` and with `--archive=`
  pointing at the release's `.tgz`. Its `-n` option also wipes the settings,
  as was done here. Writing the image above with a programmer has not been
  tried yet.

## Updating U-Boot on an installed board

`sysupgrade` writes only the kernel and the root filesystem, never U-Boot. A
newer U-Boot can be written from the running system. Back up the boot and
environment partitions to a PC first. If the write fails, the board needs the
SPI programmer and that backup to boot again.

```sh
# on the PC
ssh root@<recorder> 'cat /dev/mtd0' > mtd0-boot.bin
ssh root@<recorder> 'cat /dev/mtd1' > mtd1-env.bin
ssh root@<recorder> 'cat > /tmp/u-boot-xm8536d-nor.bin' < u-boot-xm8536d-nor.bin
# on the recorder
flashcp -v /tmp/u-boot-xm8536d-nor.bin /dev/mtd0
reboot
```

`flashcp` erases, writes and reads the partition back. The environment
partition is not touched, so the settings stay.

U-Boot builds since 13 December keep a boot counter at the end of the RAM. If
the system fails to come up twice in a row (`bootlimit=2`), U-Boot looks for
a recovery script on the network and then starts a failsafe system with only
the network and SSH. The image's `S99bootok` clears the counter once the
system has run for about 16 seconds. After the update, `cat /proc/cmdline`
shows `bootcount=` and `ramoops.` entries.

U-Boot finds the kernel and the root filesystem on the flash at every boot
and sets `mtdparts` from them, so resetting its environment to the defaults
does not stop the board from booting. A reset does lose the board's own
values, such as `ethaddr` (the MAC address) and `extras`. Write them down
first (`fw_printenv`) and set them again with `fw_setenv`.

The update itself was done on the board tested (22 December build, counter
cleared after boot). The failsafe path and an environment reset were not
tried there: the two paragraphs above come from U-Boot's source
(`shared/common/openipc.c` on OpenIPC/u-boot's `openipc` branch) and the
image's scripts.

## Formatting a disk

With an image of 27 December 2026 or newer, a disk can be formatted from
vigil's Disk Manager, on the screen or on the web page. An 80 GB disk
formatted from the web page mounted, also after a reboot, and records.
Formatting **erases** the disk.

**Older images** make a filesystem that their own 3.10 kernel cannot mount
([OpenIPC/firmware#3142](https://github.com/OpenIPC/firmware/pull/3142) fixed
it). Update first, or use this command, which turns the newer features off.
It erases the partition, so check its name first:

```sh
mkfs.ext4 -O ^metadata_csum,^metadata_csum_seed,^orphan_file,^huge_file,^64bit /dev/sda1
```

The same change lets the kernel use disks over 2 TiB; that has not been tried
on this board.

## Status

As of 1 January 2027. "Works" is what was seen on one board, most of it with
OpenIPC's image of 27 December (`nightly-20261227-298c76a`). The board now runs
the image of 31 December (`nightly-20261231-5dcf254`), with three cameras online
and recording; not every row was checked again with it.
"With test builds" marks what was seen only with earlier builds of the same
fixes and not checked again with an image from OpenIPC.

| What | Works? | In OpenIPC's image? |
|------|--------|---------------------|
| Booting from flash, keeping settings | yes (with the U-Boot of 22 December) | yes, with a U-Boot that has [u-boot#290](https://github.com/OpenIPC/u-boot/pull/290) |
| Ethernet | yes | yes |
| Real-time clock | yes | yes. Images before 27 December never set the clock chip, and a wrong chip pulled the clock back every 10 minutes ([firmware#3405](https://github.com/OpenIPC/firmware/pull/3405)); `hwclock -w -u` sets it by hand |
| SATA disk | yes | yes, in images built since 13 December ([linux#426](https://github.com/OpenIPC/linux/pull/426)) |
| Formatting a disk from vigil | yes | yes, since the image of 27 December ([firmware#3142](https://github.com/OpenIPC/firmware/pull/3142)) |
| USB | yes (a USB mouse and keyboard) | yes, in images built since 21 December ([firmware#3309](https://github.com/OpenIPC/firmware/pull/3309), with [openxiongmai#119](https://github.com/OpenIPC/openxiongmai/pull/119)) |
| HDMI and VGA output, 1080p | yes (VGA with test builds) | yes |
| HDMI at 1440x900 and 1280x1024 | yes, with test builds | yes, in images built since 21 December ([openxiongmai#124](https://github.com/OpenIPC/openxiongmai/pull/124)) |
| HDMI and VGA at 1024x768 and 800x600 | yes, with test builds (VGA retested; the monitor may need its auto adjust) | the fix is, since 21 December (openxiongmai#124); vigil does not offer these two |
| Sound, line output | yes, with test builds | yes |
| Sound, HDMI | yes, with test builds | yes, in images built since 21 December ([openxiongmai#123](https://github.com/OpenIPC/openxiongmai/pull/123)) |
| Microphone input | partly, with test builds: it can lock up when something is plugged in | yes |
| vigil: recording cameras, menus on the screen, mouse pointer | yes | yes, since 12 December ([firmware#3208](https://github.com/OpenIPC/firmware/pull/3208)) |
| vigil: showing cameras live on the screen | yes: H.265 and H.264, one camera, 2x2, 1+7 and 3x3 | yes, in images built since 21 December ([vigil#119](https://github.com/OpenIPC/vigil/pull/119)) |
| vigil: playing recordings on the screen | yes: three cameras' main streams together | yes |
| vigil: cameras in the web page's Console | yes, with a test build; older images show the menus over black | yes, in images built since 29 December ([vigil#156](https://github.com/OpenIPC/vigil/pull/156)) |
| vigil: streams with B-frames, on the screen and in the web page | yes, with test builds: two 1920x1080 test streams together (see below) | yes, in images built since 30 December ([firmware#3425](https://github.com/OpenIPC/firmware/pull/3425), [vigil#164](https://github.com/OpenIPC/vigil/pull/164)) |
| vigil: cameras in the web page's live view, also after a change of layout | yes | yes, in images built since 30 December ([vigil#166](https://github.com/OpenIPC/vigil/pull/166)); in older ones cameras can turn black after the change |
| vigil: face pictures from stock XiongMai cameras | yes, with a test build: small crops, as the camera sends them | yes, in images newer than the one of 27 December ([vigil#151](https://github.com/OpenIPC/vigil/pull/151)) |

The openxiongmai fixes reached the firmware on 21 December 2026:
[firmware#3309](https://github.com/OpenIPC/firmware/pull/3309) moved
`XIONGMAI_OPENSDK_DVR_VERSION` to `a351a33b`. vigil's decoder was merged the
same day, and the firmware builds vigil's newest `main`. Since
[firmware#3327](https://github.com/OpenIPC/firmware/pull/3327) (22 December),
`xm8536d_lite` is built every night instead of only on Sundays.

Known limits:

- **Cameras on the screen:** three main streams (2560x1440, 2304x1296 and
  1920x1080) played together at 61 pictures a second in all. Several cameras
  of 4 MP or more at once were not tested. The decoder's history is in
  [OpenIPC/vigil#100](https://github.com/OpenIPC/vigil/issues/100).
  A sub-stream of 640x360 coded as 640x368, which stayed black with the image
  of 22 December, is shown since
  [vigil#130](https://github.com/OpenIPC/vigil/pull/130) (24 December).
- **Streams with B-frames:** use an image built since 30 December. Older ones
  refuse these streams on the screen, and vigil uses the camera's other stream.
  The image of 31 December loads the `open_dma` module they need by itself, but
  no such stream was played with that image yet. With the module loaded by hand
  and a build of vigil's `main`, two 1920x1080 test streams at 25 pictures a
  second played together in the right order. Of two 2560x1440 streams with
  B-frames, the second was refused for lack of memory. A real camera that sends
  B-frames was not tried.
- **Saving settings:** up to the image of 31 December, a save can fail at random
  with "No space left on device"
  ([vigil#176](https://github.com/OpenIPC/vigil/issues/176)): 5 of 15 did on the
  board tested. The old settings stay, so save again. The fix,
  [vigil#177](https://github.com/OpenIPC/vigil/pull/177), is not merged yet; with
  a build of it, 26 saves out of 26 worked.
- **Lost cameras:** in the image of 27 December, all cameras can drop for a
  few seconds when the recorder's clock is set, and an RTSP camera that answers
  `400` to an old login can stay away until vigil restarts. Both were fixed
  later that day ([vigil#148](https://github.com/OpenIPC/vigil/pull/148),
  [vigil#149](https://github.com/OpenIPC/vigil/pull/149)); a newer image has
  the fixes.
- **Automatic resolution:** the EDID reads as zeros with the three screens
  tried, so vigil's "auto" falls back to 1280x720. Choose the resolution in the
  menu.
- **4K:** HDMI gives a signal at 4K30, but the video hardware fetches at most
  2047 pixels a line, so a picture has to be scaled up. vigil offers up to
  1080p60.
- **Disks:** re-plugging the SATA data cable while recording worked; pulling
  the power was not tested. One 3.0 Gbps disk (Samsung HM250HI) does not link
  reliably, with the stock kernel either.
