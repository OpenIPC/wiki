# OpenIPC Wiki
[Table of Content](../README.md)

Upgrading firmware
------------------
Once the initial installation of the OpenIPC software for your camera is complete it is possible to upgrade it either via the web interface or manually via a terminal window.

This article is about how to manually perform an update using a terminal window using the sysupgrade command.

_Note: By default, sysupgrade will reboot the camera to complete the update. If you don't wish to do that then use the -x option (see sysupgrade --help for all options)_.

### Upgrading from the GitHub latest release.
`sysupgrade -k -r` downloads the latest software for your camera model from the github sources and flashes both the kernel and the rootfs. Your settings are kept.

Run it with **no options at all** and it does nothing: it prints the camera's vendor, SoC, model and versions, then tells you to look at `--help`. Very old firmware upgraded on a bare `sysupgrade`; current firmware does not, and nothing is downloaded or written to flash unless you pass one of `-k`, `-r`, `--url`, `--channel`, `--build` or `--archive`.

`-n` is the exception: on its own it writes no firmware. All it does is erase the overlay partition, which is what `firstboot` and the WebUI's Reset firmware button do. See [Factory reset and the unclaimed camera](first-boot.md). Added to an upgrade (`-r -n`, `-k -r -n`), it upgrades as usual and the new firmware starts with an empty overlay.

You can also install a firmware package from a local file, see [Installing a local package](#installing-a-local-package).

__ATTENTION! Upgrading firmware can lead to "bricking" your camera. Make sure you are prepared both morally and skill wise. Have your rescue SD card and/or UART adapter ready. Be prepared to de-solder and reprogram flash chip as the last resort. Do not upgrade production cameras unless you really have to!__

On NOR flash the firmware is one image, `firmware.bin.<soc>`, in the package
`openipc.<soc>-nor-<variant>-split.tgz` (see [NOR split layout](nor-split-layout.md)).
`sysupgrade -k -r` picks the package for your camera, moves a camera that still has
the old separate kernel and rootfs slots to this layout, and carries your settings
across. NAND cameras upgrade from the NAND package instead, as in
[NAND flash layouts](nand-rootfs-layouts.md).

If a split upgrade between 2026-10-21 and 10-24 brought a camera back on
defaults, that was a `sysupgrade` bug of those days, fixed in 1.0.77; see
[Upgrades and your settings](nor-split-layout.md#upgrades-and-your-settings).

### Firmware from before the split layout
Since 2026-11-21 (OpenIPC/firmware#2919) NOR boards publish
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

On such firmware `--archive=` does not update `sysupgrade` first. To install a downloaded
`-split.tgz` on such a camera, put the current
[`sysupgrade`](https://raw.githubusercontent.com/OpenIPC/firmware/master/general/overlay/usr/sbin/sysupgrade)
in `/tmp` beside the package (with `curl` on the camera, or downloaded on a
computer and copied with `scp -O`) and run that one:

```bash
chmod +x /tmp/sysupgrade
/tmp/sysupgrade --archive=/tmp/openipc.<soc>-nor-<variant>-split.tgz
```

### Installing a local package

`sysupgrade -k -r` gives you the latest release for your camera, as described above.
To go to another image, or to install your own build, get the whole package, the
`.tgz` file, onto the camera by any of the ways below and run

```bash
sysupgrade --archive=/tmp/openipc.<soc>-nor-<variant>-split.tgz
```

Do not unpack the package. Add `--force_ver` to install the version the camera
already runs, and `-n` to start with default settings.

The `--kernel=` and `--rootfs=` options take a separate kernel and root filesystem.
Current NOR packages do not have them, and a camera on the split layout refuses
them: `This camera runs the split NOR layout and upgrades from firmware.bin`.

If the camera is short of memory, a package in `/tmp` may not leave enough to unpack
it. Use `sysupgrade -k -r`, or put the package on an SD card.

### From Home Assistant

With Majestic's MQTT support, Home Assistant shows each camera's build and the newest
one published for it, and can install a build, one camera at a time. See
[Firmware updates](majestic-mqtt.md#firmware-updates).

### Using a TFTP server
#### On your host machine:
If you haven't already got a TFTP server running on your host machine then take a look at the Wiki article [Set up a TFTP server](installation-tftpd.md).

Download the package for your SoC, `openipc.<soc>-nor-<variant>-split.tgz`, from <https://github.com/OpenIPC/firmware/releases/tag/latest> into the root directory of your TFTP server. To write it from U-Boot, also extract `firmware.bin.<soc>` from it into the same directory:

```bash
tar xvf openipc.<soc>-nor-<variant>-split.tgz
```

If you have built your own version using a copy of the [firmware repository](https://github.com/OpenIPC/firmware) then both files are in your _output/images_ folder.

#### On the camera:
You can either update from a Linux terminal session or from the U-Boot prompt, if you have a UART serial connection and interrupted Linux loading.

Check that your camera environment variable for the TFTP server is correct by looking for the _serverip_ entry when listing them with _fw_printenv_.

If it needs updating use _fw_setenv serverip <your.tftp.ip.address>_ command.

##### From Linux
Put the name of your package in the first line:

```bash
package=openipc.gk7205v300-nor-lite-split.tgz
cd /tmp
busybox tftp -r ${package} -g $(fw_printenv -n serverip)
sysupgrade --archive=/tmp/${package}
```

##### From U-Boot

This **erases your settings**. On a camera that still boots, use Linux instead.

With the OpenIPC U-Boot, one command downloads `firmware.bin.<soc>` and writes it:

```bash
run fwupd
reset
```

With another U-Boot, write the image by hand, as in
[Writing the image from U-Boot](nor-split-layout.md#writing-the-image-from-u-boot).

### Using scp
#### On your host machine:
Download the package for your SoC, `openipc.<soc>-nor-<variant>-split.tgz`, from <https://github.com/OpenIPC/firmware/releases/tag/latest>. If you have built your own version, the package is in your _output/images_ folder.

Now copy it to the camera using scp.

```bash
scp -O openipc.<soc>-nor-<variant>-split.tgz root@<yourcameraip>:/tmp/
```

**Note:** without `-O`, later versions of scp use sftp behind the scenes and stop with the error that '/usr/libexec/sftp-server could not be found', because the camera has no sftp server.

#### On the camera:
Now create a terminal session with the camera e.g. ssh root@192.168.1.10 and run the sysupgrade command pointing at the package in /tmp.

```bash
sysupgrade --archive=/tmp/openipc.<soc>-nor-<variant>-split.tgz
```

### Upgrading from an SD card
#### On your host machine
Download the package for your SoC, `openipc.<soc>-nor-<variant>-split.tgz`, from <https://github.com/OpenIPC/firmware/releases/tag/latest>, or take the one you built from your _output/images_ folder, and copy it to the card:

```bash
cp openipc.<soc>-nor-<variant>-split.tgz /media/<username>/<card-id>/
```

#### On your camera
Insert the SD card into your camera.

Create a terminal session and run the following

```bash
cd /tmp
sysupgrade --archive=/mnt/mmcblk0p1/openipc.<soc>-nor-<variant>-split.tgz
```

#### SD Card: Alternatively, from U-Boot

This **erases your settings**. Copy `firmware.bin.<soc>` from the package to the card, and run in the OpenIPC U-Boot:

```bash
run srcmmc
run fwupd
reset
```

In another U-Boot that has `fatload`, load the file from the card and write it by hand. These are the values for an 8 MB flash; on 16 MB use `0xfb0000` in place of `0x7b0000`. For the few SoCs whose firmware does not start at `0x50000`, see [Where the firmware starts](nor-split-layout.md#where-the-firmware-starts).

```bash
fatload mmc 0:1 ${baseaddr} firmware.bin.${soc}
sf probe 0
sf erase 0x50000 0x7b0000
sf write ${baseaddr} 0x50000 ${filesize}
reset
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

then the installed `sysupgrade` is from before the split layout, and the package has no `rootfs.squashfs` in it. Follow [Firmware from before the split layout](#firmware-from-before-the-split-layout).

If sysupgrade stops with `Certificate verification failed`, the camera's clock is usually the cause: a certificate is only valid between two dates, and a camera without a real-time clock boots at its build date until NTP reaches it. sysupgrade syncs the time first and, when NTP is blocked, takes the date from a plain HTTP response instead, so this normally fixes itself; if it does not, set the clock (`ntpd -Nnq`, or `date -s`) and retry. A private update server with a self-signed certificate needs `--insecure`, which turns certificate verification off for that one run and should never be needed for OpenIPC's own servers.

If you caught a glitch, retrieve the most recent version of the utility:

```bash
curl -L -o /usr/sbin/sysupgrade "https://raw.githubusercontent.com/OpenIPC/firmware/master/general/overlay/usr/sbin/sysupgrade"
```
