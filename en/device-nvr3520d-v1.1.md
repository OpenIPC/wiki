# NVR3520D-V1.1 / MN801WN NVR (Hi3520D V100)
[Table of Content](../README.md)

A low-cost network video recorder sold under various names. The PCB is marked
**NVR3520D-V1.1**, and the case label reads *Net Video Recorder, Model MN801WN*.
It is built on the original Hi3520D (revision V100), for which OpenIPC ships no
image of its own. The `hi3520dv200` lite kernel and its media modules run on it,
however, and with them [vigil](https://github.com/OpenIPC/vigil) decodes
network cameras onto the HDMI output.

The stock U-Boot can boot such an image from its own kernel and rootfs slots,
so the bootloader is never replaced. This page describes that route.

## Hardware

| System   | Description                                                   |
|----------|---------------------------------------------------------------|
| SoC      | Hi3520D V100 (single Cortex-A9)                               |
| RAM      | 256 MB DDR3 (SK Hynix H5TQ2G63FFR)                            |
| Flash    | 32 MB SPI NOR (MX25L25635E)                                   |
| Video    | HDMI output                                                   |
| Storage  | two SATA ports (on-chip AHCI controller)                      |
| Network  | 10/100 Ethernet                                               |
| Other    | two USB 2.0 host ports; the stock firmware also carries drivers for NVP6124 and TW2865 analog decoders |

There is no MAC address stored where the kernel finds it: every boot of the
OpenIPC kernel picks a random one, so the board gets a new DHCP lease each time.
Write the address from the case sticker to `/etc/ethaddr` once `/etc` is
persistent (see below) to keep it.

`ipctool` reports the chip as `3520DV200`: the V200 media modules load and the
decoder, VPSS, VO and HDMI work, but the chip is a V100.

## Serial console and the stock bootloader

The console is the 4-pin header **J9**, 3.3 V, 115200 8N1. Turn off flow
control in the terminal program: with RTS/CTS enabled nothing typed reaches the
board.

The stock U-Boot is 2010.06. Its boot delay leaves no time to press a key;
holding Ctrl+C or Space while powering on reaches the `hisilicon #` prompt. Its
environment is not saved in flash (`bad CRC, using default environment` on every
boot), so it always runs with its built-in defaults:

```
bootargs=mem=175M console=ttyAMA0,115200 initrd=0x82400000,0xA00000 root=/dev/ram0 init=linuxrc mtdparts=hi_sfc:1M(boot),4M(kernel),10M(rootfs),10M(app),4M(www),1M(data),1M(config),1M(logo)
bootcmd=sf probe 0;sf read 0x82000000 0x100000 0x400000;sf read 0x82400000 0x500000 0xA00000;bootm 0x82000000
ipaddr=192.168.1.10
serverip=192.168.1.2
```

Settings made with `setenv` last until the next reset. Do not `saveenv`: the
procedure below does not need it, and it leaves the defaults untouched.

Two things about this console matter when writing to flash:

- Characters get lost while U-Boot is busy (during a `tftp` transfer, for
  example). A pasted line can arrive with its first letters missing.
- U-Boot runs the rest of a `;`-separated line after a command fails.
  If `tftp` arrives as `ftp`, the `sf erase` and `sf write` that follow still
  run and write whatever is in RAM.

So type flash commands **one per line**, check `Bytes transferred` after each
download, and only then erase.

## Backing up the stock firmware

The stock U-Boot's `tftp` can upload: with a third argument (a size) it sends
RAM to the TFTP server. A full backup of the 32 MB flash:

```
sf probe 0
mw.b 0x82000000 0xff 0x2000000
sf read 0x82000000 0x0 0x2000000
crc32 0x82000000 0x2000000
tftp 0x82000000 nvr3520d-stock.bin 0x2000000
```

See [U-Boot over TFTP](backup-stock-firmware.md#c-u-boot-over-tftp) and
[Check the dump before you trust it](backup-stock-firmware.md#check-the-dump-before-you-trust-it).
Keep copies of the `kernel`, `rootfs` and `config` partitions cut out of the
dump: they are what a return to stock needs.

| Partition | Offset    | Size | Contents                                  |
|-----------|-----------|------|-------------------------------------------|
| boot      | 0x0000000 | 1M   | U-Boot                                    |
| kernel    | 0x0100000 | 4M   | uImage, Linux 3.0.8                       |
| rootfs    | 0x0500000 | 10M  | cramfs, loaded as an initrd               |
| app       | 0x0F00000 | 10M  | cramfs, the vendor application            |
| www       | 0x1900000 | 4M   | cramfs, the web pages                     |
| data      | 0x1D00000 | 1M   | jffs2                                     |
| config    | 0x1E00000 | 1M   | jffs2, the vendor's settings              |
| logo      | 0x1F00000 | 1M   | JPEG boot logo                            |

## Running OpenIPC from the stock slots

The stock U-Boot loads 4 MB from `kernel` as a uImage and 10 MB from `rootfs`
as an initrd, and passes `root=/dev/ram0`. An OpenIPC image fits that as
follows:

- **Kernel**: the `hi3520dv200` uImage (about 1.7 MB) goes into `kernel`
  unchanged.
- **Root filesystem**: build it as a gzip-compressed cpio archive (Buildroot's
  `rootfs.cpio`, compressed with `gzip`), the form the kernel unpacks as an
  initramfs, and **pad it with zeros to exactly 0xA00000 bytes**. U-Boot always
  passes the full 10 MB to the kernel. The kernel skips zeros after the archive,
  but any other leftover bytes make it stop with "junk in compressed archive"
  and fail to mount a root.
- **Check the size before padding.** The compressed archive must be no larger
  than 0xA00000 (10,485,760) bytes: U-Boot loads only that much, and a cut-off
  archive does not boot properly. vigil has grown, and lite images built since
  late December 2026 no longer fit as they are. Leaving out `mt7601sta.ko`
  (the USB Wi-Fi driver, `/lib/modules/3.0.8/extra/`, 1.4 MB uncompressed)
  saves about 0.6 MB of the compressed archive. Since you build your own kernel
  anyway (below), `CONFIG_RD_XZ=y` and an xz-compressed cpio
  (`xz --check=crc32`) should leave more room; this has not been tried on a
  board yet.
- `root=/dev/ram0` also keeps OpenIPC's `/init` from treating the flash as its
  root: it neither looks for nor formats a `rootfs_data` partition.

The whole system then runs from RAM, which has a useful side effect: the
`kernel` and `rootfs` slots can be rewritten while it runs.

### Trying it without flashing

Load both into RAM at the addresses the stock `bootcmd` uses, and boot:

```
setenv serverip <your TFTP server>
tftp 0x82000000 uImage.hi3520dv200
tftp 0x82400000 rootfs-10M.cpio.gz
bootm 0x82000000
```

Nothing is written to flash, and a reset returns to the stock firmware. A reboot
from inside OpenIPC also returns to the stock firmware during this test,
whoever asks for it (vigil may, see below).

### Writing it to flash

One command per line; check the size `tftp` reports before each erase, and the
CRC after each write. `<size>` is the uImage's size in hex, as `tftp` printed
it (`Bytes transferred = ... (<size> hex)`):

```
sf probe 0
tftp 0x82000000 uImage.hi3520dv200
sf erase 0x100000 0x400000
sf write 0x82000000 0x100000 <size>
sf read 0x83000000 0x100000 <size>
crc32 0x83000000 <size>
```

```
tftp 0x82000000 rootfs-10M.cpio.gz
sf erase 0x500000 0xA00000
sf write 0x82000000 0x500000 0xA00000
sf read 0x83000000 0x500000 0xA00000
crc32 0x83000000 0xA00000
```

Compare each CRC with the file's (`crc32` on the PC). If one does not match, do
not reset: repeat that step. U-Boot itself is never touched, so a failed write
is always recoverable the same way. Writing the stock `kernel` and `rootfs`
copies back the same way returns to the stock firmware.

## Things to set up for an NVR

### Memory split

The stock bootargs give Linux `mem=175M`, leaving 81 MB for the media memory
zone (MMZ). That is tight for vigil with four cameras, and since the U-Boot
environment cannot be saved, `mem=` cannot be changed there. Building the
kernel with its own command line instead works: in the kernel configuration,
`CONFIG_CMDLINE` set to the stock line with `mem=144M` and `CONFIG_CMDLINE_FORCE=y`
give the MMZ 112 MB.

vigil sets the split itself when U-Boot passes `mem=${osmem}`: it writes
`osmem` with `fw_setenv` and reboots. On this board that cannot take effect.
If `fw_setenv` works (for example with a U-Boot environment kept in a file
through `/etc/fw_env.config`), keep a `bootargs` variable in that environment
with the fixed `mem=` the kernel really boots with. vigil then sees that the
split cannot be changed and does not reboot.

### Persistent settings

With the root filesystem in RAM, everything written is lost at power-off. The
stock `config` partition (1 MB, `mtd6`) can hold the settings instead:
format it once as jffs2 (`flash_eraseall -j /dev/mtd6`), mount it at boot
before the other init scripts run, and mount an overlay on `/etc` with its upper
layer there. vigil's configuration, its users and the root password then survive
a power cycle. The stock firmware's own settings on that partition are lost.

### Random numbers

The Linux 3.0.8 kernel has no `getrandom()`, and on this board its entropy pool
does not fill on its own (`/proc/sys/kernel/random/entropy_avail` stays at 0).
`seedrng` never considers its saved seed creditable for the same reason. vigil
needs initialised random numbers before it lets anyone log in, so without help
its web interface answers every login with "The recorder has just started: try
again in a few seconds" indefinitely. Keeping `seedrng`'s seed directory on the
persistent partition and crediting the saved seed at boot solves this:
`seedrng` credits a seed file named `seed.credit`.

Crediting a seed tells the kernel, and vigil, that the random numbers are good,
and vigil makes its key and login sessions from them. Since the board gathers no
entropy of its own, a seed it created itself may be predictable, so the first
seed has to come from a real random source:

- create it on a PC, for example `head -c 512 /dev/urandom > seed.credit`;
- copy it to the recorder's seed directory as `seed.credit` (readable by root
  only);
- use a different seed for each recorder;
- never put a seed inside a firmware image that is published or installed on
  more than one recorder.

`seedrng` mixes the credited seed into the pool at each start and saves a new
one from it, so this is needed once per recorder.

### HDMI picture at start

After vigil starts, the HDMI picture can come up garbled (the screen drawn as
several narrow strips). Changing the output mode in vigil's settings, even to
the mode already selected, fixes it until the next start.

### Eight cameras

Since [OpenIPC/vigil#115](https://github.com/OpenIPC/vigil/pull/115) vigil
allows eight network cameras on hi3520dv200, as the stock firmware of this NVR
does (it allowed four before). Up to four cameras are given room for their main
streams; with five to eight, vigil decodes the cameras' sub-streams in the grid,
which take about 3 MB of the MMZ each, and one main stream, so those cameras
need a sub-stream. On this board five cameras ran in a 3x3 layout (one main
stream and four sub-streams) in 48 MB of the MMZ; eight at once have not been
tried.

### Firmware upgrades from vigil

vigil's firmware page passes an uploaded archive to `sysupgrade`. OpenIPC's
`sysupgrade` writes its own flash layouts, not these stock slots, so upgrading
this way needs a `sysupgrade` that writes `kernel` and `rootfs` as above.

## SATA

Current `hi3520dv200` images bring up the on-chip controller and probe both
ports; older ones have it turned off, see the
[NBD6808T-PL page](device-xm-nbd6808t-pl.md#sata). Recording to a disk has not
been tried on this board.
