# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Anyka AK3918AV100
=================================

For cameras built on the Anyka AnyCloud39AV100 — the AK3918AV100N/P and the
KM01N/KM01D parts.

These boards ship a vendor U-Boot that can flash the bootloader, the kernel and
the root filesystem **from the microSD card**, and it does that on a normal
power-up when the reset button is held. So the whole installation is one card
and one reset: no UART, no TFTP server, no soldering. The result is an OpenIPC
image with its own bootloader, after which updates come from the releases
with `sysupgrade`.

### What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a **stable power source**. The last thing written is the bootloader, and an
  interruption there leaves the camera without one. A power bank is a good idea;
- a phone or a laptop to configure the camera from — the image for your
  camera raises an onboarding access point on the first boot (see
  *First boot*).

### 1. Prepare the card

Copy these files to the card root, keeping the names:

```
firmware.bin.ak3918av100        the kernel and the root filesystem, one image
u-boot-ak3918av100-nor.bin      the OpenIPC bootloader
env_migrate                     the flash script (one line)
ppsMmcTool.txt                  tells the vendor U-Boot to run env_migrate
```

`firmware.bin` is a release image for the SoC — `ak3918av100` here — but the
one to take is the build for **your camera model**. For the oQo ICF001 it is
[ak3918av100_lite_oqo-icf001-nor-split.tgz](https://github.com/OpenIPC/builder/releases/download/latest/ak3918av100_lite_oqo-icf001-nor-split.tgz)
(~7.2 MB) from the `latest` release of
[OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest):
unpack it and take `firmware.bin.ak3918av100` out, with the matching
`.md5sum` beside it. Inside is the split layout: the uImage with the
devicetree of the model appended, padded to 64 KiB, and the squashfs right
behind it — the kernel finds its root filesystem there. The image for the
model also carries what the family image does not: the board's Wi-Fi driver
(RTL8733BU) and the onboarding (see *First boot*).

`u-boot-ak3918av100-nor.bin` comes from the `latest` release of
[OpenIPC/firmware](https://github.com/OpenIPC/firmware/releases/tag/latest):
[u-boot-ak3918av100-nor.bin](https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ak3918av100-nor.bin).
`env_migrate` and `ppsMmcTool.txt` are two short text files published with
the kit; their contents are shown here in full, so you can check what they
do.

`ppsMmcTool.txt` — one line, CRLF line ending:

```
style=upgrade,,writeAddr=0,,password=nothing,,writeLen=0,,fileName=env_migrate;env import 81000000;run fcmd,,
```

`env_migrate` — one line:

```
fcmd=sf probe;fatload mmc 0 0x82000000 firmware.bin.ak3918av100;sf erase 0x50000 0x7b0000;sf write 0x82000000 0x50000 ${filesize};fatload mmc 0 0x83000000 u-boot-ak3918av100-nor.bin;sf erase 0x0 0x40000;sf write 0x83000000 0x0 ${filesize};sf erase 0x40000 0x10000;reset
```

The script erases the firmware area from `0x50000` to the end of the chip,
writes the image there, then erases the 256-KiB boot area (`0x0`–`0x40000`,
which also holds the old vendor environment at `0x3c000`) and writes the
bootloader over `0x0`. Last it erases the 64-KiB `env` partition at `0x40000`
— the OpenIPC bootloader reads its environment from that partition, so it
starts from its built-in defaults and boots what the card put in flash.

Both `sf write` commands take their length from `${filesize}`: `fatload` sets
that variable to the size of the file it has just loaded, and `run` expands it
when it executes each command, so the written length always matches the file
on the card. The bootloader has to fit the 256-KiB boot area, `0x0`–`0x40000`
(its own `ubwrite` refuses anything larger; today's release is 249 780 bytes).

The card must be FAT32, with the files in its root; 64 MB or more is enough.
The vendor U-Boot on the oQo ICF001 (2019.10.0-V4.0.21) honours this card
layout.

### 2. Flash

1. Insert the card, with the camera powered off.
2. **Hold the reset button**, apply power and keep holding for about five
   seconds. The LED is red on power-up; with the prepared card inserted it
   turns **blue almost at once**.
3. If the LED is blue, the writing is in progress: keep the power on. When the
   card is done, the camera reboots by itself — on a UART console you can
   watch it happen — and the image then goes through its own first boot.

On the image built for your camera model, the first boot after the flashing
ends with the onboarding access point coming up (see *First boot*). If you
flashed the family image instead, expect nothing of the kind: it carries no
Wi-Fi driver and no onboarding, so no access point will appear — that is
normal, not a sign of a failed installation.

The bootloader is written **last** on purpose: if the power goes away before
that step, the camera still has its original bootloader and the same card can
simply be used again.

Without the reset held, the vendor U-Boot ignores the card and boots whatever
is already in flash. That is the usual reason "nothing happened".

### 3. First boot

On the first boot the camera has no network configured. The image built for
your camera model walks you through it with Wi-Fi onboarding: while the
camera is still unclaimed, it raises an open access point — `OpenIPC_XXXX`,
where `XXXX` are the last four hex digits of the camera's MAC address — and
serves the web interface at `http://192.168.42.1` (a build may rename the
network or move the address — the boot log then says which). Join it from a
phone or a laptop, set the root password and the credentials of your home
Wi-Fi, save, and reboot the camera. The `S41wlanap` script keeps the access
point up for 900 seconds per power-up while the camera is unclaimed — that
is, while its root password is still empty; once the camera is claimed, the
access point lingers for a short grace period and goes away, whether or not
the camera has joined a network.

The family image `ak3918av100_lite` has none of that: no onboarding, and no
Wi-Fi driver at all. No access point will come up with it, and Wi-Fi stays
down until an image that has the driver is installed. The way in is the UART
console — set `wlanssid` and `wlanpass` in the U-Boot environment — or the
wired port, if the board has one; the credentials set there wait in the
environment for an image with the driver.

Once the camera is on your network, take its address from the DHCP lease
table of your router. The image for your model also answers to `.local`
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
again. On the image built for your camera model the download URL is pinned
by `customizer.sh` to that model's release, so `sysupgrade -k -r` keeps the
camera on its own image. The family image is the other case: a build for the
EVB — and on a camera whose only network interface is Wi-Fi it refuses with
`No Wi-Fi driver!` rather than flash an image that would leave the camera
without network.

### If something goes wrong

- **The camera does not appear on the network.** Connect UART to the board
  (115200 8N1) and watch the boot: the messages say whether the kernel started
  and whether the Wi-Fi driver found the module.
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

- **Wi-Fi is 2.4 GHz and 5 GHz.** The image carries a single Wi-Fi driver for
  the board's RTL8733BU — there are no other radio drivers in it. Both bands
  work; on a 5 GHz access point configured **802.11ac-only** the association
  is refused (status 18) until the VHT support from
  [OpenIPC/realtek-wlan#11](https://github.com/OpenIPC/realtek-wlan/pull/11)
  is merged — with an 11n/ac access point the camera joins on 5 GHz as 11n.
- The image for the oQo ICF001 is published in the `latest` release of
  [OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest);
  until it appeared, the family image was the only one for this SoC. The
  family image is a build for the vendor's reference board, the EVB: the EVB
  devicetree, no Wi-Fi driver, no onboarding. **On a camera whose only
  network interface is Wi-Fi it gets you no network** — no access point, no
  driver, and the only way to enter Wi-Fi credentials is a UART console.
  Take the image built for your camera model.
