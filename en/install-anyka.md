# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Anyka AK3918AV100 (oQo ICF001)
===============================================

This page is about the **oQo ICF001**: a camera on the Anyka **AK3918AV100N**
SoC — the AnyCloud39AV100 platform — with 64 MB of RAM and 8 MB of SPI NOR
flash. The image and the `env_migrate` script below belong to this board. The
other cameras of the AK3918AV100 family — an AK3918AV100P, AV100X/XP or
KM01N/KM01D, or simply a different implementation of the board — need their
own OpenIPC profile and a verified flash layout; do not flash them with this
kit.

The camera ships a vendor U-Boot that can flash the bootloader, the kernel and
the root filesystem **from the microSD card**, and it does that on a normal
power-up when the reset button is held. The whole installation needs no
disassembly, no soldering and no network server: one card and one held reset
button. One run with the card replaces the vendor bootloader with the OpenIPC
U-Boot and installs the OpenIPC firmware in the same go — there is no separate
bootloader step. After that, updates come from the releases with `sysupgrade`.

### What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a **stable power source**. The last thing written is the bootloader, and an
  interruption there leaves the camera without one. A power bank is a good idea;
- a phone or a laptop to configure the camera from — the image raises a
  setup access point on the first boot (see [Setup access point](setup-access-point.md)).

### 1. Prepare the card

Copy these files to the card root, keeping the names:

```
firmware.bin.ak3918av100        the kernel and the root filesystem, one image
u-boot-ak3918av100-nor.bin      the OpenIPC bootloader
env_migrate                     the flash script (one line)
ppsMmcTool.txt                  tells the vendor U-Boot to run env_migrate
```

`firmware.bin` is a release image for the SoC — `ak3918av100` here. For this
camera take the oQo ICF001 profile image
[ak3918av100_lite_oqo-icf001-nor-split.tgz](https://github.com/OpenIPC/builder/releases/download/latest/ak3918av100_lite_oqo-icf001-nor-split.tgz)
(~7.2 MB) from the `latest` release of
[OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest) —
the only Anyka AK3918AV100 profile there: unpack it and take
`firmware.bin.ak3918av100` out. Inside is the split layout: the uImage with
the devicetree of the board appended, padded to 64 KiB, and the squashfs right
behind it — the kernel finds its root filesystem there. The image also carries
what the family image does not: the board's Wi-Fi driver (RTL8733BU) and the
onboarding (see *First boot*).

**Do not use the family image `ak3918av100_lite` on this camera.** It is a
build for the vendor's reference board, the EVB: the EVB devicetree, no Wi-Fi
driver, no onboarding. On a camera whose only network interface is Wi-Fi it
gets you no network at all.

`u-boot-ak3918av100-nor.bin` comes from the `latest` release of
[OpenIPC/firmware](https://github.com/OpenIPC/firmware/releases/tag/latest):
[u-boot-ak3918av100-nor.bin](https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ak3918av100-nor.bin).
`env_migrate` and `ppsMmcTool.txt` are two short text files published with
the kit; their contents are shown here in full, so you can check what they
do.

`ppsMmcTool.txt` — one line, CRLF line ending:

```
style=upgrade,,writeAddr=0,,password=nothing,,writeLen=0,,fileName=env_migrate;env import 81000000 0x10d;run fcmd,,
```

`env_migrate` — one line:

```
fcmd=sf probe;fatload mmc 0 0x82000000 firmware.bin.ak3918av100;sf erase 0x50000 0x7b0000;sf write 0x82000000 0x50000 ${filesize};fatload mmc 0 0x83000000 u-boot-ak3918av100-nor.bin;sf erase 0x0 0x40000;sf write 0x83000000 0x0 ${filesize};sf erase 0x40000 0x10000;reset
```

The `0x10d` argument is the length of that `env_migrate` line in bytes
(269 = `0x10d`). Without a size, the vendor U-Boot's `env import` reads until
a newline followed by a zero byte, and with a CRLF file it keeps the CR as
part of the last command (`reset`), so the script stops before rebooting.
With the explicit size the line is read exactly as written, whatever line
ending the editor saved. If you change the `env_migrate` line, update the
size in `ppsMmcTool.txt` as well.

The script erases the firmware area from `0x50000` to the end of the chip,
writes the image there, then erases the 256-KiB boot area (`0x0`–`0x40000`,
which also holds the old vendor environment at `0x3c000`) and writes the
bootloader over `0x0`. Last it erases the 64-KiB `env` partition at `0x40000`
— the OpenIPC bootloader reads its environment from that partition, so it
starts from its built-in defaults and boots what the card put in flash. These
addresses and erase sizes are the flash layout of the oQo ICF001, an 8-MB NOR
chip: the firmware area starts at `0x50000` and runs to the end of the chip,
the boot area is `0x0`–`0x40000`, `env` sits at `0x40000`. On another board
the script does not apply — do not carry it over.

Both `sf write` commands take their length from `${filesize}`: `fatload` sets
that variable to the size of the file it has just loaded, and `run` expands it
when it executes each command, so the written length always matches the file
on the card. The bootloader has to fit the 256-KiB boot area, `0x0`–`0x40000`
(its own `ubwrite` refuses anything larger; today's release is 249 780 bytes).

The card must be FAT32, with the files in its root; 64 MB or more is enough.
The vendor U-Boot on the oQo ICF001 (2019.10.0-V4.0.21) honours this card
layout.

### 2. Flashing: vendor U-Boot → OpenIPC bootloader and firmware

One run with the card does the whole job: it replaces the vendor bootloader
with the OpenIPC U-Boot and installs the OpenIPC firmware right away. There is
no separate bootloader step, and the flashing needs no disassembly — it runs
from outside the camera, through the card slot, the reset button and the
power.

1. Insert the card, with the camera powered off.
2. **Hold the reset button**, apply power and keep holding it for about five
   seconds.
3. The LED is red on power-up; with the prepared card inserted it turns
   **blue almost at once**.
4. While the LED is blue, the writing is in progress: keep the power on.
5. When the writing is done, the camera reboots by itself and starts its
   first boot. Wait for the setup access point — `OpenIPC_XXXX`, with
   the web interface at `http://192.168.42.1` (see [Setup access
   point](setup-access-point.md)).

The bootloader is written **last** on purpose: if the power goes away before
that step, the camera still has its original bootloader and the same card can
simply be used again.

Without the reset held, the vendor U-Boot ignores the card and boots whatever
is already in flash. That is the usual reason "nothing happened".

### 3. First boot

On the first boot the camera has no network configured. While it is
unclaimed it raises an open setup access point — `OpenIPC_XXXX`, where
`XXXX` are the last four hex digits of the camera's Wi-Fi MAC address — with
the web interface at `http://192.168.42.1` (a build may rename the network
or move the address — the boot log then says which). The full walkthrough,
with screenshots, is in [Setup access point (Wi-Fi
onboarding)](setup-access-point.md): join the access point, claim the camera
with a root password, save your home Wi-Fi in the network settings, and
reboot. The `S41wlanap` script keeps the access point up while a client is
connected; it closes after 900 seconds without a client, and once the camera
is claimed the open access point has a short grace period before it retires.
If it closes before the camera has joined your Wi-Fi, power-cycle the camera
to bring it back.

The family image `ak3918av100_lite` has none of that: no onboarding, no
Wi-Fi driver, so no access point comes up with it and Wi-Fi stays down. On a
camera whose only network interface is Wi-Fi that means no network at all —
install the oQo ICF001 image from step 1.

Wi-Fi credentials can also be set by showing the camera a QR code when the
firmware includes the QR scanner (the `quirc-openipc` package); see
[Wireless settings](wireless-settings.md#or-show-the-camera-a-qr-code).
The current oQo ICF001 lite image does not include that package yet:
[OpenIPC/builder#335](https://github.com/OpenIPC/builder/pull/335) adds
`BR2_PACKAGE_QUIRC_OPENIPC` to the oQo ICF001 profile. Until an image with it
is built, use the setup access point above on this camera.

Once the camera is on your network, take its address from the DHCP lease
table of your router. The image also answers to `.local`
names over mDNS — Majestic, enabled by default: `openipc.local`, and the
camera's hostname, `<hostname>.local`. The hostname follows the OpenIPC
naming: `S31hostname` sets it to `<soc>-<sensor>` once both are in the
U-Boot env (for the oQo ICF001, `ak3918av100-mis4001` when `sensor` is
there), and to the build default `openipc-ak3918av100` before that. The
current name is always in `/etc/hostname`.

### 4. Updates

```
sysupgrade -k -r
```

`sysupgrade` fetches the release image, verifies it and writes the kernel and
the root filesystem, keeping the settings. The bootloader is not touched
again. On the oQo ICF001 image the download URL is pinned by `customizer.sh`
to the ICF001 release, so `sysupgrade -k -r` keeps the camera on its own
image. The family image is the other case: a build for the
EVB — and on a camera whose only network interface is Wi-Fi it refuses with
`No Wi-Fi driver!` rather than flash an image that would leave the camera
without network.

### If something goes wrong

- **The camera does not appear on the network.** Start with what needs no
  tools: the card is FAT32 with the files in its root; the reset button was
  held while the power was applied (step 2); the LED turned blue; the power
  stayed on. Then check the DHCP lease table of your router — the camera may
  have joined already.
- **The access point does not appear.** Make sure the card carries the oQo
  ICF001 image from step 1 — the family image raises no access point — and
  that `ppsMmcTool.txt` kept its name and CRLF line ending. Then repeat
  step 2 with the same card.
- **The camera does not boot at all.** Repeat step 2 with the same card: the
  kit writes the bootloader last, so an interrupted installation still has the
  loader that reads the card. Once the OpenIPC bootloader is in place, it can
  restore the kernel and the root filesystem itself, from `firmware.bin.<soc>`
  on an SD card or over the network (see [Failsafe mode and
  recovery](failsafe-recovery.md)).
- **The camera does not start and the card does not help.** The bootloader
  itself is damaged; getting it back needs external SPI programming, which is
  beyond this guide.

### Notes

- **Wi-Fi is 2.4 GHz and 5 GHz.** Both bands work; on a 5 GHz access point
  configured **802.11ac-only** the association is refused (status 18) until
  the VHT support from
  [OpenIPC/realtek-wlan#11](https://github.com/OpenIPC/realtek-wlan/pull/11)
  is merged — with an 11n/ac access point the camera joins on 5 GHz as 11n.
- The image for the oQo ICF001 is published in the `latest` release of
  [OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest);
  until it appeared, the family image was the only one for this SoC (see the
  warning in step 1).
