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
- a phone or a laptop to configure the camera from — how you reach the camera
  after the installation depends on the image (see *First boot*).

### 1. Prepare the card

Copy these files to the card root, keeping the names:

```
firmware.bin.ak3918av100        the kernel and the root filesystem, one image
u-boot-ak3918av100-nor.bin      the OpenIPC bootloader
env_migrate                     the flash script (one line)
ppsMmcTool.txt                  tells the vendor U-Boot to run env_migrate
```

`firmware.bin` is the release image for the SoC family — `ak3918av100` here —
and it is built for the vendor's reference board, the EVB: the uImage with the
board devicetree appended, padded to 64 KiB, with the squashfs right behind it
— the kernel finds its root filesystem there. Its `.md5sum` is published with
it.
`env_migrate` and `ppsMmcTool.txt` are two short text files published with the
kit; their contents are shown here in full, so you can check what they do.

`ppsMmcTool.txt` — one line, CRLF line ending:

```
style=upgrade,,writeAddr=0,,password=nothing,,writeLen=0,,fileName=env_migrate;env import 81000000;run fcmd,,
```

`env_migrate` — one line:

```
fcmd=sf probe;fatload mmc 0 0x82000000 firmware.bin.ak3918av100;sf erase 0x50000 0x7b0000;sf write 0x82000000 0x50000 ${filesize};fatload mmc 0 0x83000000 u-boot-ak3918av100-nor.bin;sf erase 0x0 0x3c000;sf write 0x83000000 0x0 ${filesize};sf erase 0x3c000 0x2000;sf erase 0x40000 0x10000;reset
```

The script erases the firmware area from `0x50000` to the end of the chip,
writes the image there, then writes the bootloader over `0x0`, and finally
erases both environments: the old vendor one at `0x3c000`, and the 64-KiB
`env` partition at `0x40000` — the OpenIPC bootloader reads its environment
from that partition, so with both erased it starts from its built-in defaults
and boots what the card put in flash.

Both `sf write` commands take their length from `${filesize}`: `fatload` sets
that variable to the size of the file it has just loaded, and `run` expands it
when it executes each command, so the written length always matches the file
on the card. The bootloader itself has to fit below `0x3c000` — 245 760
bytes; everything above that address holds the environments and the firmware
area.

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

The family image `ak3918av100_lite` carries no Wi-Fi driver and no onboarding,
so with it no access point will appear after the reboot. That is normal, not a
sign of a failed installation.

The bootloader is written **last** on purpose: if the power goes away before
that step, the camera still has its original bootloader and the same card can
simply be used again.

Without the reset held, the vendor U-Boot ignores the card and boots whatever
is already in flash. That is the usual reason "nothing happened".

### 3. First boot

On the first boot the camera has no network configured. How you reach it
depends on the image:

- Images **without onboarding** have no way in over Wi-Fi until the
  credentials are in the U-Boot environment: set `wlanssid` and `wlanpass`
  over the UART console, or use the wired port if the board has one. The
  family image `ak3918av100_lite` belongs here — and it carries no Wi-Fi
  driver at all, so Wi-Fi stays down with it until an image that has the
  driver is installed; the credentials set now wait in the environment for
  it.
- Images **with Wi-Fi onboarding** — a property of a board image, not of the
  family one — raise an open access point while the camera is still
  unclaimed: `OpenIPC_XXXX`, where `XXXX` are the last four hex digits of the
  camera's MAC address, and serve the web interface at `http://192.168.42.1`
  (a build may rename the network or move the address — the boot log then
  says which). Join it, set the root password and the credentials of your
  home Wi-Fi, save, and reboot the camera. The `S41wlanap` script keeps the
  access point up for 900 seconds per power-up while the camera is unclaimed
  — that is, while its root password is still empty; once the camera is
  claimed, the access point lingers for a short grace period and goes away,
  whether or not the camera has joined a network.

Once the camera is on your network, take its address from the DHCP lease
table of your router. Images that ship mDNS also answer to the camera's
`.local` name, and the name follows the OpenIPC naming: `S31hostname` sets
it to `<soc>-<sensor>` once both are in the U-Boot env (for the oQo ICF001,
`ak3918av100-mis4001` when `sensor` is there), and to the build default
`openipc-ak3918av100` before that. The current name is always in
`/etc/hostname`.

### 4. Updates

```
sysupgrade -k -r
```

`sysupgrade` fetches the SoC's image from the releases — the family image —
verifies it and writes the kernel and the root filesystem, keeping the
settings. The bootloader is not touched again. On a camera whose only network
interface is Wi-Fi it refuses with `No Wi-Fi driver!` rather than flash an
image that would leave the camera without network.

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
- The family image carries the devicetree of the vendor's reference board, the
  EVB, and the releases serve that board today. Support for individual camera
  boards is added on top of it: for the oQo ICF001, for instance, the board
  devicetree ([linux#427](https://github.com/OpenIPC/linux/pull/427)) and the
  sensor driver
  ([firmware#3203](https://github.com/OpenIPC/firmware/pull/3203)) are already
  merged, and the board image is a separate pull request. Until such an image
  is published, a board that needs its own devicetree or Wi-Fi driver will not
  get a working microSD or Wi-Fi from the family image.
