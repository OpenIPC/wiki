# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Moes WCM-P52 (Anyka AK3918AV100)
=================================================

This guide covers the **Anyka AK3918AV100** variant of the Moes WCM-P52
(Tuya 4 MP indoor pan/tilt camera). The same model name is also sold with an
Ingenic T31 — that is a different SoC and a different OpenIPC port; check
`/proc/cpuinfo` or the stock firmware before flashing.

> [!WARNING]
> This installation method is experimental: it has been checked only partially
> in QEMU and has not been verified on a real WCM-P52 yet. Do not flash the
> camera without a full backup and a way to recover it (a UART console or an
> external SPI programmer). The SD installation package
> (`moes-wcm-p52-sd-installer.zip`) is attached to a comment in the
> [WCM-P52 builder thread](https://github.com/OpenIPC/builder/issues/36).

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

- a microSD card, FAT32, 64 MB or larger;
- a stable power source — do not interrupt power while the camera writes the
  firmware (a power bank is a good idea);
- a full backup of your camera made before the first write — see
  [Backup stock firmware](backup-stock-firmware.md).

> [!NOTE]
> At the first boot, before writing anything, the installer saves `mtd0`–`mtd8`
> into `p52-backup/` on the card, with a `MANIFEST.txt`. This is not a full
> stock backup though: the stock bootloader overwrites the DTB/KERNEL/ROOTFS
> flash slots with the installer files from the card before Linux starts, so
> the `mtd3`/`mtd4`/`mtd5` images in `p52-backup/` contain the installer, not
> your stock firmware. To keep a way back to stock, make a complete flash dump
> before inserting the installation card —
> [Backup stock firmware](backup-stock-firmware.md).

## 1. Prepare the card

Format the card as FAT32 with an **MBR partition table and a single primary
partition**: the stock bootloader of the P52 does not read a superfloppy (a
card without a partition table). Download the SD installation package
`moes-wcm-p52-sd-installer.zip` — it is attached to a comment in the
[WCM-P52 builder thread](https://github.com/OpenIPC/builder/issues/36) —
unpack it and copy **all** files from the archive to the **root** of the card,
keeping the names. Do not put the files into a subfolder and do not write them
with `dd` to the device: the card is a plain FAT32 drive the bootloader reads
files from. Nothing has to be created by hand — everything, including the
`p52-installer.id` marker the installer looks for, is already in the archive.
Leave at least 10 MiB free on the card: at the first boot the installer writes
a flash backup into `p52-backup/`. If you want to double-check the copies, run
`sha256sum -c SHA256SUMS` on the card (Linux/macOS; on Windows `certutil` can
compute the same hashes).

The package contains:

| File | Size, bytes | What it is |
|---|---|---|
| `SQ38_MBM_AK3918AV100N_SC3336_V1.0.0.dtb` | 61 726 | installer device tree (DTB slot) |
| `uImage` | 913 248 | installer kernel (KERNEL slot) |
| `root.sqsh4` | 655 360 | installer mini-rootfs (ROOTFS slot) |
| `firmware.bin` | 7 143 424 | split OpenIPC firmware, written at boot 2 |
| `u-boot-288k-pad.bin` | 245 760 | OpenIPC U-Boot, padded to 0x3C000; written at boot 2 |
| `env-stage1-4k.bin` | 4 096 | patch of the stock environment for the 288 KB U-Boot; written at boot 1 |
| `env-openipc-64k.bin` | 65 536 | OpenIPC U-Boot environment; written at boot 2 |
| `p52-installer.id` | — | marker file the installer looks for on the card |
| `SHA256SUMS`, `README.txt` | — | checksums and a short memo |

Do not add `usr.sqsh4` to the card: it is left out of the package on purpose —
with it on the card the stock bootloader would overwrite the APP partition
with it.

## 2. Install OpenIPC

1. Power the camera off, insert the prepared card and apply power. Do not hold
   any button: the stock bootloader checks the card at every power-up by
   itself, and the camera has no reset button anyway.
2. The installation takes three boots. Do not interrupt power and do not
   remove the card until OpenIPC starts — writing the firmware takes time.
   - **boot 1:** the stock bootloader copies the installer from the card into
     flash and boots it; the installer saves a flash backup into
     `p52-backup/` on the card, writes the environment patch and reboots;
   - **boot 2:** the installer writes the OpenIPC U-Boot, its environment and
     `firmware.bin`, and reboots;
   - **boot 3:** OpenIPC starts from the flash.
3. When OpenIPC starts, remove the card so the installation is not repeated
   on the next boot.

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

- **The installer stops with an error:** on error it does not reboot. The log
  is in `p52-install.log` on the card and on the UART console. While the log
  shows `POINT OF NO RETURN` the flash is being written — do not cut the
  power at this point. Keep the card and the log.
- **The bootloader is damaged:** restore it with an external SPI programmer —
  see [SPI flash chip interfacing](flash-chip-interfacing.md) and
  [Equipment for flashing](equipment-flashing.md). Keep your full backup
  available for this.

## Links

- [Backup stock firmware](backup-stock-firmware.md);
- [Setup access point (Wi-Fi onboarding)](setup-access-point.md);
- [Wireless settings](wireless-settings.md);
- [First boot](first-boot.md);
- [Failsafe recovery](failsafe-recovery.md);
- [sysupgrade](sysupgrade.md).
