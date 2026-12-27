# OpenIPC Wiki
[Table of Content](../README.md)

For XM boards with Hi35{16Ev200,16Ev300,18Ev300} SoC ONLY!!!
------------------------------------------------------------

Other boards may have different memory layout like HI3518Ev200
uses 0x82000000 instead 0x42000000

> For a guide with every command filled in for your camera, open your SoC's page on
> [openipc.org](https://openipc.org/supported-hardware/). This page keeps the vendor
> U-Boot and does the same by hand. It installs the current
> [NOR split layout](nor-split-layout.md): one `firmware.bin.<soc>` in place of the
> separate kernel and root filesystem of older guides.

### Supported sensors

Please look up your sensor in [the list of supported devices][1].

### Initial device firmware updates

```
setenv bootargs 'mem=${osmem:-32M} console=ttyAMA0,115200 panic=20 rootfstype=squashfs init=/init mtdparts=hi_sfc:256k(boot),64k(env),-(firmware)'
setenv bootcmd 'setenv setargs setenv bootargs ${bootargs}; run setargs; sf probe 0; sf read 0x42000000 0x50000 0x200000; bootm 0x42000000'
saveenv

setenv soc hi351xxxxxxx          # Set your SoC. hi3516ev200, hi3516ev300, or hi3518ev300.
setenv osmem 32M
setenv totalmem 64M              # 64M for hi3516ev200, hi3518ev300, 128M for hi3516ev300.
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

### Executing a command after the first run

For a Hi3516Ev300 board:
```
set_allocator cma
firstboot
```

For a Hi3516Ev200 or Hi3518Ev300 board:
```
set_allocator hisi
firstboot
```

### Danger zone

You always have an option to update the bootloader. However, you need to
understand what you do.

NB! Replace bootloader filename with the one matching your SoC. 
Full list is [here](https://github.com/OpenIPC/firmware/releases/tag/latest).

#### Hi3518EV200: check whether your board is DDR2 or DDR3 first

This SoC ships with either kind of memory and the two bootloaders are not
interchangeable — the DRAM type is fixed in a register table inside the image,
so the wrong one leaves the board with no working memory at all. It flashes
and verifies perfectly and then boots nothing, which looks like a bad flash
and is not one.

Read the memory controller from any working HiSilicon U-Boot prompt — the
vendor's own bootloader will do, you do not need OpenIPC running yet:

```
hisilicon # md.l 0x20111050 1
20111050: 00000016    ....
```

The last hex digit is the DRAM type:

| last digit | memory | bootloader to flash |
|---|---|---|
| `5` | DDR2 | `u-boot-hi3518ev200-nor.bin` |
| `6` | DDR3 | `u-boot-hi3518ev200-ddr3-nor.bin` |

Do not tell the two apart by file size or checksum — the build embeds a
timestamp, so those change between builds of identical sources.

The `-recovery.bin` images are a different thing again: they are built to fit
the boot ROM's SRAM window so they can be uploaded over UART to a board that
will not boot at all. Do not flash them.

Use `${baseaddr}` rather than a literal address. `0x42000000` is only RAM on
SoCs whose DRAM starts at `0x40000000` (Hi3516EV200/EV300, Hi3518EV300,
GK720x). On Hi3516CV200 and Hi3518EV200 DRAM starts at `0x80000000`, so that
address is not memory at all and the command ends in `data abort` and a reset.
U-Boot already sets `baseaddr` correctly for the board. If `printenv baseaddr`
comes back empty, set it from the table below — and do not copy an address out
of the sections above, which are written for the `0x40000000` family:

| SoC | DRAM base | set `baseaddr` to |
|---|---|---|
| Hi3516CV200, Hi3516CV300, Hi3518EV200, Hi3518EV201 | `0x80000000` | `0x82000000` |
| Hi3516EV200, Hi3516EV300, Hi3518EV300, GK720x | `0x40000000` | `0x42000000` |

If your SoC is not listed, look it up at
[openipc.org/supported-hardware](https://openipc.org/supported-hardware/)
rather than guessing.

```
printenv baseaddr
mw.b ${baseaddr} ff 1000000
tftp ${baseaddr} u-boot-hi3516xxxxx-nor.bin
sf probe 0
sf erase 0x0 0x50000
sf write ${baseaddr} 0x0 ${filesize}
reset
```

Run those as separate lines, and do not join them into one line with `&&`:
U-Boot expands `${filesize}` when it parses the line, before `tftp` has run
and set it, so the write gets no length and does nothing.

Note also that `sf erase 0x0 0x50000` deliberately clears only the bootloader
and its environment. Erasing the whole chip (`sf erase 0x0 0x1000000`) takes
the firmware with it, and the board will not boot again until both
are written back.

[1]: guide-supported-devices.md


### backup device

```
setenv ipaddr 192.168.1.10
setenv serverip 192.168.1.254    # Your TFTP server IP address.

sf read 0x42000000 0x0 0x800000
tftpput 0x42000000 0x800000 backup.img
```


### restore device

if something goes wrong uboot can be bricked!

```
setenv bootfile backup.img
tftpboot
sf probe 0
sf erase 0x0000 0x800000
sf write 0x40080000 0x0 ${filesize}
reset
```
