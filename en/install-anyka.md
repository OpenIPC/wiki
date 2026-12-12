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
directly.

### What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a **stable power source**. The last thing written is the bootloader, and an
  interruption there leaves the camera without one. A power bank is a good idea;
- a phone or a laptop to configure the camera over Wi-Fi.

### 1. Prepare the card

Copy these files to the card root, keeping the names:

```
firmware.bin.ak3918av100        the kernel and the root filesystem, one image
u-boot-ak3918av100-nor.bin      the OpenIPC bootloader
env_migrate                     the flash script (one line)
ppsMmcTool.txt                  tells the vendor U-Boot to run env_migrate
```

`firmware.bin` is the release image for your camera model: the uImage with the
board devicetree appended, padded to 64 KiB, with the squashfs right behind it —
the kernel finds its root filesystem there. Its `.md5sum` is published with it.
`env_migrate` and `ppsMmcTool.txt` are two short text files published with the
kit; their contents are shown here in full, so you can check what they do.

`ppsMmcTool.txt` — one line, CRLF line ending:

```
style=upgrade,,writeAddr=0,,password=nothing,,writeLen=0,,fileName=env_migrate;env import 81000000;run fcmd,,
```

`env_migrate` — one line:

```
fcmd=sf probe;fatload mmc 0 0x82000000 firmware.bin.ak3918av100;sf erase 0x50000 0x7b0000;sf write 0x82000000 0x50000 0x640000;fatload mmc 0 0x83000000 u-boot-ak3918av100-nor.bin;sf erase 0x0 0x3c000;sf write 0x83000000 0x0 0x390f8;sf erase 0x3c000 0x2000;reset
```

The script erases the firmware area from `0x50000` to the end of the chip,
writes the image there, then writes the bootloader over `0x0` and clears the old
environment, so the new loader starts from its defaults and boots what the card
put in flash. The sizes in `sf write` are the sizes of the two files on the
card.

The card must be FAT32, with the files in its root; 64 MB or more is enough.
The vendor U-Boot on the oQo ICF001 (2019.10.0-V4.0.21) honours this card
layout.

### 2. Flash

1. Insert the card, with the camera powered off.
2. **Hold the reset button**, apply power and keep holding for about five
   seconds. The LED is red on power-up; with the prepared card inserted it
   turns **blue almost at once**.
3. If the LED is blue, the installation is in progress. Wait for the access
   point to appear — the camera reboots into OpenIPC by itself. Do not cut the
   power before that.

The bootloader is written **last** on purpose: if the power goes away before
that step, the camera still has its original bootloader and the same card can
simply be used again.

Without the reset held, the vendor U-Boot ignores the card and boots whatever
is already in flash. That is the usual reason "nothing happened".

### 3. First boot

On the first boot the camera has no network configured. How you reach it
depends on the image:

- Images with **Wi-Fi onboarding** raise an open access point while the
  camera is still unclaimed: `OpenIPC_XXXX`, where `XXXX` are the last four
  hex digits of the camera's MAC address, and serve the web interface at
  `http://192.168.42.1` (a build may rename the network or move the address —
  the boot log then says which). Join it, set the root password and the
  credentials of your home Wi-Fi, save, and reboot the camera. The access
  point goes away once the camera has joined your network once; until then it
  comes back for fifteen minutes after every power-up.
- Images without onboarding have no way in over Wi-Fi until the credentials
  are in the U-Boot environment: set `wlanssid` and `wlanpass` over the UART
  console, or use the wired port if the board has one.

Once the camera has joined your network, take its address from the DHCP lease
table of your router. Images that ship mDNS also answer to a `.local` name:
the oQo ICF001 image, for one, answers to `openipc.local`.

### 4. Updates

```
sysupgrade -k -r
```

The camera fetches the image for its own model from the releases, verifies it
and writes the kernel and the root filesystem, keeping the settings. The
bootloader is not touched again.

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
- **There is no bootloader left** (power was lost while it was being written).
  The SPI NOR has to be programmed externally — a CH341/CH347 clip and the dump
  of your own camera's flash made *before* the installation (see
  [Backing up your stock firmware](backup-stock-firmware.md)).

### Notes

- Before you start, back up the stock flash: on these boards the vendor image is
  the only way to restore the original firmware, and it is not published.
- The family image carries the vendor reference board's devicetree. If your
  camera's microSD card or Wi-Fi module does not work after the installation,
  you are almost certainly running a family image on a board that needs its own;
  use the image built for your model.
