# OpenIPC Wiki
[Table of Content](../README.md)

For XM vendor boards with XM530/XM550 SoC ONLY !!!
--------------------------------------------------

> For a guide with every command filled in for your camera, open your SoC's page on
> [openipc.org](https://openipc.org/supported-hardware/). This page keeps the vendor
> U-Boot and does the same by hand. It installs the current
> [NOR split layout](nor-split-layout.md): one `firmware.bin.<soc>` in place of the
> separate kernel and root filesystem of older guides.

### Initial device firmware update

On an XM550, change two values before you run the commands: `mem=35M` to `mem=96M` in the first line, and `osmem 35M` to `osmem 96M`. Both are saved by the `saveenv` that follows them.

```
setenv bootargs 'mem=35M console=ttyAMA0,115200 panic=20 rootfstype=squashfs init=/init mtdparts=xm_sfc:256k(boot),64k(env),-(firmware)'
setenv bootcmd 'sf probe 0; sf read 0x80007fc0 0x50000 0x200000; bootm 0x80007fc0'
saveenv

setenv soc xm530                 # Your SoC. xm530 for both xm530 and xm550.
setenv osmem 35M                 # 35M for xm530, 96M for xm550: the same as mem= in bootargs.
setenv totalmem 64M              # 64M for xm530, 128M for xm550.
setenv ipaddr 192.168.1.10       # Your camera IP address.
setenv serverip 192.168.1.254    # Your TFTP server IP address.
saveenv
```

Extract `firmware.bin.<soc>` from `openipc.<soc>-nor-lite-split.tgz`, in the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest), into the
root of your TFTP server. For an XM550, use the `xm530` package. Then download it to the camera's memory:

```
mw.b 0x80007fc0 ff 1000000
tftp 0x80007fc0 firmware.bin.${soc}
```

If the bootloader has no `tftp` command, use `tftpboot` in its place. Go on only if the
download ended with `Bytes transferred = ...`. Write it to the flash, one line at a time;
on a 16 MB flash use `0xfb0000` in place of `0x7b0000`:

```
sf probe 0
sf erase 0x50000 0x7b0000
sf write 0x80007fc0 0x50000 ${filesize}
reset
```

#### How memory is split

`mem=` in `bootargs` is the memory Linux gets. The rest of `totalmem` is the media memory zone (MMZ), where the video drivers and the camera application keep their frame and stream buffers. Linux cannot use that memory, even when the zone is mostly empty. `/proc/umap/mmz` lists what is allocated in the zone and shows the free space on its last line.

On an XM550 with an IMX335 at 1080p, `/proc/umap/mmz` shows at most 28.4 MB used with the H.264 main stream plus snapshots, and 19–22 MB with H.265. `mem=96M` leaves a 32 MB zone, which gives Linux 32 MB more than `mem=64M`. If you raise resolutions or add streams, check the free space in `/proc/umap/mmz` first.

To change the split on an XM550 that is already running OpenIPC (not on an XM530: it has 64 MB in all, and 35M is its value):

```
fw_setenv osmem 96M
fw_setenv bootargs $(fw_printenv -n bootargs | sed 's/mem=[0-9]*M/mem=96M/')
reboot
```

### Follow-up quick updates

On the camera, run `sysupgrade -k -r`, or update from the web interface. Both keep your
settings. Writing `firmware.bin` from U-Boot again, as above, erases them.

### Notes

The install erases the rest of the flash, so there is no settings partition to format
afterwards. A freshly installed camera has no password: see
[Factory reset and the unclaimed camera](first-boot.md).

### Known issues


### Backup device (no tftpput)

open the serial console with a logfile
Note: dumping via Serial takes long

```
sf probe 0
sf read 0x81000000 0x0 0x800000
md.b 0x81000000 0x800000
```

use `cut -b 11-57 | xxd -r -p` to reconstruct the binary from `md.b` output

