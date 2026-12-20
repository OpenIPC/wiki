# OpenIPC Wiki
[Table of Content](../README.md)

## ASECAM "8MP 4K" PoE turret – Vatilon H80 / P22H (Hi3516CV613, GC4653, 8 MB NOR)

Sold as ASECAM 8MP / 4K PoE camera ([AliExpress 1005004210196385](https://aliexpress.com/item/1005004210196385.html), 8MP PoE variant, bought late 2026). The ODM is Vatilon, as with the [PB1](device-asecam-vatilon-pb1.md), but this board is HiSilicon, not Fullhan.

| | |
| :--- | :--- |
| SoC | Hi3516CV613 (`ipctool`), cv610 family. Stock SDK and OTA path say `hi3516cv610`, and the vendor driver script is `load3516cv610_20s` |
| RAM | 128 MB DDR3 (in package) |
| Sensor | GalaxyCore GC4653 (chip ID 0x4653 at I²C 0x52, per the stock `sensor.conf`), 2560×1440, max 30 fps, MIPI 2-lane on port 1 (lanes 1, 3) |
| Flash | 8 MB NOR |
| Ethernet | 100 Mbit/s, MAC OUI `E8:B7:23` (Vatilon) |
| Stock firmware | ONVIF: Manufacturer `Vatilon`, Model `H80`, FirmwareVersion `V1.16.39-20250721`; `/usr/app/product`: `product=P22H` |
| Stock U-Boot | 2022.07, `bootdelay=1`, env at 0x2F000 (4 KB) |

"8MP" is marketing: the main stream is 3840×2160 @ 20 fps, upscaled from the sensor's 2560×1440.

### Stock firmware

- Static IP 192.168.1.10, gateway 192.168.1.1. Answers XM's NetIP device search on UDP 34569, but is not an XM board (no `Version` field, the coupler does not apply).
- Root shell: telnet port **2360**, user `root`, password from the table in [install-fullhan.md](install-fullhan.md) (row V1.16.39-20250721).
- RTSP without authentication: `rtsp://192.168.1.10:554/stream1` (main), `/stream0` (sub).
- Busybox has no `nc`, `dd`, `tftp`, `wget` or flash tools. `/usr/app/run.sh` reboots the camera when `/tmp/ipcam` exits, unless `/tmp/upgrade.flag` exists.
- The stock watchdog (30 s) has to be fed the way the stock app feeds it, not with the standard `WDIOC_KEEPALIVE`; the helper below does that.

### Backup over the network

The stock `thttpd` can serve a copy of each partition from RAM. Keep `/proc/mtd` with the dump: the data alone doesn't record where the partitions start and end (see [backup-stock-firmware.md](backup-stock-firmware.md)).

```
mkdir -p /tmp/dl; chmod 755 /tmp/dl
/tmp/thttpd -d /tmp/dl -p 8081 -nos &
cat /proc/mtd > /tmp/dl/proc_mtd.txt; chmod 644 /tmp/dl/proc_mtd.txt
cat /dev/mtd0ro > /tmp/dl/mtd0.bin; chmod 644 /tmp/dl/mtd0.bin; md5sum /tmp/dl/mtd0.bin
# on the PC: curl -O http://192.168.1.10:8081/proc_mtd.txt
#            curl -O http://192.168.1.10:8081/mtd0.bin, compare md5, then rm /tmp/dl/mtd0.bin on the camera
# repeat for every partition in /proc/mtd, in that order (one at a time: ~14 MB RAM free)
```

On the PC: `cat mtd0.bin mtd1.bin mtd2.bin mtd3.bin mtd4.bin > stock-full.bin` and check that it is exactly 8388608 bytes before going on. Stock V1.16.39 has `uboot` 192K, `kernel` 2560K, `appfs` 4992K, `config` 384K, `data` 64K.

### Installing without UART

Tested on one unit. **Do not** write only OpenIPC's `firmware.bin` with the stock U-Boot in place: it has no ATAG support and cannot boot OpenIPC's legacy uImage. Replace U-Boot as part of the same write.

1. Take the backup above.
2. The stock shell has no way to receive a file, so a small static ARMv7 helper is needed. It has to receive a TCP stream into a file, feed the stock watchdog, and erase/write/verify `/dev/mtdN` per 64 KB block. Type it in with `printf` octal escapes (≈ 40 KB took 24 s). Helpers used for this page (helper source, telnet/push/dump script, image builder): https://gist.github.com/frutschlori/df67c316ab7a80365e5350ce7a64b2ce
3. Build an 8 MB image:
   - `0x000000` `u-boot-hi3516cv610-20s-nor.bin` (see [nor-split-layout.md](nor-split-layout.md) for the file per DDR variant; same DDR config as the stock U-Boot: `Hi3516CV610-DMEB_4L_DDR3_2133M_128MB_16bit-A7_950M_QFN`), padded with 0xFF to 0x40000
   - `0x040000` U-Boot env, 64 KB, CRC32, not redundant: the compiled-in default env of that U-Boot plus `ethaddr=<the camera's MAC>`, `sensor=gc4653`, `totalmem=128M`, `socmodel=20s`
   - `0x050000` `firmware.bin.hi3516cv6xx` from `openipc.hi3516cv6xx-nor-lite-split.tgz`
   - `0x700000`…end: 0xFF
4. Check that the boot partition is writable **before anything is written**: `cat /sys/class/mtd/mtd0/flags` must have bit `0x400` (`MTD_WRITEABLE`) set; stop otherwise. On our unit (stock V1.16.39) the U-Boot partition could be written from the stock shell; its flags were not read at the time. The helper in the gist checks this itself before the first write, also on `--dry-run`.
5. On the camera: `touch /tmp/upgrade.flag`, kill `ipcam` and `thttpd`, start the watchdog feeder, receive the image into `/tmp`, check its md5. Write the blocks **from the top down, so U-Boot is written last**, read each one back, then `reboot`. If the write fails inside the U-Boot partition, the camera will not boot; recovery then needs UART and the SoC's boot-ROM serial download (not tried on this board).

Our unit went through an intermediate step (OpenIPC with the stock U-Boot and a FIT-packed kernel), then got the OpenIPC U-Boot. The U-Boot, kernel and rootfs blocks of the one-step image above are byte-identical to what it runs now. `sysupgrade --archive=openipc.hi3516cv6xx-nor-lite-split.tgz` works afterwards.

### After installing

- Until [OpenIPC/firmware#3071](https://github.com/OpenIPC/firmware/issues/3071) is fixed, the GC4653 is not detected and there is no video. The image above already sets `sensor=gc4653` (check with `fw_printenv sensor`); if yours does not, `fw_setenv sensor gc4653` and reboot.
- Majestic Lite streams 2560×1440 at 29.98 fps. `video0.fps` above 30 gives 30 fps.
- Colour: dark, magenta corners and a greenish centre: the `gc4653` profile has no lens-shading table for this lens. See below.
- GPIOs for IR-cut, IR LEDs and light sensor are not mapped yet. UART pads not located (housing not opened).

### Colour: lens shading

Measured on raw frames of white paper over the lens (one unit):
- **Brightness:** the corners get only 36–49 % of the centre's light.
- **Colour:** the corners are within 2–5 % of the centre's colour (R/G, B/G).

So most of the "magenta corners" is brightness falloff, amplified into colour by the processing after it. A table computed from Majestic's JPEGs over-corrects for that reason; calibrate from raw. [lsc-cal](https://gist.github.com/frutschlori/78f188379e14307c16be75a77e79d1f2) grabs raw frames next to a running Majestic, runs the SDK's mesh-shading calibration and applies the table live.

With the table (corner gains 2.6–2.9) the corners on the paper came to 83–115 % of the centre's brightness. The remaining spread matched the uneven light on the paper. To keep a table across Majestic restarts, it has to go into the sensor library (`isp_def->lsc`). The table only fits this lens.
