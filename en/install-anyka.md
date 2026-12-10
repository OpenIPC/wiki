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

## What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a **stable power source**. The last thing written is the bootloader, and an
  interruption there leaves the camera without one. A power bank is a good idea;
- a phone or a laptop to configure the camera over Wi-Fi.

## 1. Prepare the card

Copy these files to the card root, keeping the names:

```
uImage.ak3918av100              the kernel, with the board devicetree appended
rootfs.squashfs.ak3918av100     the root filesystem
u-boot-ak3918av100-nor.bin      the OpenIPC bootloader
env_migrate                     the flash script (one line)
ppsMmcTool.txt                  tells the vendor U-Boot to run env_migrate
```

`uImage`, `rootfs` and `u-boot` come from the release for your camera model —
the family image is fine for the vendor's reference board, while a camera with
its own devicetree (the oQo ICF001, for example) needs the image built for that
board. `env_migrate` and `ppsMmcTool.txt` are two short text files; the release
notes carry them ready to copy.

## 2. Flash

1. Insert the card, with the camera powered off.
2. **Hold the reset button**, apply power, keep holding for about five seconds.
3. Wait two to three minutes. The camera writes the kernel, then the root
   filesystem, then the bootloader, and reboots into OpenIPC.

The bootloader is written **last** on purpose: if the power goes away before
that step, the camera still has its original bootloader and the same card can
simply be used again.

Without the reset held, the vendor U-Boot ignores the card and boots whatever
is already in flash. That is the usual reason "nothing happened".

## 3. First boot

On the first start the camera has no network configured and raises its own
access point:

1. Connect to the `oQo-XXXX` Wi-Fi network (open, no password).
2. Open `http://192.168.4.1`.
3. Set the root password and the credentials of your home Wi-Fi, save.
4. Reboot the camera.

It joins your network and announces itself as `openipc.local`; if your network
does not resolve that name, take its address from the DHCP lease table of your
router.

## 4. Updates

```
sysupgrade -k -r
```

The camera fetches the image for its own model from the releases, verifies it
and writes the kernel and the root filesystem, keeping the settings. The
bootloader is not touched again.

## If something goes wrong

- **The camera does not appear on the network.** Connect UART to the board
  (115200 8N1) and watch the boot: the messages say whether the kernel started
  and whether the Wi-Fi driver found the module.
- **The camera does not boot at all.** Repeat step 2 with the same card: the
  OpenIPC bootloader also accepts a recovery image from the card.
- **There is no bootloader left** (power was lost while it was being written).
  The SPI NOR has to be programmed externally — a CH341/CH347 clip and the dump
  of your own camera's flash made *before* the installation (see
  [Backing up your stock firmware](backup-stock-firmware.md)).

## Notes

- Before you start, back up the stock flash: on these boards the vendor image is
  the only way to restore the original firmware, and it is not published.
- The family image carries the vendor reference board's devicetree. If your
  camera's microSD card or Wi-Fi module does not work after the installation,
  you are almost certainly running a family image on a board that needs its own;
  use the image built for your model.
