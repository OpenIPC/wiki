  # OpenIPC Wiki
  [Table of Content](../README.md)

  For the Tuya / Smart Life indoor pan-tilt camera on board **F1602-D2** (sold unbranded or under various brand names).

  Identify it by the sticker on the microSD slot: `F1602-D2` / `8.37.200` (stock firmware version) / production date. The stock app is the OEM's Tuya SDK application (`dgiot`), built for platform "HC1702".

  ## BOM

  SoC: FH8852V200 (Fullhan, 64 MB DDR: Linux `mem=32M`, 32 MB for the media pipeline)  
  Flash: XM25QH64C (8 MB NOR)  
  Sensor: MIS4001 (4 MP, 2560x1440, MIPI), see [Sensor](#sensor)  
  Wi-Fi: RTL8733BU on USB (`0bda:f72b`), see [Wi-Fi](#wi-fi)  
  Motors: 2 x 4-wire stepper, driven directly from SoC GPIOs, see [Pan / tilt](#pan--tilt)  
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

  Without a fix the RTL8733BU never appears: the SoC's USB VBUS sense reads "invalid", so the USB host reports a false overcurrent and switches the port off. The kernel fix (`CONFIG_USB_DWC2_VBVALIDOVEN`) and the `rtl8733bu-fh8852v200` profile are proposed in [OpenIPC/firmware#3026](https://github.com/OpenIPC/firmware/pull/3026). The RTL8733BU driver itself is too big for the generic fh8852v200 lite image, so it will come with a device profile for this camera in [OpenIPC/builder](https://github.com/OpenIPC/builder).

  ## Sensor

  MIS4001 isn't in the stock OpenIPC sensor package yet: see [OpenIPC/firmware#3027](https://github.com/OpenIPC/firmware/issues/3027).
  - The camera is mounted upside down, so use `image.flip: true` and `image.mirror: true` (`image.rotate` isn't supported on this SoC). With the original stock driver settings, mirroring turns the picture magenta; #3027 has the fix.
  - Tuning based on the OVOS05 files needs a lower black level, otherwise shadows turn green. Details are in #3027.

  ## GPIO map

  | Function | GPIO | Notes |
  |---|---|---|
  | Pan motor (A, B, C, D) | 41, 42, 37, 38 | the pads don't boot as GPIO; gpiostep switches them itself, see [Pan / tilt](#pan--tilt) |
  | Tilt motor (A, B, C, D) | 3, 2, 1, 0 | as for pan |
  | IR-cut | 9, 10 | `nightMode.irCutPin1/2` |
  | IR LEDs | 44 | `nightMode.backlightPin` |
  | White light | 43 | `nightMode.whiteLightPin` |
  | Speaker amplifier | 4 | `audio.speakerPin`, see [Audio](#audio) |
  | Reset button | 27 | its pin boots as an ADC input: switch it to GPIO first; idle 1, pressed 0 |
  | Light sensor | 26 / ADC channel 0 | see [Day / night](#day--night) |

  ## Audio

  The microphone and speaker work with majestic from the nightly ([OpenIPC/majestic#410](https://github.com/OpenIPC/majestic/issues/410)). In `/etc/majestic.yaml`:

  ```yaml
  audio:
    enabled: true
    outputEnabled: true
    speakerPin: 4
  ```

  ## Day / night

  The light sensor is best read through the ADC ([OpenIPC/majestic#411](https://github.com/OpenIPC/majestic/issues/411), in the nightly). The two thresholds give a dead band, so the picture doesn't flicker between day and night at dusk. Higher readings mean brighter on this board, hence `adcInvert`:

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

  The fh8852v200 lite image ships `majestic-af` and the gpiostep driver ([OpenIPC/majestic#412](https://github.com/OpenIPC/majestic/issues/412), [OpenIPC/firmware#3040](https://github.com/OpenIPC/firmware/pull/3040)). gpiostep switches the motor pads to GPIO itself, so no pad setup is needed. The board needs three settings.

  `/etc/modules`:

  ```
  gpiostep pan_gpios=41,42,37,38 tilt_gpios=3,2,1,0
  ```

  `/etc/gpiostep.conf`:

  ```
  pan_travel=320
  tilt_travel=230
  pan_left=-1
  tilt_up=1
  pan_delay_us=1000
  tilt_delay_us=1000
  home=1
  pan_home_delay_us=2000
  tilt_home_delay_us=2000
  ```

  `/etc/majestic.yaml`:

  ```yaml
  ptz:
    enabled: true
    actuator: gpiostep
  ```

  Notes:
  - Travel is in gpiostep steps of 8 half-steps. Pan: the stop measured at about 2590 half-steps, so 320 steps (2560 half-steps) stays just inside it; the stock firmware uses a conservative 290. Tilt: 230 is the stock value (1840 half-steps).
  - `pan_left=-1` and `tilt_up=1` are for the camera hanging upside down with the picture flipped and mirrored.
  - The two `*_home_delay_us=2000` lines matter: this kernel has no high-resolution timers (HZ=100), so any delay of 2.5 ms or more sleeps a whole 10 ms tick, and the default homing delay makes homing take about 40 s instead of 19 s. See the gpiostep Readme.
  - Pan has about 20 half-steps of gear backlash.
  - Don't use the stock `motor_gpio.ko`: it hard-locks the OpenIPC kernel.

  ## SD card

  Only one data line is wired to the slot, so the card works only in 1-bit mode. With the default 4-bit setting the card is detected, but every read fails with `SDC CRC error ... error -84` ([OpenIPC/linux#350](https://github.com/OpenIPC/linux/issues/350)).

  The fix, [OpenIPC/linux#352](https://github.com/OpenIPC/linux/pull/352), is in the firmware nightlies built since it merged on 2026-12-02. With one of those, add `fh_mci.buswidth=1` to the kernel command line, once, and reboot:

  ```
  fw_setenv bootargs "$(fw_printenv bootargs | sed 's/^bootargs=//') fh_mci.buswidth=1"
  reboot
  ```

  The card then mounts automatically: at `/mnt/mmcblk0` if it has no partition table, otherwise at `/mnt/mmcblk0p1`. It writes at about 2 MB/s, enough for recording.
