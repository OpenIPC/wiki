# OpenIPC Wiki
[Table of Content](../README.md)

For Anjoy/Brovotech/Gospell/Uniview boards with SSC335 Soc ONLY!!!
------------------------------------------------------------------

> For a guide with every command filled in for your camera, open your SoC's page on
> [openipc.org](https://openipc.org/supported-hardware/). This page keeps the vendor
> U-Boot and does the same by hand. It installs the current
> [NOR split layout](nor-split-layout.md): one `firmware.bin.<soc>` in place of the
> separate kernel and root filesystem of older guides.

### Initial device firmware update

```
setenv bootargs 'mem=${osmem:-32M} console=ttyS0,115200 panic=20 rootfstype=squashfs init=/init LX_MEM=0x3fe0000 mma_heap=mma_heap_name0,miu=0,sz=0x1C00000 mma_memblock_remove=1 mtdparts=NOR_FLASH:256k(boot),64k(env),-(firmware)'
setenv bootcmd 'setenv setargs setenv bootargs ${bootargs}; run setargs; sf probe 0; sf read 0x21000000 0x50000 0x200000; bootm 0x21000000'
saveenv

setenv soc ssc335                # Your SoC. ssc325, ssc335, or ssc337.
setenv sensor none               # Your sensor. gc2053, imx307, or sc3335.
setenv osmem 32M
setenv totalmem 64M              # 64M for ssc335.
setenv ipaddr 192.168.1.10       # Your camera IP address.
setenv serverip 192.168.1.254    # Your TFTP server IP address.
saveenv
```

Extract `firmware.bin.<soc>` from `openipc.<soc>-nor-lite-split.tgz`, in the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest), into the
root of your TFTP server. Then download it to the camera's memory:

```
mw.b 0x21000000 ff 1000000
tftp 0x21000000 firmware.bin.${soc}
```

If the bootloader has no `tftp` command, use `tftpboot` in its place. Go on only if the
download ended with `Bytes transferred = ...`. Write it to the flash, one line at a time;
on a 16 MB flash use `0xfb0000` in place of `0x7b0000`:

```
sf probe 0
sf erase 0x50000 0x7b0000
sf write 0x21000000 0x50000 ${filesize}
reset
```

### Follow-up quick updates

On the camera, run `sysupgrade -k -r`, or update from the web interface. Both keep your
settings. Writing `firmware.bin` from U-Boot again, as above, erases them.

### Notes

The install erases the rest of the flash, so there is no settings partition to format
afterwards. A freshly installed camera has no password: see
[Factory reset and the unclaimed camera](first-boot.md).


### Other info

#### Human-readable processor names for SigmaStar devices.
The data is obtained from the original firmware.

| Engraving | /sys/class/mstar/msys/CHIP_ID | /sys/devices/soc0/soc_id | /sys/devices/soc0/machine        |
|-----------|-------------------------------|--------------------------|----------------------------------|
| SSC325DE  | not found                     | 239                      | INFINITY6 SSC009B-S01A QFN128    |
|           |                               |                          |                                  |
| SSC335    | 0xF2                          | 242                      | INFINITY6B0 SSC009A-S01A QFN88   |
| SSC337    | 0xF2                          | 242                      | INFINITY6B0 SSC009A-S01A QFN88   |
| SSC337DE  | 0xF2                          | 242                      | INFINITY6B0 SSC009B-S01A QFN128  |
| SSC338Q   | 0xF1                          | 241                      | INFINITY6E SSC012B-S01A          |
