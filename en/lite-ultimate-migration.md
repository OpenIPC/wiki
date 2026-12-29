# OpenIPC Wiki
[Table of Content](../README.md)

Moving between lite and ultimate without a UART
-----------------------------------------------

Ultimate is the bigger firmware: Wi-Fi drivers, ZeroTier, the Mosquitto MQTT
client (Majestic's own [MQTT support](majestic-mqtt.md) is in lite too), and on
most chips the models that [object detection](object-detection.md#which-cameras)
and PTZ Follow need. It needs a **16 MB NOR flash**. This page moves a camera from lite to ultimate, and
back, over the network, keeping its settings: passwords, SSH keys,
`majestic.yaml` and everything else under `/overlay`.

Nothing here needs a serial console. `sysupgrade` checks what it can before it
touches the flash, and refuses rather than starts. The one thing nothing can protect
against is a **power cut while the flash is being written** (about a minute). Do this
on a camera whose power you trust, and make the backup below in any case.

### 1. Find out what you have

On the camera:

```console
root@openipc:~# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00040000 00010000 "u-boot"
mtd1: 00010000 00010000 "env"
mtd2: 00fb0000 00010000 "firmware"
mtd3: 001e0000 00010000 "kernel"
mtd4: 00dd0000 00010000 "rootfs"
mtd5: 00730000 00010000 "rootfs_data"
```

If `mtd2` is `firmware`, as here, its size tells you the flash: `00fb0000` is a
16 MB chip, `007b0000` is 8 MB. On 8 MB, ultimate does not fit: stop here.

If `mtd2` is `kernel`, the camera still has the retired layout with separate kernel
and rootfs slots. Add up all the sizes, leaving out `firmware` if it is listed further
down (it overlaps the others): `0x1000000` is 16 MB, `0x800000` is
8 MB. Nothing has to be repartitioned by hand: the upgrade below moves the camera to
the current [NOR split layout](nor-split-layout.md) at the same time.

`grep BUILD /etc/os-release` tells you which firmware runs now. `BUILD_OPTION`
is `lite` or `ultimate`. A `BUILD_PLATFORM` with two underscores
(`hi3516ev300_lite_xm-85h50ai`) is a **device profile** from
[OpenIPC/builder](https://github.com/OpenIPC/builder). Move it to the same
device's other profile from the builder releases, not to the generic firmware:
the profile carries the board's drivers and settings.

### 2. Back up the whole flash

On your computer, with the camera's address and password:

```console
$ ssh root@192.0.2.10 'for m in $(sed -n "/firmware/d; s/^mtd\([0-9]*\):.*/\1/p" /proc/mtd); do cat /dev/mtdblock$m; done' > camera-backup.bin
$ ls -l camera-backup.bin
-rw-r--r-- 1 user user 16777216 ... camera-backup.bin
```

That reads every partition `/proc/mtd` lists but `firmware`, in its order, which is
the order on the chip ([Backing up firmware](backup-stock-firmware.md) explains
why a shell glob would not do). This is for the retired layout. On a camera where
`mtd2` is `firmware`, read only `mtdblock0`, `mtdblock1` and `mtdblock2`, because
`kernel`, `rootfs` and `rootfs_data` lie inside `firmware`:

```console
$ ssh root@192.0.2.10 'cat /dev/mtdblock0 /dev/mtdblock1 /dev/mtdblock2' > camera-backup.bin
```

The file must come to exactly 16777216 bytes. Keep it. It is the whole camera: with it,
anything can be put back, and with it we can reproduce a problem exactly
(see [Something went wrong](#something-went-wrong)).

It also holds your password hash, Wi-Fi keys and SSH keys, so do not post it
publicly.

### 3. Rehearse it on your computer (optional)

[qemu-hisilicon](https://github.com/OpenIPC/qemu-hisilicon) runs your
backup as a virtual camera, its own bootloader included. You can do the whole
migration there first and see the result before your real camera is touched.

This recipe is tested on `hi3516ev300`. The project's README lists the SoCs
whose Linux boots. On a Linux computer:

```console
$ git clone https://github.com/OpenIPC/qemu-hisilicon && cd qemu-hisilicon
$ bash qemu/setup.sh            # builds QEMU, once
$ cp ../camera-backup.bin rehearsal.bin
$ ./qemu-src/build/qemu-system-arm -M hi3516ev300,sensor=none,flash-file=rehearsal.bin \
    -m 128M -nographic -serial file:console.txt -monitor none \
    -nic user,hostfwd=tcp::2222-:22
```

Use your SoC for the machine name. Work on a **copy**: everything the virtual
camera writes goes into that file.

- After a minute it answers on `ssh -p 2222 root@127.0.0.1` with your camera's
  password.
- Run the upgrade below on it. `console.txt` shows the boot and the flashing.
- The picture stays black: there is no sensor in the virtual camera, and the
  streamer may not start. What the rehearsal proves is the layout, the boot
  and the settings.

### 4. Switch to the other variant

Check first that the package you need is published, in the
[firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest) or, for a
device profile, in the
[builder release](https://github.com/OpenIPC/builder/releases/tag/latest). Its name
ends in `-nor-split.tgz` or `-nor-<variant>-split.tgz`. Packages without `-split` are
old and no longer rebuilt: do not use them.

Then, on the camera:

```console
root@openipc:~# sysupgrade --force_ver \
    --url=https://github.com/OpenIPC/firmware/releases/download/latest/openipc.hi3516ev300-nor-ultimate-split.tgz
```

Use your SoC in the file name.

- `--force_ver` is needed because lite and ultimate from the same night carry
  the same version. Without it, sysupgrade prints `Same version, nothing to
  update` and reboots having written nothing.
- Do not add `-z`. Without it `sysupgrade` updates itself first, and an older one
  needs that to know this package.
- A device profile also needs `--force_soc`, and its own image:
  `https://github.com/OpenIPC/builder/releases/download/latest/<soc>_ultimate_<device>-nor-split.tgz`.

The SSH session ends when the flash starts. The camera reboots by itself, with its
settings kept. If the settings do not fit beside the bigger firmware, `sysupgrade` says
so and writes nothing: clean up `/overlay` (old backups, logs), or add `-n` to start from
defaults. The camera then comes up **unclaimed**, with no password (see
[Factory reset and the unclaimed camera](first-boot.md)).

### 5. Check, and point future upgrades at the new variant

```console
root@openipc:~# grep BUILD_OPTION /etc/os-release
BUILD_OPTION=ultimate
root@openipc:~# fw_printenv upgrade
```

If the last command prints an address, future upgrades come from there, and it still
names the variant you left. The next `sysupgrade -k -r` would bring that one back. A
device profile always has one. Point it at the new package:

```console
root@openipc:~# fw_setenv upgrade <the URL you just flashed from>
```

If it prints `## Error: "upgrade" not defined`, there is nothing to change.

### Back to lite

The same way, with the lite package:
`openipc.<soc>-nor-lite-split.tgz`, or the device's own lite profile if the builder
release has one. The settings get the room that ultimate took.

### Something went wrong

- **`sysupgrade` refused.** It prints the reason, and nothing was written.
- **It says the package has no kernel or rootfs, or cannot be unpacked.** The installed
  `sysupgrade` is an old one that did not update itself. Follow
  [Firmware from before the split layout](sysupgrade.md#firmware-from-before-the-split-layout).
- **The camera did not come back.** It needs a UART: see
  [Recovery from U-Boot](nor-split-layout.md#recovery-from-u-boot). With a programmer you
  can also write your backup back.
- Open an issue at [OpenIPC/firmware](https://github.com/OpenIPC/firmware/issues) with
  what `sysupgrade` printed, and `cat /proc/mtd` and `fw_printenv` from before. Remove
  Wi-Fi passwords from `fw_printenv`. Send the backup itself only **privately**, not
  attached to the issue: it contains your passwords and keys.
