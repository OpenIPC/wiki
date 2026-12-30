# XiongMai X6E-WEQ two-lens pan/tilt (XM535D1 + 2 x SC2331)
[Table of Content](../README.md)

For the iCSee camera with two lenses, one fixed and one on a pan/tilt head, on XiongMai module **X6E-WEQ**.

Identify it by the marking on the board: `IPG-X6EC-WEQ` (`C8.06` on the one described here; the stock firmware calls the module `X6E-WEQ`, without the C). The stock firmware's name contains `XM535D1_X6E-WEQ`.

Everything below was checked on one camera, unless it says otherwise.

## BOM

SoC: XM535D1 (XiongMai, 64 MB DDR: Linux `mem=28M`, 36 MB for video, see [Memory](#memory))  
Flash: 8 MB SPI NOR  
Sensors: 2 x SC2331 (2 MP, MIPI) on I2C bus 0, `0x30` on the fixed lens and `0x32` on the moving one. SC2336 has been reported on this board too  
Wi-Fi: AltoBeam ATBM6012BX on USB (`007a:888b`)  
Ethernet: yes  
Motors: 2 x stepper, driven from SoC GPIOs, see [Pan / tilt](#pan--tilt)  
SD card: microSD slot

## What works

| Function | State |
|---|---|
| Both lenses, 1920x1080 H.265 at 12.5 fps each | works; 3 hours over Wi-Fi with sound, no reconnects |
| Snapshots | works, one address per lens |
| Pan / tilt | works |
| Day / night, infrared and white light | works |
| Microphone, speaker | works |
| Wi-Fi, Ethernet | works |
| SD card | read at about 20 MB/s; writing is not tested |
| Substream | not beside two Full HD lenses, see [Streams](#streams) |
| Person detection | not tested on this camera. The chip can do it, but it needs free video memory, and two Full HD lenses leave little: see [Object detection](object-detection.md) |

12.5 fps isn't a fault: the stock firmware runs these sensors at 12 fps too.

## Installation

Use this board's own image from [OpenIPC/builder](https://github.com/OpenIPC/builder) (profile `xm535d1_lite_xm-x6e-weq`), not a generic one. It has the Wi-Fi driver, the motor pins and the camera's settings.

Take the nightly of 30 December 2026 or a later one. Older images don't have the two-lens layout, the 28M memory split and the pan/tilt calibration ([OpenIPC/builder#373](https://github.com/OpenIPC/builder/pull/373)). The picture orientation came separately, see [Picture orientation](#picture-orientation). The values were tested on the camera, but set by hand: a first boot of the finished profile has run only in an emulator so far.

### Before you start

- **Back up the full 8 MB first** ([backing up the stock firmware](backup-stock-firmware.md)). Keep the copy private: it holds your Wi-Fi password.
- You need a 3.3 V serial adapter (115200 8N1), the Ethernet cable and a [TFTP server](installation-tftpd.md).
- The stock bootloader asks for a password. The first one under [known bootloader passwords](help-uboot.md#known-bootloader-passwords) works.
- After the bootloader, the stock firmware prints nothing on the serial port. That is normal.

### Installing from the stock bootloader

The vendor bootloader stays. Put `firmware.bin.xm535d1` in the root of the TFTP server:

```
wget https://github.com/OpenIPC/builder/releases/download/latest/xm535d1_lite_xm-x6e-weq-nor-split.tgz
tar -xzf xm535d1_lite_xm-x6e-weq-nor-split.tgz
md5sum -c firmware.bin.xm535d1.md5sum
```

Press Ctrl+C at power-on to stop the bootloader, then load the file into memory. Use your own addresses:

```
setenv ipaddr 192.168.1.10
setenv serverip 192.168.1.254
tftp 0x81000000 firmware.bin.xm535d1
crc32 0x81000000 ${filesize}
```

Compare the result with the file's CRC32 on the computer, for example from `python3 -c "import zlib; print('%08x' % zlib.crc32(open('firmware.bin.xm535d1','rb').read()))"`. **Go on only if they match.** From here the stock firmware is erased; don't cut the power:

```
sf probe 0
sf erase 0x50000 0x7b0000
sf write 0x81000000 0x50000 ${filesize}
```

Read it back. The checksum must be the same again; if it isn't, repeat the erase and the write before you restart:

```
sf read 0x82000000 0x50000 ${filesize}
crc32 0x82000000 ${filesize}
```

Then save the boot settings and start:

```
setenv bootargs 'mem=28M console=ttyAMA0,115200 panic=20 rootfstype=squashfs init=/init mtdparts=xm_sfc:256k(boot),64k(env),-(firmware)'
setenv bootcmd 'sf probe 0; sf read 0x80007fc0 0x50000 0x200000; bootm 0x80007fc0'
setenv osmem 28M
setenv totalmem 64M
saveenv
reset
```

Leave the camera powered for the first two minutes: it writes its settings then, and may restart once by itself. Open its address in a browser over the Ethernet cable to accept the licence and set the password ([first boot](first-boot.md)).

### Wi-Fi setup

Enter the network on the web interface's network page, or on the camera:

```
fw_setenv wlanssid "MySSID"
fw_setenv wlanpass "password"
reboot
```

The driver profile, `atbm603x-xm535d1-x6e-weq`, is already set by the image. The network is kept in the U-Boot environment, so a factory reset (`firstboot`) keeps it.

### Updating

Run `sysupgrade -k -r` on the camera, or update from the web interface. Both keep the settings. An update from the web interface was tested.

The profile's settings are applied on the first boot only, so an update doesn't change a camera that is already set up.

## Streams

Each lens has its own Full HD stream and its own snapshot:

| Lens | RTSP | Snapshot |
|---|---|---|
| Fixed (`0x30`) | `rtsp://root:PASSWORD@CAMERA/camera=1&stream=0` | `http://CAMERA/image.jpg?camera=1` |
| Moving (`0x32`) | `rtsp://root:PASSWORD@CAMERA/camera=2&stream=0` | `http://CAMERA/image.jpg?camera=2` |

- **Keep both on H.265.** H.264 at 1080p takes about 8 MB of video memory a stream and H.265 about 3.8 MB, so two H.264 streams don't fit.
- **Leave the substream (`video1`) and the combined picture (`lenses.combined`) off.** There is no memory for them beside two Full HD streams: turning them on cost camera 0 its video and stopped all snapshots.
- **About three live viewers at once.** An open web page counts as one, and so does each RTSP stream. The next one is refused until another closes.

### One stacked picture instead

As on the stock firmware, both lenses can go into one 1920x2160 stream, one above the other. In **Board layout** (`isp.layout`), replace the two `stream` parts at the end:

| Layout | Ends with |
|---|---|
| Two lenses (default) | `stream 1920x1080 sensors=0;stream 1920x1080 sensors=1` |
| Stacked | `stream 1920x1080 sensors=0,1` |
| Stacked, with a 640x720 substream | `stream 1920x1080 sensors=0,1;stream 640x360 sensors=0,1`, and `video1` enabled with H.265 |

The separate streams of each lens are gone in the stacked layouts. Snapshots, and the substream, need the smaller buffers of [OpenIPC/openxiongmai#179](https://github.com/OpenIPC/openxiongmai/pull/179), merged on 30 December 2026. In a 30-minute test with them, the stacked picture, the substream and snapshots ran together at `mem=28M`.

## Memory

The 64 MB are split by `mem=`: Linux gets that much, and video gets the rest. 28M is the tested value for two Full HD lenses, with about 1.2 MB of video memory free. At 29M almost nothing was left, and at 22M Linux ran out of memory (in a test started from RAM).

To check a running camera:

```
cat /proc/cmdline
tail -1 /proc/umap/mmz
```

To set it on a camera that has another value:

```
fw_setenv osmem 28M
fw_setenv bootargs "$(fw_printenv -n bootargs | sed 's/mem=[0-9]*M/mem=28M/')"
reboot
```

## Picture orientation

With the camera in its normal position, `image.mirror` and `image.flip` off is upright. Mounted upside down, turn both on, and reload the web page so that its arrows follow.

Both lenses are mounted turned, so the profile has `flip=0x66` on each sensor in `isp.layout`. If only one lens is upside down on yours, remove it from that sensor: `0x30` is the fixed lens, `0x32` the moving one.

An image without [OpenIPC/builder#376](https://github.com/OpenIPC/builder/pull/376) sets this differently, and the moving lens comes out upside down. The settings stay after an update, so correct them once by hand:

```
cli -s .image.mirror false
cli -s .image.flip false
cli -s .ptz.tiltInvert false
cli -s .ptz.headPanLeft false
cli -s .isp.layout "chip xm535d1;fps 12;sensor auto bus=0 addr=0x30 x0=1 width=1920 height=1080 flip=0x66;sensor auto bus=0 addr=0x32 x0=1 width=1920 height=1080 phy=1 vi_idx=1 flip=0x66;stream 1920x1080 sensors=0;stream 1920x1080 sensors=1"
reboot
```

## GPIO map

| Function | GPIO | Notes |
|---|---|---|
| Pan motor | 80, 81, 82, 83 | see [Pan / tilt](#pan--tilt) |
| Tilt motor | 87, 86, 85, 84 | in this order |
| IR-cut | 92, 91 | `nightMode.irCutPin1/2`; both lenses switch together |
| Infrared light | 8 | `nightMode.backlightPin` |
| White light | 9 | `nightMode.whiteLightPin` |
| Speaker amplifier | 94 | `audio.speakerPin` |
| Reset button | 95 | pressed = 0 |

## Pan / tilt

The `gpiostep` driver moves the head. The vendor bootloader leaves the motor pins in another mode; images since 29 December 2026 free them at every boot ([OpenIPC/builder#372](https://github.com/OpenIPC/builder/pull/372)).

The head finds its stops once per boot, which takes about 35 s, and then centres. The profile sets:

```yaml
ptz:
  enabled: true
  actuator: gpiostep
  headPanLeft: false
  headPanTravel: 370
  headTiltTravel: 138
  headPanFrame: 92
  headTiltFrame: 52
  headPanDegrees: 260
  headTiltDegrees: 97
  lensFovH: 64.7
  lensFovV: 36.6
  headCalibrate: true
```

- Travel was measured from stop to stop by the movement of the picture: 377 pan and 145 tilt steps, less about 7 steps of gear slack each.
- The degrees and the field of view are worked out from the steps, so they are approximate.
- `headPanLeft: false`: the pan motor's forward direction turns the head right.

## Day / night

The camera judges by the picture; no light sensor is set up on this board:

```yaml
nightMode:
  lightMonitor: true
  switchBy: picture
  whiteLight: manual
  irCutPin1: 92
  irCutPin2: 91
  backlightPin: 8
  whiteLightPin: 9
```

With `whiteLight: manual`, the web page has a button for the white light. With `auto` it only lights when colour night is on.

Automatic switching was tested in a dark room and back in the light, but with an older `switchBy` value, not yet with `picture`. Colour night is not tested.

## SD card

Cards used by the stock firmware have its own format (`WFS0.4`), which OpenIPC doesn't mount. **Save any recordings with the stock app before you format the card.**

## Credits

The sensor, USB and picture fixes that made this board work are in [OpenIPC/firmware#3376](https://github.com/OpenIPC/firmware/issues/3376), [OpenIPC/firmware#3377](https://github.com/OpenIPC/firmware/issues/3377) and [OpenIPC/openxiongmai](https://github.com/OpenIPC/openxiongmai).
