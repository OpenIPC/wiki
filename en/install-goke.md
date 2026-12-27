# OpenIPC Wiki
[Table of Content](../README.md)

For XM boards with SoC GK7202V300, GK7205V200, GK7205V300 ONLY!!!
-----------------------------------------------------------------

> For a guide with every command filled in for your camera, open your SoC's page on
> [openipc.org](https://openipc.org/supported-hardware/). This page keeps the vendor
> U-Boot and does the same by hand. It installs the current
> [NOR split layout](nor-split-layout.md): one `firmware.bin.<soc>` in place of the
> separate kernel and root filesystem of older guides.

### Supported sensors

Please look up your sensor in [the list of supported devices][1].

### Initial device firmware updates

```
setenv bootargs 'mem=${osmem:-32M} console=ttyAMA0,115200 panic=20 rootfstype=squashfs init=/init mtdparts=sfc:256k(boot),64k(env),-(firmware)'
setenv bootcmd 'setenv setargs setenv bootargs ${bootargs}; run setargs; sf probe 0; sf read 0x42000000 0x50000 0x200000; bootm 0x42000000'
saveenv

setenv soc gk7xxxxxxx            # Set your SoC. gk7202v300, gk7205v200, or gk7205v300.
setenv osmem 32M
setenv totalmem 64M              # 64M for gk7202v300, gk7205v200, 128M for gk7205v300.
setenv ipaddr 192.168.1.10
setenv serverip 192.168.1.254    # Your TFTP server IP address.
saveenv
```

Extract `firmware.bin.<soc>` from `openipc.<soc>-nor-lite-split.tgz`, in the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest), into the
root of your TFTP server. Then download it to the camera's memory:

```
mw.b 0x42000000 ff 1000000
tftp 0x42000000 firmware.bin.${soc}
```

If the bootloader has no `tftp` command, use `tftpboot` in its place. Go on only if the
download ended with `Bytes transferred = ...`. Write it to the flash, one line at a time;
on a 16 MB flash use `0xfb0000` in place of `0x7b0000`:

```
sf probe 0
sf erase 0x50000 0x7b0000
sf write 0x42000000 0x50000 ${filesize}
reset
```

### Follow-up quick updates

On the camera, run `sysupgrade -k -r`, or update from the web interface. Both keep your
settings. Writing `firmware.bin` from U-Boot again, as above, erases them.

### A trick for GK7205V300+IMX335 users

```
echo -e "!/bin/sh\n\ndevmem 0x120100f0 32 0x19\n" >/etc/init.d/S96trick
chmod +x /etc/init.d/S96trick
```

Alternative way [here](https://github.com/OpenIPC/firmware/pull/117/files)

### Danger zone

You always have an option to update the bootloader. However, you need to
understand what you do.

NB! Replace bootloader filename with the one matching your SoC.
Full list is [here](https://github.com/OpenIPC/firmware/releases/tag/latest).

```
mw.b 0x42000000 ff 1000000
tftp 0x42000000 u-boot-gk7xxxxxxxx-nor.bin
sf probe 0
sf erase 0x0 0x50000
sf write 0x42000000 0x0 ${filesize}
reset
```

[1]: guide-supported-devices.md
