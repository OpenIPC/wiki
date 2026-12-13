# Tuya F1602-D2 pan/tilt (FH8852V200 + MIS4001)
[Table of Content](../README.md)

For the Tuya / Smart Life indoor pan-tilt camera on board **F1602-D2** (sold unbranded or under various brand names).

Identify it by the sticker on the microSD slot: `F1602-D2` / `8.37.200` (stock firmware version) / production date. The stock app is the OEM's Tuya SDK application (`dgiot`), built for platform "HC1702".

## BOM

SoC: FH8852V200 (Fullhan, 64 MB DDR: Linux `mem=31M`, 32 MB for the media pipeline (set on the first boot, [OpenIPC/firmware#3069](https://github.com/OpenIPC/firmware/pull/3069)))  
Flash: XM25QH64C (8 MB NOR)  
Sensor: MIS4001 (4 MP, 2560x1440, MIPI), see [Sensor](#sensor)  
Wi-Fi: RTL8733BU on USB (`0bda:f72b`), see [Wi-Fi](#wi-fi)  
Motors: 2 x 4-wire stepper, driven directly from SoC GPIOs, see [Pan / tilt](#pan--tilt)  
SD card: microSD slot with only one data line wired (works in 1-bit mode only, see [SD card](#sd-card))

## Installation

Use this board's own image from [OpenIPC/builder](https://github.com/OpenIPC/builder) (profile `fh8852v200_lite_tuya-f1602-d2`), not the generic fh8852v200 firmware. The generic image has no RTL8733BU driver, and this camera's Ethernet socket isn't wired, so it would start with no network at all. The builder image also brings the camera's settings: sensor, Wi-Fi device, motors, night mode and audio.

### First install, with a programmer

This camera was flashed with a CH341A programmer on the SPI flash. **Before connecting a CH341A, check that its SPI data lines really run at 3.3 V.** Some CH341A Mini boards drive 5 V on the data lines even with the jumper set to 3.3 V, which can damage the camera. See [CH341A voltage fix](hardware-programmer-ch341a-voltage-fix.md). Back up the full 8 MB first ([backing up the stock firmware](backup-stock-firmware.md)). The serial console (115200 8N1) is useful for debugging.

Build an 8 MB image from OpenIPC's U-Boot and the board's kernel and rootfs:

```
wget https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-fh8852v200-nor.bin
wget https://github.com/OpenIPC/builder/releases/download/latest/fh8852v200_lite_tuya-f1602-d2-nor.tgz
tar -xzf fh8852v200_lite_tuya-f1602-d2-nor.tgz
md5sum -c uImage.fh8852v200.md5sum rootfs.squashfs.fh8852v200.md5sum

tr '\000' '\377' < /dev/zero | head -c 8M > openipc-f1602-d2.bin
dd if=u-boot-fh8852v200-nor.bin of=openipc-f1602-d2.bin conv=notrunc
dd if=uImage.fh8852v200 of=openipc-f1602-d2.bin bs=64k seek=5 conv=notrunc
dd if=rootfs.squashfs.fh8852v200 of=openipc-f1602-d2.bin bs=64k seek=37 conv=notrunc
```

| Offset | Size | Contents |
|---|---|---|
| 0x000000 | 256 KB | U-Boot |
| 0x040000 | 64 KB | U-Boot environment, left erased |
| 0x050000 | 2 MB | kernel (`uImage.fh8852v200`) |
| 0x250000 | 5 MB | rootfs (`rootfs.squashfs.fh8852v200`) |
| 0x750000 | 704 KB | overlay (settings), left erased |

Write `openipc-f1602-d2.bin` to the whole chip and verify it, for example with `flashrom -p ch341a_spi -w openipc-f1602-d2.bin`.

On the first boot the image sets the U-Boot variables it needs itself (`sensor mis4001`, `wlandev rtl8733bu-fh8852v200`), applies the camera's majestic settings, and reboots once to fit the media memory (`mem=31M`). Then set up Wi-Fi. If Wi-Fi never comes up, check those two variables from the serial console (see below).

Installing over the serial console from the stock bootloader, without a programmer, hasn't been tried on this camera.

### Wi-Fi setup

With a QR code ([OpenIPC/builder#293](https://github.com/OpenIPC/builder/pull/293)): for 30 seconds after each boot the camera looks for a Wi-Fi QR code, such as the one a phone shows to share its network. Hold it in front of the lens. The IR-cut filter clicks as a signal: the camera joins the network, saves it in the U-Boot environment and reboots. The QR scanner is in builder images built since that PR merged on 2026-12-04; older ones need the serial console.

Or from the serial console (log in as `root`):

```
fw_setenv sensor mis4001
fw_setenv wlandev rtl8733bu-fh8852v200
fw_setenv wlanssid "MySSID"
fw_setenv wlanpass "password"
reboot
```

The network is kept in the U-Boot environment, so a factory reset (`firstboot`, or the reset button held for 10 s) keeps it.

### Updating

Copy the kernel and rootfs from a newer `fh8852v200_lite_tuya-f1602-d2-nor.tgz` to `/tmp` on the camera, then:

```
sysupgrade --kernel=/tmp/uImage.fh8852v200 --rootfs=/tmp/rootfs.squashfs.fh8852v200 -z
```

This keeps the settings; add `-n` to reset them too. The image points `sysupgrade` at this board's builder release (the `upgrade` U-Boot variable), not at the generic firmware.

## Wi-Fi

The RTL8733BU works on 2.4 GHz and 5 GHz: Wi-Fi 4 (802.11 b/g/n) on both bands, no 802.11ac. Its driver is in the builder image for this board; it's too big for the generic fh8852v200 lite image.

It needs a kernel fix: the SoC's USB VBUS sense reads "invalid", so without the fix the USB host reports a false overcurrent, switches the port off, and the RTL8733BU never appears. The fix (`CONFIG_USB_DWC2_VBVALIDOVEN`) and the `rtl8733bu-fh8852v200` Wi-Fi profile are in the firmware since [OpenIPC/firmware#3026](https://github.com/OpenIPC/firmware/pull/3026).

## Sensor

The MIS4001 library and its tuning are built from source in [OpenIPC/openfullhan](https://github.com/OpenIPC/openfullhan) and ship in the builder image ([OpenIPC/builder#294](https://github.com/OpenIPC/builder/pull/294), [OpenIPC/firmware#3078](https://github.com/OpenIPC/firmware/pull/3078)). The tuning already has the lower black level this sensor needs; with the original one, shadows turned green.

- All four `image.flip` / `image.mirror` combinations give the right colours, from a fresh start and when switched live ([OpenIPC/builder#292](https://github.com/OpenIPC/builder/pull/292), [OpenIPC/majestic#416](https://github.com/OpenIPC/majestic/issues/416)). Older images could turn the picture magenta.
- The builder image sets both off, for the camera standing upright. Hung upside down, set both to `true` (`image.rotate` isn't supported on this SoC), and swap the pan/tilt directions, see [Pan / tilt](#pan--tilt).

## GPIO map

| Function | GPIO | Notes |
|---|---|---|
| Pan motor (A, B, C, D) | 41, 42, 37, 38 | the pads don't boot as GPIO; gpiostep switches them itself, see [Pan / tilt](#pan--tilt) |
| Tilt motor (A, B, C, D) | 3, 2, 1, 0 | as for pan |
| IR-cut | 9, 10 | `nightMode.irCutPin1/2` |
| IR LEDs | 44 | `nightMode.backlightPin` |
| White light | 43 | `nightMode.whiteLightPin` |
| Speaker amplifier | 4 | `audio.speakerPin`, see [Audio](#audio) |
| Reset button | 27 | its pin boots as an ADC input: switch it to GPIO first; idle 1, pressed 0. The builder image's `S96resetbtn` does this: hold 10 s for a factory reset |
| Light sensor | 26 / ADC channel 0 | see [Day / night](#day--night) |

## Audio

The microphone and speaker work ([OpenIPC/majestic#410](https://github.com/OpenIPC/majestic/issues/410)). The builder image sets this in `/etc/majestic.yaml`:

```yaml
audio:
  enabled: true
  outputEnabled: true
  speakerPin: 4
```

## Day / night

The light sensor is best read through the ADC ([OpenIPC/majestic#411](https://github.com/OpenIPC/majestic/issues/411)); the builder image sets this up. The two thresholds give a dead band, so the picture doesn't flicker between day and night at dusk. Higher readings mean brighter on this board, hence `adcInvert`:

```yaml
nightMode:
  lightMonitor: true
  adcReadout: true
  adcInvert: true
  adcChannel: 0
  minThreshold: 320
  maxThreshold: 1400
```

Alternative: switch pin 26 to GPIO and read it digitally (1 = light, 0 = dark) with `nightMode.lightSensorPin: 26`. That has no dead band.

## Pan / tilt

The firmware ships `majestic-af` and the gpiostep driver ([OpenIPC/majestic#412](https://github.com/OpenIPC/majestic/issues/412), [OpenIPC/firmware#3040](https://github.com/OpenIPC/firmware/pull/3040)). gpiostep switches the motor pads to GPIO itself, so no pad setup is needed. The board needs three settings, all in the builder image.

`/etc/modules`:

```
gpiostep pan_gpios=41,42,37,38 tilt_gpios=3,2,1,0
```

`/etc/gpiostep.conf`, for the camera standing upright ([OpenIPC/builder#296](https://github.com/OpenIPC/builder/pull/296)):

```
pan_travel=288
tilt_travel=142
pan_left=1
tilt_up=-1
pan_delay_us=1000
tilt_delay_us=1000
home=1
pan_home_delay_us=2000
tilt_home_delay_us=2000
pan_frame_steps=128
tilt_frame_steps=60
```

`/etc/majestic.yaml`:

```yaml
ptz:
  enabled: true
  actuator: gpiostep
```

Notes:
- Travel is in gpiostep steps of 8 half-steps, measured stop to stop by the picture shift: pan about 292 (the stock firmware uses 290), tilt about 146. The values above stop a few steps short. Images built before OpenIPC/builder#296 have 320 and 230, which drive the head into the stops at the far ends, where it grinds.
- Hung upside down (with `image.flip` and `image.mirror` on), use `pan_left=-1` and `tilt_up=1`.
- The head finds both stops once per boot, then centres; it grinds against them briefly while it does.
- The two `*_home_delay_us=2000` lines matter: this kernel has no high-resolution timers (HZ=100), so any delay of 2.5 ms or more sleeps a whole 10 ms tick, and the default homing delay makes homing take about 40 s instead of 19 s. See the gpiostep Readme.
- While majestic streams, the head moves about 2.5x slower than `*_delay_us` asks: gpiostep gives the CPU away after every half-step, and majestic takes it. With majestic stopped it runs at the configured rate.
- Pan has about 20 half-steps of gear backlash.
- Don't use the stock `motor_gpio.ko`: it hard-locks the OpenIPC kernel.

## SD card

Only one data line is wired to the slot, so the card works only in 1-bit mode. With the default 4-bit setting the card is detected, but every read fails with `SDC CRC error ... error -84` ([OpenIPC/linux#350](https://github.com/OpenIPC/linux/issues/350)).

The fix is [OpenIPC/linux#352](https://github.com/OpenIPC/linux/pull/352): the kernel command line needs `fh_mci.buswidth=1`. The builder image adds it on its first boot. On another image, add it once and reboot:

```
fw_setenv bootargs "$(fw_printenv bootargs | sed 's/^bootargs=//') fh_mci.buswidth=1"
reboot
```

The card then mounts automatically: at `/mnt/mmcblk0` if it has no partition table, otherwise at `/mnt/mmcblk0p1`. It writes at about 2 MB/s, enough for recording.
