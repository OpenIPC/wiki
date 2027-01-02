# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Rollei IPC-88 (Anyka AK3918EV330)
=================================================

This page is about the **Rollei IPC-88**, an indoor pan/tilt camera (PCB
JSOA301_V2.0): Anyka **AK3918EV330** (marked AK3918EN080 V330L), 64 MB of RAM,
8 MB of SPI NOR, a CVSENS CV2003 sensor, ATBM603x Wi-Fi on USB, a microSD slot
and no Ethernet. The script below checks the flash partitions of this camera
and stops on any other. Do not carry it over to another board.

The stock firmware runs a script called `update.nor.sh` from the microSD card.
That script writes OpenIPC's U-Boot, and U-Boot then writes the kernel and the
root filesystem from the same card. No soldering and no TFTP server.

> [!WARNING]
> **Read this before you install.**
>
> - **If the power fails while U-Boot is written, or U-Boot does not start,
>   only an SPI programmer brings the camera back.** Use a stable supply.
> - **Keep the backup.** The vendor does not publish the stock firmware. The
>   backup also holds your Wi-Fi password and the camera's keys: do not share it.

## What you need

- a microSD card formatted FAT32;
- a computer with `mkimage` (package `u-boot-tools`).

## 1. Prepare the card

Download the 8 MB image for this camera from the
[AK3918EV330 page](https://openipc.org/cameras/vendors/anyka/socs/ak3918ev330),
under "Images for one camera model": `rollei-ipc88`. **Do not take the general
AK3918EV330 image:** it does not know this board's wiring, and without Wi-Fi the
camera cannot be reached.

Split the image into the boot area and the firmware:

```
mkdir -p card/openipc
IMG=openipc-ak3918ev330-nor-lite-rollei-ipc88-8mb.bin
dd if=$IMG of=card/openipc/boot320.bin bs=64k count=5
dd if=$IMG of=firmware.bin bs=64k skip=5
mkimage -A arm -T firmware -C none -a 0x50000 -d firmware.bin card/firmware.ak3918ev330.img
cd card && md5sum openipc/boot320.bin firmware.ak3918ev330.img > openipc/MD5SUMS
```

Save this script as `update.nor.sh` in the card's root, with Unix line endings:

<details>
<summary>update.nor.sh</summary>

```sh
#!/bin/sh
# Rollei IPC-88: install OpenIPC from the microSD card. The stock firmware runs
# /mnt/update.nor.sh as root. Without openipc/FLASH-YES on the card this only
# backs up and checks.
SD=/mnt; O=$SD/openipc; S=$O/backup; T=/tmp/oi; L=$O/log.txt
mv $SD/update.nor.sh $SD/update.nor.sh.done || exit 0
mkdir -p $S $T
log() { echo "$(cut -d' ' -f1 /proc/uptime) $*" >> $L; sync; }
stop() { log "STOPPED: $*. Nothing was written."; exit 0; }
sum() { md5sum "$1" | cut -d' ' -f1; }

(
log "start"
# 1. Only this camera: the partitions and the boot header must match
i=0
for g in 00032000 00001000 00001000 0000b000 00184000 001f0000 00027000 00426000; do
  grep -q "^mtd$i: $g " /proc/mtd || stop "mtd$i is not of size $g"
  i=$((i+1))
done
dd if=/dev/mtd0 of=$T/head bs=4 skip=1 count=2 2>/dev/null
[ "$(cat $T/head)" = ANYKAH3B ] || stop "the boot header is not ANYKAH3B"

# 2. The files on the card
[ "$(wc -c < $O/boot320.bin)" -eq 327680 ] || stop "boot320.bin is missing or of the wrong size"
(cd $SD && md5sum -c openipc/MD5SUMS >> $L 2>&1) || stop "a checksum on the card is wrong"

# 3. A full backup, read twice
rm -f $S/full.bin $S/MD5SUMS
for i in 0 1 2 3 4 5 6 7; do
  cat /dev/mtd$i > $S/mtd$i.bin || stop "mtd$i not backed up"
  sync
  a=$(sum /dev/mtd$i); b=$(sum $S/mtd$i.bin)
  # mtd6 is CONFIG and may change while the camera runs
  [ "$a" = "$b" ] || [ $i = 6 ] || stop "the backup of mtd$i differs"
  cat $S/mtd$i.bin >> $S/full.bin; echo "$b  mtd$i.bin" >> $S/MD5SUMS
done
sync
[ "$(wc -c < $S/full.bin)" -eq 8388608 ] || stop "full.bin is not 8 MB"
echo "$(sum $S/full.bin)  full.bin" >> $S/MD5SUMS
log "backup complete"

# Read the write protection: with any part locked, do not begin
locked=
for i in 0 1 2 3 4; do
  f=$(cat /sys/class/mtd/mtd$i/flags 2>/dev/null); r=$(cat /sys/block/mtdblock$i/ro 2>/dev/null)
  log "mtd$i flags=$f ro=$r"
  [ $((${f:-0} & 0x400)) -ne 0 ] && [ "$r" = 0 ] || locked="$locked mtd$i"
done
[ -z "$locked" ] || stop "write-protected:$locked"
[ -f $O/FLASH-YES ] || stop "openipc/FLASH-YES is missing, only backed up and checked"
mv $O/FLASH-YES $O/FLASH-YES.used

# 4. Write. mtd0 last: its boot header is valid only once the rest is there.
cp $O/boot320.bin $T/b || stop "no room in RAM"
[ "$(sum $T/b)" = "$(sum $O/boot320.bin)" ] || stop "the copy in RAM is wrong"
# Each part: partition, start in boot320.bin, length (4 KB blocks)
part() { # part ACTION PARTITION START LENGTH
  case $1 in
  write) dd if=$T/b of=/dev/mtdblock$2 bs=4096 skip=$3 count=$4 conv=notrunc 2>/dev/null;;
  check)
    dd if=$T/b of=$T/want bs=4096 skip=$3 count=$4 2>/dev/null
    dd if=/dev/mtd$2 of=$T/have bs=4096 count=$4 2>/dev/null
    [ "$(sum $T/want)" = "$(sum $T/have)" ] || { log "mtd$2 does not match"; return 1; };;
  esac
}
all() { part $1 4 63 17 && part $1 3 52 11 && part $1 2 51 1 && part $1 1 50 1 && part $1 0 0 50; }
log "writing U-Boot, keep the power on"
for v in 1 2 3; do
  all write; sync
  if all check; then log "U-Boot written and read back (attempt $v), rebooting"; sleep 2; reboot; exit 0; fi
done
log "ERROR: U-Boot does not match after 3 attempts. Do NOT power off; write mtd0 to mtd4 back from the backup."
) &
```

</details>

Copy everything in `card/` to the card's root.

## 2. Back up

1. Put the card into the camera and power it on. Wait two minutes.
2. Power off and look at `openipc/log.txt` on the card. It has to end with
   `openipc/FLASH-YES is missing, only backed up and checked. Nothing was written.`
3. Copy `openipc/backup/` to a safe place. `full.bin` is the whole flash.

If the log ends with another `STOPPED` line, do not go on: the reason is in it.

## 3. Install

1. On the card, rename `update.nor.sh.done` back to `update.nor.sh` and create an
   empty file `openipc/FLASH-YES`.
2. Put the card in, power on and **do not cut the power**. The script backs up
   again, writes 320 KB, reads them back and reboots. U-Boot then writes
   `firmware.ak3918ev330.img` and starts OpenIPC.
3. When OpenIPC has started, power off, take the card out and **delete
   `firmware.ak3918ev330.img` from it**. The image covers the settings area too,
   so while the file is on the card, U-Boot writes the flash again at every
   power-on and your password and settings are lost.

## 4. Wi-Fi

Remove all other files from the card's root and put a file `script.txt` there:

```
setenv wlandev atbm603x-generic-usb
setenv wlanssid NAME
setenv wlanpass PASSWORD
saveenv
```

Start the camera with it once, then delete the file: the password is in it in
plain text. The image also has the QR scanner, see
[Wireless settings](wireless-settings.md#or-show-the-camera-a-qr-code).

Then open the camera's address in a browser, read the licence and set a password.

## Pan and tilt

The head homes itself at every power-on (about 30 seconds): it runs to its stops
and then to the middle. The preview page in the web interface has the buttons.
By hand it is `gpio-motors PAN TILT DELAY`, for example `gpio-motors 20 0 2`.
There are no end switches and the program knows no limits, so go in small steps.

## Back to the stock firmware

```
mkimage -A arm -T firmware -C none -a 0x0 -d full.bin original.ak3918ev330.img
```

Put this one file on an empty FAT32 card and power on. OpenIPC's U-Boot writes
the whole flash back. The same warning about the power applies.
