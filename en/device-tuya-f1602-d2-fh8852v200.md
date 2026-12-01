# OpenIPC Wiki
[Table of Content](../README.md)

<!-- File name in the wiki repo: en/device-tuya-f1602-d2-fh8852v200.md -->

For the Tuya / Smart Life indoor pan-tilt camera on board **F1602-D2** (sold unbranded or under various brand names).

Identify it by the sticker on the microSD slot: `F1602-D2` / `8.37.200` (stock firmware version) / production date. The stock app is the OEM's Tuya SDK application (`dgiot`), built for platform "HC1702".

## BOM

SoC: FH8852V200 (Fullhan, 64 MB DDR: Linux `mem=32M`, 32 MB for the media pipeline)  
Flash: XM25QH64C (8 MB NOR)  
Sensor: MIS4001 (4 MP, 2560x1440, MIPI), see [Sensor](#sensor)  
Wi-Fi: RTL8733BU on USB (`0bda:f72b`)  
Motors: 2 x 4-wire stepper, driven directly from SoC GPIOs  
SD card: SD0 slot, **only DATA0 wired (1-bit)**

## Installation

This camera was flashed with a CH341A programmer on the SPI flash. Back up the full 8 MB first. The serial console (115200 8N1) is useful for debugging.

U-Boot env used:

```
fw_setenv sensor mis4001
fw_setenv wlandev rtl8733bu-fh8852v200
fw_setenv wlanssid "MySSID"
fw_setenv wlanpass "password"
```

## Wi-Fi

The SoC's USB VBUS sense reads "invalid", so dwc2 reports a false overcurrent and removes port power: the RTL8733BU never enumerates. Fix: `CONFIG_USB_DWC2_VBVALIDOVEN=y` in the kernel (PR pending). Equivalent runtime workaround before loading the driver:

```
modprobe dwc2
devmem 0xe0700000 32 $(( $(devmem 0xe0700000) | 0xC ))   # GOTGCTL VbvalidOvEn + VbvalidOvVal
modprobe 8733bu
```

## Sensor

MIS4001 isn't in the stock OpenIPC sensor package yet (see the issue). Notes for anyone tuning it:
- Mirror/flip Bayer table, indexed `mirror<<1 | flip`: normal = 2, mirror+flip = 0.
- The camera is mounted upside down, so use `image.flip: true` and `image.mirror: true` (`image.rotate` isn't supported on this SoC).
- Based on the OVOS05 tuning: black level should be about 50 % of the OVOS05 value, otherwise shadows turn green.

## GPIO map

| Function | GPIO / pad | Notes |
|---|---|---|
| Pan motor (A, B, C, D) | 41, 42, 37, 38 | pads 13, 14, 11, 12 default to PWM: set mux sel = 1 |
| Tilt motor (A, B, C, D) | 3, 2, 1, 0 | pads 40..37 default to PWM: set mux sel = 1 |
| IR-cut | 9, 10 | `nightMode.irCutPin1/2` |
| IR LEDs | 44 | `nightMode.backlightPin` |
| White light | 43 | `nightMode.whiteLightPin` |
| Speaker amplifier | 4 | audio isn't supported by majestic on Fullhan yet |
| Reset button | 27 | pad 60 (default SADC_XAIN1): set mux sel = 1; idle 1, pressed 0 |
| Light sensor | SADC ch 0 / GPIO 26 | pad 59: as GPIO26 reads 1 = light, 0 = dark (`nightMode.lightSensorPin: 26`) |

Pad mux registers are at `0xF0000000 + 0x80 + pad*4`. The function select is bits 24-27.

## Pan / tilt

Half-step sequence, as in the stock driver: A, AB, B, BC, C, CD, D, DA on the pins above in that order. Range from the homing stops: pan about 2590 half-steps, tilt 1840 (stock value). Pan has about 20 half-steps of gear backlash. Don't use the stock `motor_gpio.ko`: it hard-locks the OpenIPC kernel.

## SD card

Only DATA0 is wired. In 4-bit mode (the kernel default) the card is detected, but every read fails with `SDC CRC error ... error -84`. Workaround until the bus width is configurable (see the issue): clear `MMC_CAP_4_BIT_DATA` in the `fh_mci_sd` platform data and re-probe `fh_mci.0`. The card then mounts at `/mnt/mmcblk0` (about 2 MB/s write).
