# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Moes WCM-P52 (Anyka AK3918AV100)
=================================================

This guide covers the **Anyka AK3918AV100** variant of the Moes WCM-P52
(Tuya 4 MP indoor pan/tilt camera). The same model name is also sold with an
Ingenic T31 — that is a different SoC and a different OpenIPC port; check
`/proc/cpuinfo` or the stock firmware before flashing.

> [!WARNING]
> This installation method is experimental and has **not** been verified on a
> real WCM-P52 yet. The script itself has been checked offline only: the
> environment generation and the flash write plan were tested against the
> stock busybox (QEMU cannot model the stock firmware reading an SD card from
> Linux). Do not flash the camera without a way to recover it — a UART console
> (115200 8N1) or an external SPI programmer — and keep the backup: the script
> makes a full flash backup itself, into `p52-backup/` on the card, before the
> first write; copy that directory off the card.

## Hardware

| | |
|---|---|
| Model | Moes WCM-P52 (Tuya) — Anyka variant |
| SoC | Anyka AK3918AV100N, ARM926EJ-S, Linux 4.4.282 |
| RAM / flash | 64 MB / 8 MB SPI NOR |
| Sensor | SmartSens SC3336, 2-lane MIPI, I2C 0x30, reset GPIO 19, power-down GPIO 18 |
| Wi-Fi | AltoBeam ATBM6012B on USB (`007a:888b`), no separate power GPIO |
| microSD | MMC1, card detect GPIO 49, slot power GPIO 50 |
| IR-cut / light | IR-cut GPIO 65/66 (day: 66 high, 65 low); IR LED GPIO 2, white LED GPIO 55 |
| Status LEDs | green GPIO 26, red GPIO 58 (both active low) |
| Pan/tilt | two HZF-24BYJ48 steppers, GPIO 7/6/4/8 and 10/9/5/11, no limit switches |
| Audio | AK3918 codec (`ak_pcm`), speaker amplifier GPIO 69 active high |
| Button | GPIO 56 is a door-bell button in the stock application; the stock firmware has no factory-reset button |
| Ethernet | none |

## What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a stable power source — do not interrupt power while the camera writes the
  firmware (a power bank is a good idea);
- a recovery path in case something goes wrong: a UART console or an external
  SPI programmer — see [SPI flash chip interfacing](flash-chip-interfacing.md)
  and [Equipment for flashing](equipment-flashing.md).

The installation itself needs no disassembly, no TFTP and no UART: everything
is on the card, and the stock firmware starts the installation by itself.

## 1. Prepare the card

Format the card as FAT32 with an **MBR partition table and a single primary
partition** — a superfloppy (a card without a partition table) is better not
used: the stock system mounts the first partition at `/tmp/sdcard`. Do not
write anything to the device with `dd`: the card stays a plain FAT32 drive,
and it holds exactly four entries:

| Entry | What it is |
|---|---|
| `firmware.bin.ak3918av100` | the OpenIPC firmware — kernel and root filesystem in one image |
| `firmware.bin.ak3918av100.md5sum` | its md5 sidecar, next to the image |
| `u-boot-ak3918av100-nor.bin` | the OpenIPC U-Boot for NOR flash |
| `test_shell/install.sh` | the installation script — a plain text file you download |

Both firmware files come from the WCM-P52 profile image in the `latest`
release of [OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest):
download
[ak3918av100_lite_moes-p52-nor-split.tgz](https://github.com/OpenIPC/builder/releases/download/latest/ak3918av100_lite_moes-p52-nor-split.tgz),
unpack it and copy `firmware.bin.ak3918av100` and
`firmware.bin.ak3918av100.md5sum` to the root of the card.

`u-boot-ak3918av100-nor.bin` comes from the `latest` release of
[OpenIPC/firmware](https://github.com/OpenIPC/firmware/releases/tag/latest):
[u-boot-ak3918av100-nor.bin](https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ak3918av100-nor.bin).
Copy it to the card root as well. The script checks it before any write: the
image must fit the 0x40000 boot area and carry the load address the AV100
boot ROM starts from (`0x80DFFC00` at file offset `0x20`) — a wrong binary is
refused, not flashed.

The installation script is plain text. Create a directory named `test_shell`
in the card root and download into it
[install.sh](https://raw.githubusercontent.com/OpenIPC/builder/master/devices/ak3918av100_lite_moes-p52/installer/test_shell/install.sh) —
the installation script of the WCM-P52 profile in OpenIPC/builder — saving
it as `test_shell/install.sh`:

- the file name is exactly `install.sh` — no `.txt` appended (Windows hides
  extensions; check in the file manager's address bar; a browser may offer a
  different name — rename it);
- save it with LF line endings (Unix), not CRLF;
- location: `test_shell/install.sh`, directly under the card root, not in a
  subfolder of `test_shell`.

Leave at least 20 MiB free on the card: before the first write the script
saves a complete flash backup into `p52-backup/` next to its log — the nine
partition images (8 MiB) plus the whole chip as one `stock-8M.bin` image
(8 MiB more).

**Add nothing else to the card.** The stock U-Boot worker of the P52 looks
only for its fixed update-file names (`uImage`, `root.sqsh4`, `usr.sqsh4` and
a DTB) and flashes whatever it finds into its fixed slots.
With none of them on the card it replaces nothing and the stock firmware
boots as usual — about five seconds after start the stock `check_test_shell`
service runs every file from `test_shell/` as root, and that is what starts
the installation. This is also why the backup it makes is complete: when the
script reads the flash, nothing on it has been replaced yet. A missing,
misnamed or wrong-sized file does not break anything either: the script
checks everything before the first write and refuses to run, leaving the
stock system intact.

<details>
<summary>What the script does and why this way</summary>

**Why `test_shell` and not an installer image.** The stock U-Boot worker of
the P52 updates the camera blindly: on every boot it looks for its fixed
update-file names (`uImage`, `root.sqsh4`, `usr.sqsh4`, a DTB) and writes
each one it finds into its fixed flash slot — four slots in total. An
installer kernel and rootfs on the card would therefore replace the stock
DTB/KERNEL/ROOTFS slots before the installer could even run. Unlike the oQo
ICF001, whose vendor U-Boot runs a card script through `ppsMmcTool.txt` and a
held reset button, the P52 worker has no such hook — but the stock Linux
runs every file from `test_shell/` on the card as root about five seconds
after boot (the vendor's own `check_test_shell.sh` service). So the card
carries only the release files and one text script, which the stock system
starts itself, with full rights.

**Why there is no environment file on the card.** The 64 KiB OpenIPC
environment is generated on the camera: the script extracts the default
environment strings built into `u-boot-ak3918av100-nor.bin` (`strings`),
checks the mandatory keys (`bootcmd`, `mtdparts`, addresses, sizes) and
computes the CRC32 with the stock `awk`. A binary env file on the card could
go stale and mismatch the U-Boot build; an environment generated on the spot
always matches it.

**Why the backup is complete.** Because the stock worker finds nothing to
flash, the stock system boots unchanged, and the script reads all nine
partitions — `mtd0`–`mtd8`, the whole 8 MiB chip — into `p52-backup/` before
the first erase, recording the md5 of each one in `MANIFEST.txt`.

**What is written where** (the 8 MiB NOR):

- the OpenIPC U-Boot, from `0x0` to the end of the file, over the stock
  UBOOT/ENV/ENVBK partitions and the head of DTB (mtd3); whatever the file
  does not cover, including the gap before the environment, stays erased
  0xFF. The stock partition table is not changed and no second reboot is
  needed;
- the OpenIPC environment, 64 KiB at `0x40000`–`0x50000` (the tail of mtd3
  and the head of mtd4); the full 64 KiB is written, because the OpenIPC
  U-Boot replaces its whole built-in default environment with what it reads
  from flash;
- `firmware.bin.ak3918av100` at `0x50000`: before any write the script checks
  the actual size of the file — the image must fit the firmware area of the
  OpenIPC layout, 7168 KiB at `0x50000` (`0x50000`–`0x750000`, the
  `7168k@0x50000(firmware),-(rootfs_data)` part of the U-Boot `mtdparts`) —
  and spreads it over the stock partitions covering that address range, so
  the flash reads back as one contiguous image. The running root filesystem
  (mtd5) is erased and written last — past that erase only `/tmp` and the
  card exist. Everything above the end of the image stays erased 0xFF; the
  tail of the chip, `0x750000`–`0x800000` (704 KiB), is `rootfs_data`, the
  writable overlay of OpenIPC. The MAC address lives in FACTORY (mtd7); the
  installation overwrites it, and the original MAC is in
  `p52-backup/mtd7.bin`.

Every write is erase + write + readback verify, chunk by chunk, and every
buffer is built and size-checked before the first erase — a size surprise
cannot surface in the middle of writing.

</details>

## 2. Install OpenIPC

1. Power the camera off, insert the prepared card and apply power. Do not hold
   any button: there is no reset button, and neither telnet nor UART is needed
   for the installation.
2. The stock firmware starts as usual; about five seconds later the stock
   service runs `test_shell/install.sh` as root, and the script:
   - checks the card files (sizes, md5) and the flash layout in `/proc/mtd`;
   - generates the 64 KiB OpenIPC U-Boot environment on the camera, from the
     built-in default environment inside `u-boot-ak3918av100-nor.bin`
     (`strings` plus an `awk` CRC32) — no environment file is downloaded;
   - saves a full backup into `p52-backup/` on the card: the nine partition
     images `mtd0`–`mtd8`, the whole chip as one `stock-8M.bin` image, with
     a `MANIFEST.txt`;
   - copies a small runtime kit into `/tmp`, stops the stock applications and
     the hardware watchdog, unmounts `/usr` and `/etc/config`;
   - writes the OpenIPC U-Boot over the stock partitions (mtd0, mtd1, mtd2
     and the head of mtd3), without changing the partition table;
   - writes the environment to `0x40000`–`0x50000`, then
     `firmware.bin.ak3918av100` from `0x50000` across the stock partitions
     (the running root filesystem mtd5 last), verifying every chunk by
     readback;
   - syncs, releases the watchdog, leaves a `p52-done` marker on the card and
     reboots the camera.

   Everything is logged to `p52-install.log` on the card and to the console.
3. Do not interrupt power and do not remove the card until the camera reboots
   into OpenIPC — writing takes a few minutes.
4. When OpenIPC has started, remove the card. The `p52-done` marker makes a
   repeated run do nothing, but it is better not to keep the card inside.

## 3. First boot

On its first boot the camera has no network yet. The image ships with the
Wi-Fi onboarding access point (`BR2_PACKAGE_OPENIPC_WIFI_AP=y` in the builder
profile), so the setup AP is there. Connect to it and set up Wi-Fi as
described in
[Setup access point (Wi-Fi onboarding)](setup-access-point.md). Wi-Fi
credentials can also be set with a QR code if the image includes the scanner —
see [Wireless settings](wireless-settings.md#or-show-the-camera-a-qr-code).

The camera also announces itself over mDNS as `ak3918av100-sc3336.local`
and `openipc.local`; its address can also be found in the router's DHCP
lease table. The WebUI is at `http://<camera-address>/`.

## 4. Updates

Once OpenIPC is running, use the standard [sysupgrade](sysupgrade.md) from the
WebUI or the command line.

## If something goes wrong

- **The script stopped with an error.** On error it stops feeding the hardware
  watchdog and exits, leaving the camera powered on for inspection. The log
  is in `p52-install.log` on the card and on the UART console; keep the card
  with the log and the backup.
  - If the log ends with `no flash writes were made`, the stock system is
    intact: reboot the camera, and it will run the script again by itself.
  - After `POINT OF NO RETURN` / `flash writes were ALREADY STARTED` do not
    count on the stock system running `test_shell` again on the next boot.
- **Restoring the stock firmware.** The backup in `p52-backup/` keeps the
  genuine stock contents of all nine partitions (`mtd0.bin`–`mtd8.bin`, the
  md5 of each in `MANIFEST.txt`); the script also saves the whole 8 MiB chip
  there as one image, `stock-8M.bin` (8 388 608 bytes). With an older backup
  you can assemble the same whole-chip image by concatenating the nine files
  in order, `mtd0.bin` through `mtd8.bin`.
  Restore the **whole 8 MiB image**, not separate partitions:
  - with an external SPI programmer — see
    [SPI flash chip interfacing](flash-chip-interfacing.md) and
    [Equipment for flashing](equipment-flashing.md);
  - or from the U-Boot command line over UART (115200 8N1): with the image
    loaded into RAM, `sf probe; sf erase 0 0x800000` and
    `sf write <address> 0 0x800000`.
  Do **not** try to restore from a running OpenIPC by writing
  `p52-backup/mtdN.bin` to `/dev/mtdN`: the OpenIPC partition numbering and
  layout differ from the stock ones, and `dd` does not erase — the result is
  a corrupt mix, not the stock firmware.
- **Never cut the power while the bootloader is being written** — the log
  prints `POINT OF NO RETURN` at that moment. A camera left without a
  bootloader can only be restored with an external SPI programmer — see
  [SPI flash chip interfacing](flash-chip-interfacing.md) and
  [Equipment for flashing](equipment-flashing.md). Keep your full backup
  available for this.

## Links

- [Backup stock firmware](backup-stock-firmware.md);
- [Setup access point (Wi-Fi onboarding)](setup-access-point.md);
- [Wireless settings](wireless-settings.md);
- [First boot](first-boot.md);
- [Failsafe recovery](failsafe-recovery.md);
- [sysupgrade](sysupgrade.md).
