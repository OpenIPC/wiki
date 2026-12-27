# OpenIPC Wiki
[Table of Content](../README.md)

For XM vendor boards with XM510 SoC ONLY!!!
-------------------------------------------

> For a guide with every command filled in for your camera, open your SoC's page on
> [openipc.org](https://openipc.org/supported-hardware/). This page keeps the vendor
> U-Boot and does the same by hand. It installs the current
> [NOR split layout](nor-split-layout.md): one `firmware.bin.<soc>` in place of the
> separate kernel and root filesystem of older guides.

### Initial device firmware update

```
setenv bootargs 'mem=18M console=ttyAMA0,115200 panic=20 rootfstype=squashfs init=/init mtdparts=xm_sfc:256k(boot),64k(env),-(firmware)'
setenv bootcmd 'sf probe 0; sf read 0x80007fc0 0x50000 0x200000; bootm 0x80007fc0'
saveenv

setenv soc xm510                 # Your SoC. xm510.
setenv osmem 18M                 # 18M for xm510.
setenv totalmem 32M              # 32M for xm510.
setenv ipaddr 192.168.1.10       # Your camera IP address.
setenv serverip 192.168.1.254    # Your TFTP server IP address.
saveenv
```

Extract `firmware.bin.<soc>` from `openipc.<soc>-nor-lite-split.tgz`, in the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest), into the
root of your TFTP server. Then download it to the camera's memory:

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

### Follow-up quick updates

On the camera, run `sysupgrade -k -r`, or update from the web interface. Both keep your
settings. Writing `firmware.bin` from U-Boot again, as above, erases them.

### Notes

The install erases the rest of the flash, so there is no settings partition to format
afterwards. A freshly installed camera has no password: see
[Factory reset and the unclaimed camera](first-boot.md).

### Known issues
