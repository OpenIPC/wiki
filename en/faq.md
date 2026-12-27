# OpenIPC Wiki
[Table of Content](../README.md)

Frequently Asked Questions
---------------------------

### I have a camera which is not on the list of supported devices. Will you make it work for me?

The short answer is no.

If you have the skills and desire to make OpenIPC to work on the new hardware, we can share the knowledge we have.
If not, get yourself a supported camera.

### How can I tell what hardware is inside the camera before I buy it?

Most of the time you can't. Especially if it is a cheap Chinese clone of a clone of a rebranded camera. 
For reputable name brands that go through certification of the hardware, there is a chance to look at the 
inside the camera in the certification documents. Look for the FCC ID on the camera's box or case
and then look it up in the [FCC ID database](https://fccid.io/).

### Differences between Lite and Ultimate

- QR code recognition support (basic), integrated into Lite in Builder firmware
- iptables support (firewall)
- ZeroTier tunnel support
- the Mosquitto command-line client, on most Ultimate images and some Lite ones. Majestic's own [Home Assistant support over MQTT](majestic-mqtt.md) is in both and does not need it
- WiFi support (there are no drivers for network cards), integrated into Lite in Builder firmware
- lame (mp3) and libwebsockets support
- the full Mozilla set of root certificates (Lite keeps the CAs most sites use, see below)

$\color{red}{\text{We always recommend using only Lite firmware with 8M}}$

#### HTTPS to a site Lite does not trust

To save flash, Lite ships only the root certificates of the CAs that issue for most public sites:
Let's Encrypt, Sectigo, DigiCert, GlobalSign, Google, Amazon, GoDaddy and a few others ([full list](https://github.com/OpenIPC/firmware/blob/master/general/scripts/ca-bundle-lite.keep)). GitHub
(sysupgrade), openipc.org, Telegram, Max, ntfy, Slack and Discord are all covered. If `curl` to some
other server fails with `curl: (60) mbedTLS: The certificate is not correctly signed by the trusted CA`,
append that server's root CA to the bundle:

```sh
cat my-root-ca.pem >> /etc/ssl/certs/ca-certificates.crt
```

The edited copy lives on the overlay and hides the bundle of every later firmware update until you
delete it (`rm /overlay/root/etc/ssl/certs/ca-certificates.crt`, then reboot). Append only a
valid PEM certificate: majestic reads the same file and will not start if it cannot parse one.

### What is the difference between Firmware and Builder repositories?

The Firmware repository is the basis of the OpenIPC project and contains universal basic configurations for 
devices, regardless of the device manufacturer and usually contains many drivers for sensors, i.e. it is universal.

The Builder repository is a system that uses the basic Firmware repository when assembling firmware, while 
adding profiles for specific devices from manufacturers and usually already has presets for all GPIOs, 
contains the necessary WiFi drivers and contains only those sensor drivers that are used in a given model.

### How to strip U-Boot Image wrapper header from a binary image

Sometimes vendor's firmware consists of binary images intended
for use with U-Boot image loader and prepended with headers in
[U-Boot Image wrapper format](https://formats.kaitai.io/uimage/).
The header should be stripped off before you can use such an image
as a raw binary file. Here's how you can strip the first 64 bytes
from a file:

```bash
dd if=inputfile.img of=outputfile.bin bs=64 skip=1
```

alternatively

```bash
tail -c +65 inputfile.img > outputfile.bin
```

### How to get into bootloader shell?

[There is a handful of ways to get access to a locked bootloader shell](help-uboot.md#bypassing-password-protected-bootloader)

### How to reset camera settings from U-Boot

Sometimes improper settings make the camera unstable to the point where it is
impossible to log in or not enough time before rebooting to fix the settings.
Here's how to erase the settings partition (the overlay) of a NOR camera right
from the bootloader shell, to bring the camera back to its pristine state. You
need a [serial console](serial_pins_uart.md).

**There is no fixed address to erase.** The settings start wherever the installed
firmware ends ([NOR split layout](nor-split-layout.md)), so the address differs
between builds. The `sf erase 0x750000 ...` and `sf erase 0xd50000 ...` commands
found in older guides are for a retired layout: on a current camera they can
erase a part of the root filesystem, and it then stops with a kernel panic.

1. Let the camera boot with the console open, and find the line where the kernel
   prints the settings partition:

   ```
   0x0000007a0000-0x000000800000 : "rootfs_data"
   ```

   The first number is where it starts, the second where it ends.
2. Restart the camera and press Ctrl-C to get into the bootloader shell.
3. Erase from the start, for the length of the partition: the end minus the
   start, here `0x800000 - 0x7a0000 = 0x60000`. Use the numbers **your** camera
   printed, and read them again after every upgrade:

   ```
   sf probe 0; sf erase 0x7a0000 0x60000; reset
   ```

If the kernel prints no such line, or does not start at all, install the firmware
again: [writing the image from U-Boot](nor-split-layout.md#writing-the-image-from-u-boot)
erases the settings too.

A camera that still gives you a shell needs none of this: run `firstboot`.

### How to sign in into camera via SSH?

`ssh root@<camera_ip_address>`

A camera that has not been set up has no password. The first interactive login asks you to
choose one and only then gives you a shell; after that, use the password you chose. Send no
password at all on that first login — `12345` no longer exists, and a factory reset puts the
camera back into that state. See
[Factory reset and the unclaimed camera](first-boot.md).

### How to sign in into camera Web UI?

Open http://<camera_ip_address>. A camera that has not been set up has no password and
streams nothing until it has one, so it asks you to choose one straight away — there is
nothing to sign in with before that. Afterwards, sign in as _root_ with the password you chose.

__Please note, this is also your ssh root password, and what RTSP checks!__

ONVIF accepts it from clients sending HTTP Basic or WSSE PasswordText. Clients that
authenticate with a digest need `onvif.password` set separately — see
[Web interface](web-interface.md).

### How to reset password for SSH/Web UI?

The password is kept with the rest of the settings, so it is reset by erasing
them all. Connect a UART adapter and follow
[How to reset camera settings from U-Boot](#how-to-reset-camera-settings-from-u-boot).
The camera then has no password and asks you to choose one, see
[Factory reset and the unclaimed camera](first-boot.md).

### How to connect to camera with SSH using keys / no password 

See separate wiki page [here](sshusingkeys.md)

### How to find information about the camera hardware and software?

Sign in on camera via `ssh` and run `ipctool`.

### I don't see ipctool on camera. Why?

You don't see it because initially it is not there, but there is a shell
command of the same name.

_(Since it's a shell command, it won't work from Web Console in web UI.
Sign in to the camera via SSH and run the command in there.)_

When you run this command, the latest available version of `ipctool` utility
gets downloaded into `/tmp/` directory and runs from there. Since the utility
resides in `/tmp/`, it won't survive a reboot, thus won't take any useful space
on the camera afterwards.

If you need to know what is in the command, search for `ipctool` in the
`/etc/profile` file.

### Replace the bootloader from Linux

Commands are executed separately by each line with a wait for the end of execution.
The full name of the replacement bootloader and its availability can be checked [here][3]

Before running the commands, don't forget to enter the correct bootloader name!

```
FILE=u-boot-SOC-TYPE.bin
curl -k -L https://github.com/OpenIPC/firmware/releases/download/latest/${FILE} -o /tmp/${FILE}
flashcp -v /tmp/${FILE} /dev/mtd0
flash_eraseall /dev/mtd1
```

Save wireless credentials:
```
FILE=/usr/share/openipc/wireless.sh
echo "#!/bin/sh" > ${FILE}
echo "fw_setenv wlandev $(fw_printenv -n wlandev)" >> ${FILE}
echo "fw_setenv wlanssid $(fw_printenv -n wlanssid)" >> ${FILE}
echo "fw_setenv wlanpass $(fw_printenv -n wlanpass)" >> ${FILE}
chmod 755 ${FILE}
```

### How to update ancient OpenIPC firmware?

Commands are executed separately by each line with a wait for the end of execution.
The first command updates a utility whose algorithm was changed in February 2023. 
If you need to update the utility on T31 processors, please add the -mips suffix to the URL of the downloaded utility.
The other commands download the current `sysupgrade` and run it. It updates the firmware itself,
moves the camera to the [NOR split layout](nor-split-layout.md), and erases the settings (`-n`).

```
curl -L -o /tmp/ipcinfo https://github.com/OpenIPC/ipctool/releases/download/latest/ipcinfo && chmod +x /tmp/ipcinfo; /tmp/ipcinfo -csF
curl -L -o /tmp/sysupgrade https://raw.githubusercontent.com/OpenIPC/firmware/master/general/overlay/usr/sbin/sysupgrade
chmod +x /tmp/sysupgrade
/tmp/sysupgrade -k -r -n
```

### Is it possible to switch from “lite” to “ultimate” via “Over the Air”?

Yes, on a camera with 16 MB of NOR flash, with `sysupgrade`. It keeps your settings. See
[Moving between lite and ultimate without a UART](lite-ultimate-migration.md).

Do not write a `rootfs.squashfs` to `/dev/mtd3` and `/dev/mtd4` by hand, as older guides
suggested. Those numbers belong to a retired layout: today they are other partitions, and
the camera will not boot.

### How to dump full firmware to an NFS share

This could work if you are lucky, you gained access into Linux shell on stock
firmware, and it does support NFS mounting:

```bash
fw=$(mktemp -t)
nfs=$(dirname $fw)/nfs
mkdir -p $nfs
mount -t nfs -o tcp,nolock 192.168.1.123:/path/to/nfs/share $nfs
cat /dev/mtdblock? > $fw
mv $fw ${nfs}/firmware_full.bin
```

Make sure to use your own IP address and path to the NFS share!

### How to find original MAC address in a firmware dump

```bash
strings dumpfile.bin | grep ^ethaddr
```

### How to build an image and firmware components ?

Ready full images for many SoCs are in the
[image release](https://github.com/OpenIPC/firmware/releases/tag/image), and
[openipc.org](https://openipc.org/supported-hardware/) builds one for your SoC.

To make one yourself, for TFTP or a programmer, you need two files:
- the U-Boot bootloader for your SoC
- `firmware.bin.<soc>` from the firmware package (`...-nor-split.tgz`). It holds the kernel and
  the root filesystem in one image, see [NOR split layout](nor-split-layout.md)

You can use the full build script from the Firmware archive:
https://raw.githubusercontent.com/OpenIPC/firmware/refs/heads/master/general/scripts/repack_firmware.sh

Or its simplified copy with an example here:

```bash
#!/bin/sh

uboot=u-boot-ssc338q-nor.bin      # Get from https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ssc338q-nor.bin
firmware=firmware.bin.ssc338q     # Get from https://github.com/OpenIPC/builder/releases/download/latest/ssc338q_fpv_openipc-urllc-aio-nor-split.tgz
flash=16                          # Size of the flash chip in MB: 8 or 16
output=fullflash-openipc-ssc338q-openipc-fpv-nor.bin

dd if=/dev/zero bs=1M count=${flash} status=none | tr '\000' '\377' > ${output}
dd if=${uboot} of=${output} bs=1K seek=0 conv=notrunc status=none
dd if=${firmware} of=${output} bs=1K seek=320 conv=notrunc status=none
```

320 KB (`0x50000`) is where the firmware starts on nearly every SoC. The few that differ are
listed in [NOR split layout](nor-split-layout.md#where-the-firmware-starts).

### How to restore kernel or root file system from SD card ?

This needs a camera with the current OpenIPC U-Boot (`u-boot-<soc>-nor.bin`), on a SoC whose U-Boot
can read SD cards. It **erases the settings**.

1. Format the card as FAT32.
2. Copy `firmware.bin.<soc>` to it, from your SoC's `...-nor-split.tgz` package. Keep the name as it is.
3. Create a text file `script.txt` beside it with these two lines:

   ```
   run srcmmc
   run fwupd
   ```

4. Insert the card and power the camera on. At startup the bootloader finds `script.txt` and runs it,
   and `fwupd` writes the firmware. Do not power off while it is writing.
5. **Remove the card once the camera has started.** The script runs at every power-on, so with the
   card left in, the camera is flashed again and loses its settings each time.

The script can hold any other U-Boot commands, one per line, for example to set Wi-Fi variables
(`setenv ...` and then `saveenv`).

### Majestic

#### How to get a memory dump for debugging?

Nothing needs enabling. When Majestic crashes it saves a dump of its own in `/etc/crash`
(keeping the one before it too), and the web interface then shows a banner leading to
the crash report, where **Send to OpenIPC** passes the dumps on for analysis and
a **download** link beside each gives you the file.

#### Camera image has a pink tint

You need to specify GPIO pins to control the infrared filter.
Settings for some cameras can be found in [this table][1].

If your camera is not in that table, **how you find the pins depends on which
firmware is on the camera right now**, because the two routes work for opposite
reasons.

##### Already running OpenIPC

Open **Settings → Pins** in the web interface and press *Which pins move the
day/night filter?*. The camera drives pads itself and watches its own picture for
the filter to move, then hands the pair it finds to **Day / Night** with the Save
bar up. It needs daylight — at night nothing looks like it moved.

**If it finds nothing, one pad may be the reason.** This hunt drives pads in
pairs, because the usual filter is an H-bridge across two of them — so it cannot
actuate a filter wired to a *single* pad, and on such a board it runs to the end
and reports nothing. The board table tells you which kind you have: a row with
both an IRCUT1 and an IRCUT2 is a two-pad bridge, a row with only IRCUT1 is a
single-pad filter. For a single pad, set it by hand on **Day / Night**, turn on
`Single IRcut is inverted` if the picture is backwards, and let **Test the
filter** adjudicate.

[Finding out what a pin is wired to][4] covers the rest: what the camera refuses
to drive and why, how to recover if a pad does take it down, and the second hunt
for everything that is not a filter — a wireless card, a card slot, a second
network port.

`ipctool gpio scan` is **not** the tool for this case; see below for why.

##### Still on the stock firmware

`ipctool gpio scan` is the cheapest answer there is, and it stops working the
moment you convert the camera: it recognises the filter pads because the stock
application leaves them configured as driven outputs, and after conversion
nothing has claimed them and that evidence is gone. **So do this before you
flash, if you still can.**

You will need to download the [ipctool utility][2] to the camera yourself using
any tools available in the system: wget, curl, tftp etc.

For example, download the ipctool utility to TFTP server on the local network,
then download it to the camera:

```bash
tftp -g -r ipctool -l /tmp/ipctool 192.168.1.1
chmod +x /tmp/ipctool
/tmp/ipctool
```

If the camera has access to the internet, you can try to mount a public NFS
sharing and run the utility from it, without downloading to the camera:

```bash
mkdir -p /tmp/utils
mount -o nolock 95.217.179.189:/srv/ro /tmp/utils/
/tmp/utils/ipctool
```

After the utility is downloaded to the camera, run the `ipctool gpio scan`
command in the terminal and open-close the camera lens a couple of times with
your palm. Covering the lens is what makes the stock application switch the
filter, and the pads it drives while doing so are what the scan reports — without
it there is nothing for the scan to see.

Watch the output of ipctool to determine the pins responsible for controlling
the IR filter curtain.

Enter the values obtained in the settings for the night mode Majestic. If the
pink tint still persists, you may need to enable sensor signal inversion.

Don't forget to add the camera model and found GPIO values to the table! It
helps the next person, and the filter hunt reads that table too — it tries the
pairs recorded for your SoC first.

> On a camera that is already converted, `ipctool` is still worth having for
> other questions: the OpenIPC firmware downloads it to `/tmp` on its own the
> first time `ipctool` is invoked, and `ipctool reginfo` prints every pad with
> its current function marked.

#### Is it possible to display the data for setting the auto focus of lenses
instead of the current sample_af in the standard /metrics?

No, this is a difficult algorithm, it does not have a sense to run it this way.

#### Copy files from Linux system to camera

Sometimes you need to transfer files to the camera. In addition to the above
method using NFS (Network File System) you can use the standard Linux `scp`
command to copy files over an SSH connection:
```bash
scp ~/myfile root@192.168.1.65:/tmp/
```
This command will copy `myfile` from the home directory to the `/tmp/`
directory on the camera.

On recent Linux systems the following error may occur:
```console
sh: /usr/libexec/sftp-server: not found
scp: Connection closed
```
In this case, add `-O` option to the command:
```bash
scp -O ~/myfile root@192.168.1.65:/tmp/
```

On a camera nobody has claimed yet, `scp` is refused before any of that: a file
copy cannot ask you for a password, so it is turned away with a message saying
to log in interactively first. See
[Factory reset and the unclaimed camera](first-boot.md).

[1]: https://openipc.org/wiki/en/gpio-settings.html
[2]: https://github.com/OpenIPC/ipctool/releases/download/latest/ipctool
[3]: https://github.com/OpenIPC/firmware/releases/tag/latest
[4]: https://openipc.org/wiki/en/finding-a-gpio.html
