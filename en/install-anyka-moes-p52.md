# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Moes WCM-P52 (Anyka AK3918AV100)
=================================================

**Status: draft — the port is in progress and has not been tested on a
WCM-P52 yet.** The board devicetree and the builder profile are being
prepared; no OpenIPC image or installer for this camera is published yet.
Do not flash a WCM-P52 with files from another board's guide. Progress and
hardware findings are tracked in
[OpenIPC/builder#36](https://github.com/OpenIPC/builder/issues/36).

The WCM-P52 (Tuya Moes 4 MP indoor pan/tilt camera) exists in **two hardware
variants** under the same model name: one on the Anyka **AK3918AV100N** SoC
(64 MB RAM, 8 MB SPI NOR, SmartSens SC3336, AltoBeam ATBM6012B USB Wi-Fi) and
one on the Ingenic **T31**. This page is only about the Anyka variant. Check
`/proc/cpuinfo` or the stock firmware before using it: the T31 is MIPS and a
different OpenIPC port entirely.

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
| Audio | AK3918 codec (`ak_pcm`), speaker amplifier GPIO 69 active low |
| Button | GPIO 56 is a door-bell button in the stock application; the stock firmware has no factory-reset button |
| Ethernet | none |

These values come from analysis of the factory flash dump (see
[OpenIPC/builder#36](https://github.com/OpenIPC/builder/issues/36)); the
hardware itself has not been checked yet during the port.

## Before flashing

The stock flash has nine MTD partitions and holds the per-device FACTORY data
(Tuya identity) and the live U-Boot environment:

| offset | size | partition |
|---|---|---|
| `0x000000` | 220 KiB | UBOOT |
| `0x037000` | 4 KiB | ENV |
| `0x038000` | 4 KiB | ENVBK |
| `0x039000` | 64 KiB | DTB |
| `0x049000` | 1600 KiB | KERNEL |
| `0x1d9000` | 2200 KiB | ROOTFS |
| `0x3ff000` | 400 KiB | CONFIG |
| `0x463000` | 64 KiB | FACTORY |
| `0x473000` | 3636 KiB | APP |

Make a full backup of your own camera before any write, following
[Backup stock firmware](backup-stock-firmware.md). Do not use another
camera's dump to restore ENV/ENVBK or FACTORY. If the OpenIPC split layout is
installed, the stock FACTORY region is overwritten; the MAC address is
restored by the user afterwards (it is not part of this procedure).

## Installation (planned; not ready to follow yet)

The target is the standard OpenIPC **Anyka AV100 split layout** with the
OpenIPC U-Boot — `boot` 256 KiB at `0x0`, `env` 64 KiB at `0x40000`,
`firmware` 7168 KiB at `0x50000` (uImage with appended DTB, then rootfs, then
the `rootfs_data` tail). In this layout `sysupgrade` works normally: it writes
`firmware.bin` through the Linux MTD block devices and carries the overlay
over.

The stock vendor U-Boot (2019.10.0-V4.0.18) has a hard-coded SD-card update
that runs **at every boot**, before autoboot: if the FAT32 card contains
`uImage`, `root.sqsh4`, `usr.sqsh4` or the DTB file
`SQ38_MBM_AK3918AV100N_SC3336_V1.0.0.dtb`, it writes each over its fixed
stock slot (`DTB`/`KERNEL`/`ROOTFS`/`APP`); it never touches UBOOT, ENV, ENVBK
or FACTORY, and it cannot write the OpenIPC U-Boot or a split image.

Two installation routes are being worked on:

- **SD card + mini-installer (preferred):** the stock U-Boot writes a small
  installer rootfs from the card; the installer takes the backup, writes a
  stage-1 environment and then the OpenIPC U-Boot, environment and
  `firmware.bin`; after the next boot OpenIPC starts and `sysupgrade` works.
  The installer and the image are not built or tested yet.
- **telnet from the stock system:** the stock `telnetd` runs as root without a
  password (per the issue thread; verify on your unit). A staged two-session
  procedure over the stock Linux writes the environment and the split image.
  This is a draft as well and requires UART or an SPI programmer for recovery.

The OpenIPC U-Boot for the AV100 family is in
[OpenIPC/u-boot](https://github.com/OpenIPC/u-boot) (branch `anyka/av100` /
`openipc-anyka`); the AV100 header layout (`load 0x80DFFC00`, length from
`0x200`) is fixed in
[OpenIPC/u-boot#155](https://github.com/OpenIPC/u-boot/pull/155). The release
bootloader for the oQo ICF001 must not be copied to a WCM-P52.

## First boot (what will be checked)

Once an image is available, the first boot is expected to provide the setup
access point and Wi-Fi onboarding described in
[Setup access point (Wi-Fi onboarding)](setup-access-point.md); the camera
name will be `ak3918av100-sc3336` with `sensor sc3336` in the environment.
The following remain to be verified on real hardware:

- boot, video from the SC3336, day/night with the IR-cut filter and IR LED;
- ATBM6012B USB Wi-Fi (association, 2.4/5 GHz bands);
- PTZ direction/coil order, travel limits and speeds;
- audio capture and the speaker amplifier on GPIO 69;
- microSD, power-off and `sysupgrade` (including the overlay carry-over).

## If something goes wrong

- **Kernel/rootfs/APP/DTB corrupted, bootloader intact:** the stock SD-card
  update (with the stock files from your backup) can restore the stock
  slots; the trigger is automatic whenever the card is present at power-up.
- **Bootloader (UBOOT) damaged:** only an external SPI programmer can restore
  it — see [SPI flash chip interfacing](flash-chip-interfacing.md) and
  [Equipment for flashing](equipment-flashing.md). Keep a full dump of your
  camera before any write.
- **Wrong variant / wrong board:** do not flash; both the Anyka and Ingenic
  T31 variants are sold as WCM-P52.

## Links

- [OpenIPC/builder#36](https://github.com/OpenIPC/builder/issues/36) — Moes
  WCM-P52 support request and dump;
- [Backup stock firmware](backup-stock-firmware.md);
- [Setup access point (Wi-Fi onboarding)](setup-access-point.md);
- [Wireless settings](wireless-settings.md);
- [First boot](first-boot.md);
- [Failsafe recovery](failsafe-recovery.md);
- [sysupgrade](sysupgrade.md).
