# OpenIPC Wiki
[Table of Content](../README.md)

For the Tuya / Smart Life indoor pan-tilt camera on board **F1602-D2** (sold unbranded or under various brand names).

Identify it by the sticker on the microSD slot: `F1602-D2` / `8.37.200` (stock firmware version) / production date. The stock app is the OEM's Tuya SDK application (`dgiot`), built for platform "HC1702".

## BOM

SoC: FH8852V200 (Fullhan, 64 MB DDR: Linux `mem=32M`, 32 MB for the media pipeline)  
Flash: XM25QH64C (8 MB NOR)  
Sensor: MIS4001 (4 MP, 2560x1440, MIPI), see [Sensor](#sensor)  
Wi-Fi: RTL8733BU on USB (`0bda:f72b`)  
Motors: 2 x 4-wire stepper, driven directly from SoC GPIOs  
SD card: microSD slot with only one data line wired (works in 1-bit mode only, see [SD card](#sd-card))

## Installation

This camera was flashed with a CH341A programmer on the SPI flash. **Before connecting a CH341A, check that its SPI data lines really run at 3.3 V.** Some CH341A Mini boards drive 5 V on the data lines even with the jumper set to 3.3 V, which can damage the camera. See [CH341A voltage fix](hardware-programmer-ch341a-voltage-fix.md). Back up the full 8 MB first ([backing up the stock firmware](backup-stock-firmware.md)). The serial console (115200 8N1) is useful for debugging.

U-Boot env used:

```
fw_setenv sensor mis4001
fw_setenv wlandev rtl8733bu-fh8852v200
fw_setenv wlanssid "MySSID"
fw_setenv wlanpass "password"
reboot
```

## Wi-Fi

Without a fix the RTL8733BU never appears: the SoC's USB VBUS sense reads "invalid", so the USB host reports a false overcurrent and switches the port off. The fix (enable `CONFIG_USB_DWC2_VBVALIDOVEN` in the kernel, plus the `rtl8733bu-fh8852v200` profile) is proposed in [OpenIPC/firmware#3026](https://github.com/OpenIPC/firmware/pull/3026).

## Sensor

MIS4001 isn't in the stock OpenIPC sensor package yet: see [OpenIPC/firmware#3027](https://github.com/OpenIPC/firmware/issues/3027).
- The camera is mounted upside down, so use `image.flip: true` and `image.mirror: true` (`image.rotate` isn't supported on this SoC). With the original stock driver settings, mirroring turns the picture magenta; #3027 has the fix.
- Tuning based on the OVOS05 files needs a lower black level, otherwise shadows turn green. Details are in #3027.

## GPIO map

| Function | GPIO | Notes |
|---|---|---|
| Pan motor (A, B, C, D) | 41, 42, 37, 38 | these pins boot as PWM: switch them to GPIO first |
| Tilt motor (A, B, C, D) | 3, 2, 1, 0 | these pins boot as PWM: switch them to GPIO first |
| IR-cut | 9, 10 | `nightMode.irCutPin1/2` |
| IR LEDs | 44 | `nightMode.backlightPin` |
| White light | 43 | `nightMode.whiteLightPin` |
| Speaker amplifier | 4 | audio isn't supported by majestic on Fullhan yet: [OpenIPC/majestic#410](https://github.com/OpenIPC/majestic/issues/410) |
| Reset button | 27 | its pin boots as an ADC input: switch it to GPIO first; idle 1, pressed 0 |
| Light sensor | 26 | its pin boots as an ADC input: switched to GPIO it reads 1 = light, 0 = dark (`nightMode.lightSensorPin: 26`). Analog support: [OpenIPC/majestic#411](https://github.com/OpenIPC/majestic/issues/411) |

## Pan / tilt

The motors use the usual half-step sequence (A, AB, B, BC, C, CD, D, DA) on the pins above, in the order listed. Range from the homing stops: pan about 2590 half-steps, tilt 1840 (stock value). Pan has about 20 half-steps of gear backlash. Don't use the stock `motor_gpio.ko`: it hard-locks the OpenIPC kernel.

## SD card

Only one data line is wired to the slot, so the card works only in 1-bit mode. With the default 4-bit setting the card is detected, but every read fails with `SDC CRC error ... error -84`. Until the bus width can be configured ([OpenIPC/linux#350](https://github.com/OpenIPC/linux/issues/350), which has a tested workaround), cards are unusable on stock builds. With 1-bit mode the card mounts automatically: at `/mnt/mmcblk0` if it has no partition table, otherwise at `/mnt/mmcblk0p1`. It writes at about 2 MB/s, enough for recording.
