# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Moes WCM-P52 (Anyka AK3918AV100)
=================================================

This guide covers the **Anyka AK3918AV100** variant of the Moes WCM-P52
(Tuya 4 MP indoor pan/tilt camera). The same model name is also sold with an
Ingenic T31 — that is a different SoC and a different OpenIPC port; check
`/proc/cpuinfo` or the stock firmware before flashing.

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

## What you need

- a microSD card, FAT32, 64 MB or larger;
- a stable power source — do not interrupt power while the camera writes the
  firmware (a power bank is a good idea);
- a full backup of your camera made before the first write — see
  [Backup stock firmware](backup-stock-firmware.md).

## 1. Prepare the card

Format the card as FAT32. Download the **WCM-P52 SD installation package** from
the `latest` release of [OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest)
and copy all files from the package to the **root** of the card, keeping the
names. The package contains the files the stock bootloader and the installer
read from the card: `SQ38_MBM_AK3918AV100N_SC3336_V1.0.0.dtb`, `uImage`,
`root.sqsh4`, `firmware.bin` and the OpenIPC bootloader/environment images.

## 2. Install OpenIPC

1. Power the camera off, insert the prepared card and apply power.
2. The stock bootloader checks the card at every power-up, before autoboot.
   With the installation package on the card it writes the installer to
   flash and starts it.
3. The installer writes the OpenIPC bootloader, environment and firmware and
   reboots the camera; the camera may reboot more than once. Keep the power
   connected and do not remove the card until OpenIPC starts.
4. When OpenIPC starts, remove the card so the installation is not repeated
   on the next boot.

## 3. First boot

On its first boot the camera has no network yet. Connect to its setup access
point and set up Wi-Fi as described in
[Setup access point (Wi-Fi onboarding)](setup-access-point.md). Wi-Fi
credentials can also be set with a QR code if the image includes the scanner —
see [Wireless settings](wireless-settings.md#or-show-the-camera-a-qr-code).

The camera also announces itself over mDNS as `ak3918av100-sc3336.local`
(with `sensor sc3336` in the environment) and `openipc.local`; its address
can also be found in the router's DHCP lease table. The WebUI is at
`http://<camera-address>/`.

## 4. Updates

Once OpenIPC is running, use the standard [sysupgrade](sysupgrade.md) from the
WebUI or the command line. The camera keeps its settings across updates.

## If something goes wrong

- **The camera does not pass the installer or you want to return to the
  stock firmware:** restore the stock images from your backup with the same
  SD-card method — the vendor bootloader writes the stock DTB, kernel,
  rootfs and application from the card. Do not interrupt power during a
  write.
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
