# OpenIPC Wiki
[Table of Content](../README.md)

MBK-IP4510A (MVK-IP-4510-A)
---

An outdoor bullet camera on the Rockchip RV1109 SoC with a Sony IMX335 5 MP
sensor, sold as **MBK-IP4510A** (case marking `MBK-ip-4510A`, also listed as
**MVK-IP-4510-A**; ODM HeroSpeed / Longse, board
`LS-RV1126/1109-EMMC-3PHY-V1.0`). Stock firmware is Longse
`v24.1.31.1_MBK_IP_4510_BASE`. The same board is also sold as **BS-F 015**
(Cintron / BestIP, stock firmware `BS_F015_BASE_v24.1.25.2`); the same image
and procedure were tested on it.

This camera is unlike most OpenIPC targets in two ways that shape the whole
procedure:

- **No NOR/NAND flash.** It boots from an 8 GB eMMC with two firmware slots
  (A/B, `system_a`/`system_b`). The OpenIPC `sysupgrade` tool does not support
  this layout — installing and updating is done with a vendor `.fls` file
  through the **stock web interface**, and OpenIPC builds exactly such a file.
- **No usable UART.** A fully assembled camera has no serial console to fall
  back on (the module has a `J2` header with a 1.5 Mbaud UART2, reachable only
  with the camera disassembled). Every step below works over the network.

### Support status

OpenIPC supports the board through the Rockchip eMMC target
`rv1109_emmc_ultimate` (device tree `rv1109-38x38-v10-emmc`). The
`openipc.rv1109-emmc-ultimate.tgz` asset in the
[latest release](https://github.com/OpenIPC/firmware/releases/tag/latest)
contains the full stack: kernel with the eMMC fixes, `majestic` with the web
UI, the IMX335 IQ file and the on-board NPU object-detection stack — no extra
setup for video. The ext4 root filesystem is shipped small and grows to fill
its 736 MiB partition on the first boot.

Relevant merged work: [firmware#3115](https://github.com/OpenIPC/firmware/pull/3115)
(the eMMC target and `flash.fls` packaging),
[linux#379](https://github.com/OpenIPC/linux/pull/379) (ext4 `rootfstype` in
the eMMC device tree), [firmware#3139](https://github.com/OpenIPC/firmware/pull/3139)
(rv1126 family: Rockchip osdrv, majestic, IMX335 IQ),
[linux#397](https://github.com/OpenIPC/linux/pull/397) (the 184 MiB ISP
reserve on the rv1109 eMMC device tree — without it majestic receives no
frames),
[linux#396](https://github.com/OpenIPC/linux/pull/396) (IR-cut and IR lamp
left to majestic), [firmware#3141](https://github.com/OpenIPC/firmware/pull/3141)
(rootfs auto-resize and `alsa-utils`).

The device profile `rv1109_ultimate_mbk-ip4510a`
([builder#300](https://github.com/OpenIPC/builder/pull/300), merged) adds the
slot-maintenance scripts (`S39slot`, `/usr/local/sbin/switch-to-vendor.sh`) and publishes
`rv1109_ultimate_mbk-ip4510a-emmc.tgz` with them. The generic
`openipc.rv1109-emmc-ultimate.tgz` does not carry `S39slot`; when installing
that one, do the one-time slot marking from
[below](#mark-the-slot-successful) after the first boot.

### Requirements

| Item | Details |
|---|---|
| Power | 12 V DC (±10%) or **active** PoE IEEE 802.3af. |
| Files | `flash.fls.rv1109` from the `rv1109_ultimate_mbk-ip4510a-emmc.tgz` builder bundle (see below). |
| Access | The stock web interface login (factory default `admin` / `admin` unless it was changed). |
| Time | ~10 minutes plus the first boot, which runs longer while the root filesystem grows. |

> **Note**: there is no way to take a full firmware backup from the stock web
> interface. The practical safety net is the A/B layout itself: the installer
> writes OpenIPC into the **inactive** slot and leaves the vendor firmware on
> the other one, untouched. See
> [Backing up stock firmware](backup-stock-firmware.md) for background.

### Download the image

1. Go to the [builder's latest release](https://github.com/OpenIPC/builder/releases/tag/latest)
   and download `rv1109_ultimate_mbk-ip4510a-emmc.tgz`. This is the image
   built for this board; it carries `S39slot` and the slot switch script. (The
   general `openipc.rv1109-emmc-ultimate.tgz` from the
   [firmware release](https://github.com/OpenIPC/firmware/releases/tag/latest)
   works the same but has no `S39slot`; mark the slot by hand as described
   below.)
2. Unpack it:
   ```sh
   tar -xzf rv1109_ultimate_mbk-ip4510a-emmc.tgz
   ```
3. The file you need is `flash.fls.rv1109` — the vendor container the stock
   web interface accepts (a boot and a system record). Rename it to
   `flash.fls` if the upload form filters by extension. The bundle also
   contains the raw `zboot.img.rv1109` and `rootfs.ext2.rv1109` (with
   `.md5sum` files); you do not need them for this method.

> **Note**: the stock web server accepts both the older 36.9 MB `flash.fls`
> and the current ~51 MiB `flash.fls.rv1109` from
> `rv1109_ultimate_mbk-ip4510a-emmc.tgz`; OpenIPC was flashed and booted on
> both an MBK-IP4510A and a BS-F 015.

### Flashing through the stock web interface

1. Power the camera (12 V or 802.3af PoE), wait for it to boot, and find its
   address. The stock firmware's factory default is the static address
   `192.168.1.88/24`; your unit may differ — check the DHCP server or scan the
   subnet.
2. Open `http://<camera-ip>/` in a browser and log in with the stock
   credentials.
3. Open **Maintenance → Upgrade** in the stock web interface, choose
   `flash.fls.rv1109` (or `flash.fls` if you renamed it) with **Browse**, and
   click **Upgrade**:

   ![Stock web interface: Maintenance → Upgrade, flash.fls.rv1109 selected](../images/mbk-ip4510a-web-upgrade.png)

4. Confirm the upload. The page shows **Configuring, please wait.** while the
   camera writes the boot and system records into the currently **inactive**
   slot and reboots itself. Do not power it off while it writes — there is no
   UART to recover with.

   ![Stock web interface: upgrade in progress](../images/mbk-ip4510a-web-upgrade-wait.png)
5. The first OpenIPC boot takes longer than usual: once, on the first start,
   the root filesystem grows to fill its 736 MiB partition. Give it a couple
   of minutes and find the camera again in the DHCP lease list (or at
   `192.168.1.10` if there is no DHCP server).

### First boot and access

- The camera gets its address over DHCP at boot. If no DHCP server answers
  (for example on a direct link to a laptop), it falls back to the static
  address **192.168.1.10/24** (`ipaddr` from the environment when set,
  otherwise `192.168.1.10`) and keeps asking for DHCP in the background.
- Claim the camera: `ssh root@<camera-ip>` and confirm the empty-password
  prompt by choosing a password. That password is used by the web interface,
  SSH, RTSP, and ONVIF clients that authenticate with HTTP Basic or WSSE
  PasswordText. Clients using digest authentication (WSSE PasswordDigest or
  HTTP Digest) need separate `onvif.username` and `onvif.password` settings —
  see [Web interface](web-interface.md). Current images ship with **no
  default password** — see
  [Factory reset and the unclaimed camera](first-boot.md).
- Open `http://<camera-ip>/` — the majestic web interface. Check
  `http://<camera-ip>/image.jpg` for a live frame.
- `ipctool` over SSH should report `rv1109`, 512 MB of RAM and the IMX335
  sensor.

### Mark the slot successful

The vendor bootloader keeps a "current slot is good" flag. The stock installer
points the boot at the newly written slot but nothing marks it *successful*,
and after several reboots the A/B retry logic can switch the camera back to
the vendor slot. The `rv1109_ultimate_mbk-ip4510a-emmc.tgz` builder image
ships `S39slot`, which does this on every boot; the generic
`openipc.rv1109-emmc-ultimate.tgz` does not, so for it set the flag once by
hand:

```sh
# Which slot are we on?
grep -o 'slot_suffix=_[ab]' /proc/cmdline
```

The vendor firmware sits on partition 7 (`system_b`) when OpenIPC booted
from slot A (`slot_suffix=_a`), and on partition 6 (`system_a`) when it booted
from slot B (`slot_suffix=_b`):

```sh
case "$(cat /proc/cmdline)" in
  *slot_suffix=_a*) OTHER=p7 ;;   # OpenIPC on A, vendor on B
  *slot_suffix=_b*) OTHER=p6 ;;   # OpenIPC on B, vendor on A
esac
mkdir -p /mnt/vendor /dev/block/by-name
mount -t squashfs -o ro "/dev/mmcblk0${OTHER}" /mnt/vendor
ln -sf /dev/mmcblk0p3 /dev/block/by-name/misc
LD_LIBRARY_PATH=/mnt/vendor/usr/lib /mnt/vendor/usr/bin/updateEngine --misc=now
umount /mnt/vendor
```

The flag persists. Nothing is copied into the OpenIPC root: the vendor
`updateEngine` runs straight from the read-only vendor slot, and this is the
same in-place command the builder profile's `S39slot` runs on every boot.

### Updating OpenIPC later

- **Do not run `sysupgrade`.** It targets NOR/NAND cameras and would pull a
  package for the wrong layout — see
  [Upgrading firmware](sysupgrade.md).
- Flashing a new `flash.fls` replaces the OpenIPC root filesystem, so it
  **erases the OpenIPC settings and the root password**. After the update the
  camera comes back unclaimed and has to be set up again. Save
  `/etc/majestic.yaml`, `/etc/mbk.env` and anything else you need off the
  camera over SSH (for example
  `ssh root@<camera> 'cat /etc/majestic.yaml' > majestic.yaml`) before
  updating, and restore them afterwards.
- The stock web interface runs only in the vendor slot, and it is the only
  flasher this camera has. To install a newer OpenIPC:
  1. Switch the camera to the vendor slot (see the next section).
  2. In the vendor web interface, upload the new `flash.fls`. The installer
     writes the inactive slot (slot A while booted from vendor slot B) and
     points the boot back to it.
  3. After the reboot into OpenIPC, mark the new slot successful exactly as
     above.
- The installer always writes the inactive slot, so the vendor slot stays in
  place as the rescue as long as it is not overwritten itself.

### Going back to the vendor firmware

If the vendor slot is still intact, switch the boot back to it. It is on
`/dev/mmcblk0p7` when OpenIPC booted from slot A (`slot_suffix=_a`) and on
`/dev/mmcblk0p6` when it booted from slot B (`slot_suffix=_b`):

```sh
case "$(cat /proc/cmdline)" in
  *slot_suffix=_a*) OTHER=p7 ;;   # OpenIPC on A, vendor on B
  *slot_suffix=_b*) OTHER=p6 ;;   # OpenIPC on B, vendor on A
esac
mkdir -p /mnt/vendor /dev/block/by-name
mount -t squashfs -o ro "/dev/mmcblk0${OTHER}" /mnt/vendor
ln -sf /dev/mmcblk0p3 /dev/block/by-name/misc
LD_LIBRARY_PATH=/mnt/vendor/usr/lib /mnt/vendor/usr/bin/updateEngine --misc=other --reboot
```

The camera reboots into the vendor firmware (the builder profile ships this
switch as `/usr/local/sbin/switch-to-vendor.sh`). The OpenIPC slot keeps your settings, but
flashing through the vendor web interface again overwrites the OpenIPC slot
and loses them. To switch back to the OpenIPC slot without reflashing, enable
a temporary root telnet in the vendor firmware first, from OpenIPC over SSH:

1. The vendor settings partition is the shared `var` partition, mounted on
   OpenIPC as `/mnt/mmcblk0p9` (check the mount with `blkid` if the name
   differs). Back up the vendor init script and prepend a root telnet line:
   ```sh
   cp -a /mnt/mmcblk0p9/cfg/S99longse /mnt/mmcblk0p9/cfg/S99longse.bak
   sed -i '1a\/usr/sbin/telnetd -l /bin/sh &' /mnt/mmcblk0p9/cfg/S99longse
   sync
   ```
2. Switch to the vendor slot as above. When the vendor firmware boots,
   connect over the network: `telnet 192.168.1.88` (the stock camera address)
   gives a root shell without a password.
3. From that shell, switch the boot back to OpenIPC:
   ```sh
   LD_LIBRARY_PATH=/usr/lib /usr/bin/updateEngine --misc=other --reboot
   ```
   The camera boots OpenIPC from slot A again with all its settings intact.
4. Restore the vendor script so the temporary root telnet does not remain:
   ```sh
   cp -a /mnt/mmcblk0p9/cfg/S99longse.bak /mnt/mmcblk0p9/cfg/S99longse
   sync
   ```

### Notes after installation

- If daylight images come out **magenta**, the IR-cut filter is parked in the
  night position. Set the filter pins in the web interface night settings
  (`irCutPin1: 105`, `irCutPin2: 104` on this board) and toggle night mode
  once; majestic then drives the filter itself. In the builder image
  `customizer.sh` already seeds these pins and the lamp channel; the note is
  for the generic firmware image or after a configuration reset.
- Use a firmware build from **2026-12-10 or newer**: older rv1126 majestic
  builds could crash at night when the IR lamp is enabled
  ([majestic#427](https://github.com/OpenIPC/majestic/issues/427)).
