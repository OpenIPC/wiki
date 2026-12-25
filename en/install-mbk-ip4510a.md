# OpenIPC Wiki
Table of Content — https://github.com/OpenIPC/wiki/blob/master/README.md

MBK-IP4510A / BS-F 015
---

An outdoor bullet camera on the Rockchip RV1109 SoC with a Sony IMX335 5 MP
sensor. This guide is shared by at least two trade names of the same board
`LS-RV1126/1109-EMMC-3PHY-V1.0`:

- **MBK-IP4510A** (case marking `MBK-ip-4510A`; ODM HeroSpeed / Longse, stock
  firmware Longse `v24.1.31.1_MBK_IP_4510_BASE`);
- **BS-F 015** (BestIP, stock firmware `BS_F015_BASE_v24.1.25.2`).

The same image and procedure were tested on both boards.

The main difference from most OpenIPC cameras is that there is no NOR or
NAND flash, and that shapes the whole procedure:

- **No NOR/NAND flash.** It boots from an 8 GB eMMC with two firmware slots
  (A/B, `system_a`/`system_b`). The OpenIPC `sysupgrade` tool does not support
  this layout — installing and updating is done with a vendor `.fls` file
  through the **stock web interface**, and OpenIPC builds exactly such a file.

Every step below works over the network.

### Support status

OpenIPC supports the board through the Rockchip eMMC target
`rv1109_emmc_ultimate` (device tree `rv1109-38x38-v10-emmc`). The
`rv1109_ultimate_mbk-ip4510a-emmc.tgz` image from the
builder profile — https://github.com/OpenIPC/builder/pull/300 (merged)
carries the full stack: kernel with the eMMC fixes, `majestic` with the web
UI, the IMX335 IQ file and the on-board NPU object-detection stack — no extra
setup for video — plus the slot scripts (`S39slot`,
`/usr/local/sbin/switch-to-vendor.sh`). The ext4 root filesystem is shipped
small and grows to fill its 736 MiB partition on the first boot.

**Not working yet:**

- **Updating through `sysupgrade`.** It is not supported: install the firmware
  only through the stock web interface, as described in "Updating OpenIPC
  later".

Relevant merged work:

- https://github.com/OpenIPC/firmware/pull/3115 — eMMC target and `flash.fls` packaging
- https://github.com/OpenIPC/linux/pull/379 — ext4 `rootfstype` in the eMMC device tree
- https://github.com/OpenIPC/firmware/pull/3139 — rv1126 family: Rockchip osdrv, majestic, IMX335 IQ
- https://github.com/OpenIPC/linux/pull/397 — 184 MiB ISP reserve on the rv1109 eMMC device tree — without it majestic receives no frames
- https://github.com/OpenIPC/linux/pull/396 — IR-cut and IR lamp left to majestic
- https://github.com/OpenIPC/firmware/pull/3141 — rootfs auto-resize and `alsa-utils`


Autofocus (PRs under review):

- https://github.com/OpenIPC/linux/pull/872 — MS41929 driver and lens DTS node
- https://github.com/OpenIPC/firmware/pull/3357 — enable the driver and fix the IMX335 IQ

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
> https://github.com/OpenIPC/wiki/blob/master/en/backup-stock-firmware.md for background.

### Download the image

1. Go to the builder's latest release — https://github.com/OpenIPC/builder/releases/tag/latest
   and download `rv1109_ultimate_mbk-ip4510a-emmc.tgz`. This is the image
   built for this board; it carries `S39slot` and the slot switch script.
2. Unpack it:
   ```sh
   tar -xzf rv1109_ultimate_mbk-ip4510a-emmc.tgz
   ```
3. The file you need is `flash.fls.rv1109` — the vendor container the stock
   web interface accepts (a boot and a system record). The bundle also
   contains the raw `zboot.img.rv1109` and `rootfs.ext2.rv1109` (with
   `.md5sum` files); you do not need them for this method.

### Flashing through the stock web interface

1. Power the camera (12 V or 802.3af PoE), wait for it to boot, and find its
   address. The stock firmware's factory default is the static address
   `192.168.1.88/24`; your unit may differ — check the DHCP server or scan the
   subnet.
2. Open `http://<camera-ip>/` in a browser and log in with the stock
   credentials.
3. Open **Maintenance → Upgrade** in the stock web interface, choose
   `flash.fls.rv1109` with **Browse**, and click **Upgrade**:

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

> **Slow connection.** `flash.fls.rv1109` is about 51 MiB (54 MB). If the camera is
> reachable only through a slow VPN or WAN link, the stock web server may drop
> the upload after about a minute: the web interface stops responding and the
> camera reboots back into the stock firmware after several minutes. In that
> case, upload the file from a host on the camera's local network (for
> example, the local OpenWrt router): a LAN upload takes only seconds and
> completes normally. After a successful upload the camera gets a DHCP
> address, which may differ from the stock firmware's address.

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
  see Web interface — https://github.com/OpenIPC/wiki/blob/master/en/web-interface.md. Current images ship with **no
  default password** — see
  Factory reset and the unclaimed camera — https://github.com/OpenIPC/wiki/blob/master/en/first-boot.md.
- Open `http://<camera-ip>/` — the majestic web interface. Check
  `http://<camera-ip>/image.jpg` for a live frame.
- `ipctool` over SSH should report `rv1109`, 512 MB of RAM and the IMX335
  sensor.

### MAC address

OpenIPC keeps the MAC in `/etc/mbk.env` (a file-backed environment, see
`/etc/fw_env.config`) and applies it when `eth0` comes up
(`/etc/network/interfaces.d/eth0` → `get_mac`). On the first boot the firmware
assigns a random `02:xx:xx:xx:xx:xx` address; it is not the factory MAC printed
on the label, which lives in the `param` partition (`/mnt/mmcblk0p8/net.conf`,
partition 8) and is not overwritten by flashing.

Show the current MAC:

```sh
fw_printenv ethaddr
ip link show eth0
```

Show the factory MAC of the camera:

```sh
grep -i '^MAC=' /mnt/mmcblk0p8/net.conf
```

If the `param` partition is not mounted at `/mnt/mmcblk0p8`, mount it read-only:

```sh
mkdir -p /mnt/param
mount -t ext4 -o ro /dev/mmcblk0p8 /mnt/param
grep -i '^MAC=' /mnt/param/net.conf
umount /mnt/param
```

Restore the factory MAC (use the address from `net.conf`):

```sh
fw_setenv ethaddr XX:XX:XX:XX:XX:XX
reboot
```

Or use the validating helper: `extutils set_mac XX:XX:XX:XX:XX:XX`. A reboot is
required after `fw_setenv`: the MAC is applied at `ifup` and does not change
live (alternatively run `ifdown eth0 && ifup eth0`).

- Format: six hex pairs separated by colons, a unicast address.
  `fw_setenv ethaddr ""` does not clear — it **deletes** the variable, and the
  camera gets a new random MAC at the next boot.
- Flashing a new `flash.fls` overwrites the rootfs including `/etc/mbk.env`, so
  the MAC becomes a random `02:` address again after an update. The `param`
  partition and the factory MAC survive — restore it with the command above.
- Never copy a MAC from another camera: each unit has its own. Change the MAC
  only when needed (for example, for a DHCP reservation or replacing a camera).

### Slot flag

The vendor bootloader keeps a "current slot is good" flag and falls back to
the vendor slot after several unsuccessful boots. The `S39slot` script in
the builder image marks the current OpenIPC slot successful on every boot:
it mounts the vendor slot read-only and runs the vendor
`updateEngine --misc=now` in place, without copying any vendor files into
OpenIPC. Nothing needs to be done by hand.

### Updating OpenIPC later

- **Do not run `sysupgrade`.** It targets NOR/NAND cameras and would pull a
  package for the wrong layout — see
  Upgrading firmware — https://github.com/OpenIPC/wiki/blob/master/en/sysupgrade.md.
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
  2. In the vendor web interface, upload the new `flash.fls.rv1109`. The installer
     writes the inactive slot (slot A while booted from vendor slot B) and
     points the boot back to it.
  3. After the reboot into OpenIPC, `S39slot` marks the new slot successful
     automatically.
- The installer always writes the inactive slot, so the vendor slot stays in
  place as the rescue as long as it is not overwritten itself.

### Going back to the vendor firmware

If you want to return to the stock firmware and still be able to switch back
to OpenIPC later with all its settings and data intact, prepare a temporary
root telnet in the vendor firmware first and switch the slot afterwards.

1. The vendor settings partition is the shared `var` partition, mounted on
   OpenIPC as `/mnt/mmcblk0p9` (check the mount with `blkid` if the name
   differs). Back up the vendor init script and prepend a root telnet line:
   ```sh
   cp -a /mnt/mmcblk0p9/cfg/S99longse /mnt/mmcblk0p9/cfg/S99longse.bak
   sed -i '1a\/usr/sbin/telnetd -l /bin/sh &' /mnt/mmcblk0p9/cfg/S99longse
   sync
   ```
   > **Warning:** this line starts a **passwordless root shell** on the network
   > interface on every vendor boot until `S99longse` is restored. Do not leave
   > the camera in that state longer than needed for switching back.
2. Switch to the vendor slot with the script from the builder image:
   ```sh
   /usr/local/sbin/switch-to-vendor.sh
   ```
   It mounts the vendor slot read-only, runs `updateEngine --misc=other --reboot`
   in place and reboots into the vendor firmware; the OpenIPC slot itself is not
   changed.
3. When the vendor firmware boots, connect over the network:
   `telnet 192.168.1.88` (the stock camera address) gives a root shell without a
   password.
4. From that shell, switch the boot back to OpenIPC:
   ```sh
   LD_LIBRARY_PATH=/usr/lib /usr/bin/updateEngine --misc=other --reboot
   ```
   The camera boots OpenIPC again with all its settings intact.
5. **Restore the vendor script** so the temporary root telnet does not start
   again (from OpenIPC over SSH):
   ```sh
   cp -a /mnt/mmcblk0p9/cfg/S99longse.bak /mnt/mmcblk0p9/cfg/S99longse
   rm /mnt/mmcblk0p9/cfg/S99longse.bak
   sync
   ```

If the OpenIPC settings and data do not matter, skip this preparation and
simply install the image again through the stock web interface. The installer
writes the inactive slot, overwriting the OpenIPC slot with its data, and the
camera comes back unclaimed.
