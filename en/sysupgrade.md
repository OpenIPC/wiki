# OpenIPC Wiki
[Table of Content](../README.md)

Upgrading firmware
------------------
Once the initial installation of the OpenIPC software for your camera is complete it is possible to upgrade it either via the web interface or manually via a terminal window.

This article is about how to manually perform an update using a terminal window using the sysupgrade command.

_Note: By default, sysupgrade will reboot the camera to complete the update. If you don't wish to do that then use the -x option (see sysupgrade --help for all options)_.

### Upgrading from the GitHub latest release.
`sysupgrade -k -r` downloads the latest software for your camera model from the github sources and flashes both the kernel and the rootfs.

Run it with **no options at all** and it does nothing: it prints the camera's vendor, SoC, model and versions, then tells you to look at `--help`. Very old firmware upgraded on a bare `sysupgrade`; current firmware does not, and nothing is downloaded or written to flash unless you pass one of `-k`, `-r`, `--url`, `--channel`, `--build` or `--archive`.

`-n` is the exception: on its own it writes no firmware. All it does is erase the overlay partition, which is what `firstboot` and the WebUI's Reset firmware button do. See [Factory reset and the unclaimed camera](first-boot.md). Added to an upgrade (`-r -n`, `-k -r -n`), it upgrades as usual and the new firmware starts with an empty overlay.

There are other options available so you can use a local copy of the Linux kernel (uImage) and camera software (rootfs.squashfs).

__ATTENTION! Upgrading firmware can lead to "bricking" your camera. Make sure you are prepared both morally and skill wise. Have your rescue SD card and/or UART adapter ready. Be prepared to de-solder and reprogram flash chip as the last resort. Do not upgrade production cameras unless you really have to!__

On NOR flash: on GK7205V200, GK7205V300, GK7202V300 and GK7605V100 with the
OpenIPC `u-boot-<soc>-nor.bin` bootloader, on Hi3516CV300 and Hi3516EV100 (with
that bootloader or the older OpenIPC U-Boot 2010.06, which boots the split image
as well), on Hi3516EV200, Hi3518EV300 and Hi3516DV200, on Hi3516EV300 lite and
ultimate (neo keeps fixed slots), on
GK7205V500, GK7205V510 and GK7205V530, on GK7201V200, on Hi3516CV200 and
Hi3518EV200, on Hi3516CV500, Hi3516DV300 and Hi3516AV300, on Hi3536DV100, on
Hi3516AV100 and Hi3516DV100, on Hi3519V101 and Hi3516AV200, on Hi3536CV100,
on GK7206V12A, on Hi3516CV100, Hi3518CV100 and Hi3518EV100, on Hi3520DV200,
on GK7102 and GK7102S, on Hi3516CV610, Hi3516CV608 and Hi3519DV500, and on
the Ingenic T10, T20, T21, T23, T30, T31, T40 and T41,
`sysupgrade -k -r` installs the
[NOR split layout](nor-split-layout.md) from `openipc.<soc>-nor-<variant>-split.tgz`
and carries your settings across (Hi3516CV610 and Hi3516CV608 share one package,
`openipc.hi3516cv6xx-nor-<variant>-split.tgz`; the GK7205V500 family shares
`openipc.gk7205v500-nor-<variant>-split.tgz`). The offsets in *From U-Boot* below
are for the fixed-slot layout. NAND cameras upgrade from the NAND package
instead, as in [NAND flash layouts](nand-rootfs-layouts.md).

If a split upgrade between 2026-10-21 and 10-24 brought a camera back on
defaults, that was a `sysupgrade` bug of those days, fixed in 1.0.77; see
[Upgrades and your settings](nor-split-layout.md#upgrades-and-your-settings).

### Firmware from before the split layout
Since 2026-11-21 (OpenIPC/firmware#2919) a board on the split layout publishes
only `openipc.<soc>-nor-<variant>-split.tgz`. The plain
`openipc.<soc>-nor-<variant>.tgz` that older firmware asks for is no longer on
the release and answers 404, and a `sysupgrade` from before 2026-10-17
(OpenIPC/firmware#2617) does not know the `-split` name. On such a camera:

- `sysupgrade -k -r -z` stops with `gzip: invalid magic` and
  `Cannot retrieve .../openipc.<soc>-nor-<variant>.tgz Aborting.`: it
  downloaded the 404 page.
- The WebUI's firmware page from before 2026-07-21 shows
  **- no access to GitHub -** and no install button, although the camera
  reaches GitHub: the page looks for the plain package, which is gone. That
  page cannot upgrade the camera; use a shell, as below.
- `sysupgrade --archive=` with a `-split.tgz` fails, because the installed
  `sysupgrade` looks for `uImage` and `rootfs.squashfs` in it.

None of these writes anything to the flash.

From SSH or the serial console, run `sysupgrade -k -r` **without `-z`**. Before
an online upgrade, `sysupgrade` downloads its newest version from GitHub and
runs that, and the new one finds the `-split` package, moves the camera to the
split layout and carries the settings across:

```
OpenIPC System Updater v1.0.48
...
Checking for sysupgrade update...
A new version is available, trying to activate updated script...
Done. Restarting...

OpenIPC System Updater v1.0.88
...
Download from https://github.com/OpenIPC/firmware/releases/download/latest/openipc.t31-nor-ultimate-split.tgz
```

The SSH session ends at `Handing PID 1 over to the RAM root.` That is the
flash starting, not a failure: the camera reboots by itself when it is done.
On a T31 with the ultimate image the kernel then reports the split layout:

```
jz_sfc: split NOR layout, kernel 0x50000-0x210000, rootfs 0x210000-0x960000, rootfs_data from 0x960000
```

`--archive=` never updates `sysupgrade` first. To install a downloaded
`-split.tgz` on such a camera, put the current
[`sysupgrade`](https://raw.githubusercontent.com/OpenIPC/firmware/master/general/overlay/usr/sbin/sysupgrade)
in `/tmp` beside the package (with `curl` on the camera, or downloaded on a
computer and copied with `scp -O`) and run that one:

```bash
chmod +x /tmp/sysupgrade
/tmp/sysupgrade --archive=/tmp/openipc.<soc>-nor-<variant>-split.tgz
```

### Using sysupgrade
`sysupgrade -k -r` gives you the latest release for your camera, as described above; if you wish to revert to a previous image, or load your own updates, then use any of the options described below. 

Remember once you are ready to run sysupgrade you must use the syntax </br></br>
`sysupgrade --kernel=/tmp/uImage.${soc} --rootfs=/tmp/rootfs.squashfs.${soc} -z` </br></br>where '${soc}' is your camera specific soc e.g. gk7205v300 
naming the local files explicitly; use `-k -r` instead to fetch the latest release from Github.

On a board on the split layout (the list above) the package holds one
`firmware.bin.<soc>` instead of `uImage` and `rootfs.squashfs`. Copy the `.tgz`
itself to the camera, by any of the ways below, and install it with
`sysupgrade --archive=/tmp/openipc.<soc>-nor-<variant>-split.tgz` (or its path
on the SD card). The `--kernel=` and `--rootfs=` commands and the U-Boot offsets
below are for fixed-slot packages; to write `firmware.bin` from U-Boot, see
[Writing the image from U-Boot](nor-split-layout.md#writing-the-image-from-u-boot).

### From Home Assistant

With Majestic's MQTT support, Home Assistant shows each camera's build and the newest
one published for it, and can install a build, one camera at a time. See
[Firmware updates](majestic-mqtt.md#firmware-updates).

### Using a TFTP server
#### On your host machine:
If you haven't already got a TFTP server running on your host machine then take a look at the Wiki article [Set up a TFTP server](installation-tftpd.md).

If you don't already have the uImage and rootfs.squashfs images for your camera then go to <https://github.com/OpenIPC/firmware/releases/tag/latest> and download the latest firmware bundle for your SoC and extract the content of the bundle into the root directory of your TFTP server.

```bash
tar xvf <firmware.tgz>
```

If you have built your own versions using a copy of the [firmware repository](https://github.com/OpenIPC/firmware) then your uImage and rootsfs.squashfs images will be in your _output/images_ folder. Copy these to the root of your tftp server.

#### On the camera:
You can either update the images from a Linux terminal session or from the U-Boot prompt, if you have a UART serial connection and interrupted Linux loading.

Check that your camera environment variable for the TFTP server is correct by looking for the _serverip_ entry when listing them with _fw_printenv_.

If it needs updating use _fw_setenv serverip <your.tftp.ip.address>_ command.

##### From Linux
```bash
soc=$(fw_printenv -n soc)
serverip=$(fw_printenv -n serverip)
cd /tmp
busybox tftp -r rootfs.squashfs.${soc} -g ${serverip}
busybox tftp -r uImage.${soc} -g ${serverip}
sysupgrade --kernel=/tmp/uImage.${soc} --rootfs=/tmp/rootfs.squashfs.${soc} -z
```

##### From U-Boot

for 8MB image

```bash
tftp ${baseaddr} uImage.${soc}
sf probe 0; sf erase 0x50000 0x200000; sf write ${baseaddr} 0x50000 ${filesize}

tftp ${baseaddr} rootfs.squashfs.${soc}
sf probe 0; sf erase 0x250000 0x500000; sf write ${baseaddr} 0x250000 ${filesize}
```

for 16MB image

```bash
tftp ${baseaddr} uImage.${soc}
sf probe 0; sf erase 0x50000 0x200000; sf write ${baseaddr} 0x50000 ${filesize}

tftp ${baseaddr} rootfs.squashfs.${soc}
sf probe 0; sf erase 0x250000 0xA00000; sf write ${baseaddr} 0x250000 ${filesize}
```

Now restart the camera to load the new images.

### Using scp
#### On your host machine:
If you don't already have the uImage and rootfs.squashfs images for your camera then go to <https://github.com/OpenIPC/firmware/releases/tag/latest> and download the latest firmware bundle for your SoC and extract the contents.

```bash
tar xvf <firmware.tgz>
```

If you have built your own versions using a copy of the [firmware repository](https://github.com/OpenIPC/firmware) then your uImage and rootsfs.squashfs images will be in your _output/images_ folder.

Now copy these to the camera using scp.

```bash
scp uImage* rootfs* root@<yourcameraip>:/tmp/
```

**Note:** If you get an error that '/usr/libexec/sftp-server could not be found' it is because in later versions of scp sftp is now used behind the scenes and this is not built into the busybox implementation currently. To force scp to use the legacy behaviour use the -O option so 
```bash
scp -O uImage* rootfs* root@<yourcameraip>:/tmp/
```

#### On the camera:
Now create a terminal session with the camera e.g. ssh root@192.168.1.10 and run the sysupgrade command pointing at your new images in /tmp.

```bash
soc=$(fw_printenv -n soc)
sysupgrade --kernel=/tmp/uImage.${soc} --rootfs=/tmp/rootfs.squashfs.${soc} -z
```

### Upgrading from an SD card
#### On your host machine
If you don't already have the uImage and rootfs.squashfs images for your camera then go to <https://github.com/OpenIPC/firmware/releases/tag/latest> and download the latest firmware bundle for your SoC and extract the contents

If you have built your own versions using a copy of the [firmware repository](https://github.com/OpenIPC/firmware) then your uImage and rootsfs.squashfs images will be in your _output/images_ folder.

Insert an SD card into your host machine and copy the uImage and squashfs files to the card e.g.

```bash
cp uImage* rootfs* /media/<username>/<card-id>/
```

#### On your camera
Insert the SD card into your camera.

Create a terminal session and run the following

```bash
soc=$(fw_printenv -n soc)
sysupgrade --kernel=/mnt/mmcblk0p1/uImage.${soc} --rootfs=/mnt/mmcblk0p1/rootfs.squashfs.${soc} --force_ver -z
```

#### SD Card: Alternatively, from U-Boot

for 8MB image

```bash
mw.b ${baseaddr} 0xff 0x200000
fatload mmc 0:1 ${baseaddr} uImage.${soc}
sf probe 0; sf erase 0x50000 0x200000; sf write ${baseaddr} 0x50000 ${filesize}

mw.b ${baseaddr} 0xff 0x500000
fatload mmc 0:1 ${baseaddr} rootfs.squashfs.${soc}
sf probe 0; sf erase 0x250000 0x500000; sf write ${baseaddr} 0x250000 ${filesize}
```

for 16MB image

```bash
mw.b ${baseaddr} 0xff 0x300000
fatload mmc 0:1 ${baseaddr} uImage.${soc}
sf probe 0; sf erase 0x50000 0x300000; sf write ${baseaddr} 0x50000 ${filesize}

mw.b ${baseaddr} 0xff 0x500000
fatload mmc 0:1 ${baseaddr} rootfs.squashfs.${soc}
sf probe 0; sf erase 0x350000 0xa00000; sf write ${baseaddr} 0x350000 ${filesize}
```

### Flashing U-Boot via ymodem

Clean 320K of RAM and load bootloader file into it:

```bash
mw.b ${baseaddr} 0xff 0x50000
loady
```

> _(press "Ctrl-a" followed by ":", then type)_

```bash
exec !! sz --ymodem u-boot.bin
```

After the file if uploaded, write it into ROM:

```bash
sf probe 0
sf erase 0x0 0x50000
sf write ${baseaddr} 0x0 ${filesize}
```

### Troubleshooting

If you got this error:

```console
losetup: /tmp/rootfs.squashfs.${soc}: No such file or directory
Rootfs: Unable to get hostname, execution was interrupted...
```

then try to update only kernel first:
`sysupgrade -k`

If it doesn't help, use `--force` option:
`sysupgrade -r --force`

If sysupgrade stops with `Certificate verification failed`, the camera's clock is usually the cause: a certificate is only valid between two dates, and a camera without a real-time clock boots at its build date until NTP reaches it. sysupgrade syncs the time first and, when NTP is blocked, takes the date from a plain HTTP response instead, so this normally fixes itself; if it does not, set the clock (`ntpd -Nnq`, or `date -s`) and retry. A private update server with a self-signed certificate needs `--insecure`, which turns certificate verification off for that one run and should never be needed for OpenIPC's own servers.

If you caught a glitch, retrieve the most recent version of the utility:

```bash
curl -L -o /usr/sbin/sysupgrade "https://raw.githubusercontent.com/OpenIPC/firmware/master/general/overlay/usr/sbin/sysupgrade"
```
