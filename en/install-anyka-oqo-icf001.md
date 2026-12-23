# OpenIPC Wiki
[Table of Content](../README.md)

Installation on oQo ICF001 (Anyka AK3918AV100)
===============================================

This page is about the **oQo ICF001**: a camera on the Anyka **AK3918AV100N**
SoC — the AnyCloud39AV100 platform — with 64 MB of RAM and 8 MB of SPI NOR
flash. The image and the `env_migrate` script below belong to this board. The
other cameras of the AK3918AV100 family — an AK3918AV100P, AV100X/XP or
KM01N/KM01D, or simply a different implementation of the board — need their
own OpenIPC profile and a verified flash layout; do not flash them with this
kit.

The camera ships a vendor U-Boot that can flash the bootloader, the kernel and
the root filesystem **from the microSD card**, and it does that on power-up
with the reset button held. The whole installation needs no disassembly, no
soldering and no TFTP server: one card and one held reset button. One run with
the card replaces the vendor bootloader with the OpenIPC U-Boot and installs
the OpenIPC firmware in the same go — there is no separate bootloader step.
Further updates are delivered by `sysupgrade` from the releases.

## What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a **stable power source**. The last thing written is the bootloader, and an
  interruption there leaves the camera without one. A power bank is a good idea.

## 1. Prepare the card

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
first-boot onboarding.

**Do not use the family image `ak3918av100_lite` on this camera.** It is a
build for the vendor's reference board, the EVB: the EVB devicetree, no Wi-Fi
driver, no onboarding. On a camera whose only network interface is Wi-Fi it
leaves it without a network.

`u-boot-ak3918av100-nor.bin` comes from the `latest` release of
[OpenIPC/firmware](https://github.com/OpenIPC/firmware/releases/tag/latest):
[u-boot-ak3918av100-nor.bin](https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ak3918av100-nor.bin).
`env_migrate` and `ppsMmcTool.txt` are two short text files from the kit of
this guide; their contents are shown here in full, so you can check what they
do.

`ppsMmcTool.txt` — one line, CRLF line ending:

```
style=upgrade,,writeAddr=0,,password=nothing,,writeLen=0,,fileName=env_migrate;env import 81000000 0x10d;run fcmd,,
```

`env_migrate` — one line:

```
fcmd=sf probe;fatload mmc 0 0x82000000 firmware.bin.ak3918av100;sf erase 0x50000 0x7b0000;sf write 0x82000000 0x50000 ${filesize};fatload mmc 0 0x83000000 u-boot-ak3918av100-nor.bin;sf erase 0x0 0x40000;sf write 0x83000000 0x0 ${filesize};sf erase 0x40000 0x10000;reset
```

The bootloader is written **last**: if the power goes away before that step,
the camera still has its original bootloader and the same card can simply be
used again. Nothing bad happens if the power loss also hits the erasure of the
`env` partition: the environment checksum will not match and the bootloader
falls back to its built-in defaults.

<details>
<summary>How ppsMmcTool.txt and env_migrate work</summary>

The `0x10d` argument is the length of that `env_migrate` line in bytes
(269 = `0x10d`). Without a size, the vendor U-Boot's `env import` reads the
line up to the zero byte that follows the newline right after it, and with a
CRLF file it keeps the CR as part of the last command (`reset`), so the script
stops before rebooting. With the explicit size the line is read exactly as
written, whatever line ending the editor saved. If you change the `env_migrate`
line, update the size in `ppsMmcTool.txt` as well.

The script erases the firmware area from `0x50000` to the end of the chip,
writes the image there, then erases the 256-KiB boot area (`0x0`–`0x40000`,
which also holds the old vendor environment at `0x3c000`) and writes the
bootloader over `0x0`. Last it erases the 64-KiB `env` partition at `0x40000`
— the OpenIPC bootloader reads its environment from that partition, so it
starts from its built-in defaults and boots the kernel the script wrote to
flash. These addresses and erase sizes are the flash layout of the oQo ICF001,
an 8-MB NOR chip: the firmware area starts at `0x50000` and runs to the end of
the chip, the boot area is `0x0`–`0x40000`, `env` sits at `0x40000`. On
another board the script does not apply — do not carry it over.

Both `sf write` commands take their length from `${filesize}`: `fatload` sets
that variable to the size of the file it has just loaded, and it is
substituted when each command executes, so the written length always matches
the file on the card. The bootloader has to fit the 256-KiB boot area,
`0x0`–`0x40000` (its own `ubwrite` refuses anything larger; today's release is
249 780 bytes).

</details>

The card must be FAT32, with the files in its root. The vendor U-Boot on the
oQo ICF001 (2019.10.0-V4.0.21) supports a card with this layout: the migration
described here was run on a SanDisk Ultra microSDHC UHS-I 16 GB Class 10 card
(14.8 GiB FAT32) — both `sf write` steps succeeded.

## 2. Flashing: vendor U-Boot → OpenIPC bootloader and firmware

The whole job is done by one run with the card from step 1 — there is no
separate bootloader step, and no disassembly is needed: flashing runs from
outside the camera, through the card slot, the reset button and power.

1. Insert the card, with the camera powered off.
2. **Hold the reset button**, apply power and keep holding it for about five
   seconds.
3. The LED is red on power-up; with the prepared card inserted it turns
   **blue almost at once**.
4. While the LED is blue, the writing is in progress: keep the power on.
5. When the writing is done, the camera reboots by itself and starts its
   first boot.

## 3. First boot

On the first boot the camera still has no network. The setup access point and
the first-boot Wi-Fi onboarding are described in a separate article [Setup
access point (Wi-Fi onboarding)](setup-access-point.md).

The family image is not suitable for this — it has neither onboarding nor the
Wi-Fi driver (see the warning in step 1).

Wi-Fi credentials can also be set by showing the camera a QR code when the
firmware includes the QR scanner (the `quirc-openipc` package); see
[Wireless settings](wireless-settings.md#or-show-the-camera-a-qr-code).
The current oQo ICF001 lite image does not include that package yet:
[OpenIPC/builder#335](https://github.com/OpenIPC/builder/pull/335) adds
`BR2_PACKAGE_QUIRC_OPENIPC` to the oQo ICF001 profile. Until an image with it
is built, use the setup access point.

Once the camera appears on your network, its address can be found in your
router's DHCP lease table. The image also answers to `.local` names over mDNS
(Majestic, enabled by default): `openipc.local` and the camera's name,
`<hostname>.local`. The name follows the OpenIPC convention: `S31hostname`
sets `<soc>-<sensor>` once both values are in the U-Boot env (for the oQo
ICF001, `ak3918av100-mis4001` when `sensor` appears there), and before that —
the build default name, `openipc-ak3918av100`. The current name is always in
`/etc/hostname`.

## 4. Updates

```
sysupgrade -k -r
```

`sysupgrade` downloads the image from the releases, verifies it and writes the
kernel and rootfs while keeping the settings; the bootloader is not touched
again. On the oQo ICF001 image the download URL is set by the `customizer.sh`
script in the image, so `sysupgrade -k -r` keeps the camera on its own image.
The family image is another case: on a camera whose only network is Wi-Fi, it
aborts the update with `No Wi-Fi driver!` — it will not flash an image that
would leave the camera without a network (see the warning in step 1).

## If something goes wrong

- **The camera does not appear on the network.** Start with checks that need
  no tools: the card is FAT32 and the files are in its root, reset was held
  when power was applied (step 2), the LED turned blue, the power stayed on.
  Then check the router's DHCP lease table — the camera may have joined
  already.
- **The camera did not reach the first boot.** Make sure the card carries the
  oQo ICF001 image from step 1 — the family image has no first-boot
  onboarding — and check that the `ppsMmcTool.txt` name and CRLF line ending
  have not changed. Then repeat step 2 with the same card.
- **The camera does not boot at all.** Repeat step 2 with the same card: the
  script writes the bootloader last, so an interrupted installation still has
  the loader that reads the card. Once the OpenIPC bootloader is in place, it
  restores the kernel and rootfs itself — from `firmware.bin.<soc>` on an SD
  card or over the network (see [Failsafe mode and
  recovery](failsafe-recovery.md)).
- **The camera does not start and the card does not help.** The bootloader
  itself is damaged; only an external SPI programmer can restore it — this is
  beyond this guide.

## Notes

- **Wi-Fi is 2.4 GHz and 5 GHz.** Both bands work; on a 5 GHz access point
  configured **802.11ac-only** the association is refused (status 18) until
  VHT support from
  [OpenIPC/realtek-wlan#11](https://github.com/OpenIPC/realtek-wlan/pull/11)
  is added — with an 11n/ac access point the camera joins on 5 GHz as 11n.
- The image for the oQo ICF001 is published in the `latest` release of
  [OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest);
  until it appeared, the family image was the only one for this SoC (see the
  warning in step 1).
