# OpenIPC Wiki
[Table of Content](../README.md)

Installation on Moes WCM-P52 (Anyka AK3918AV100)
=================================================

This guide covers the **Anyka AK3918AV100** variant of the Moes WCM-P52
(Tuya 4 MP indoor pan/tilt camera). The same model name is also sold with an
Ingenic T31 — that is a different SoC and a different OpenIPC port; check
`/proc/cpuinfo` or the stock firmware before flashing.

> [!WARNING]
> This installation method is experimental and has **not** been verified on a
> real WCM-P52 yet. The script itself has been checked offline only: the
> environment generation and the flash write plan were tested against the
> stock busybox (QEMU cannot model the stock firmware reading an SD card from
> Linux). Do not flash the camera without a way to recover it — a UART console
> (115200 8N1) or an external SPI programmer — and keep the backup: the script
> makes a full flash backup itself, into `p52-backup/` on the card, before the
> first write; copy that directory off the card.

## Hardware

| | |
|---|---|
| Model | Moes WCM-P52 (Tuya) — Anyka variant |
| SoC | Anyka AK3918AV100N, ARM926EJ-S, Linux 4.4.282 |
| RAM / flash | 64 MB / 8 MB SPI NOR |
| Sensor | SmartSens SC3336, 2-lane MIPI, I2C 0x30, reset GPIO 19, power-down GPIO 18 |
| Wi-Fi | AltoBeam ATBM6012B on USB (`007a:888b`), no separate power GPIO |
| microSD | MMC1, card detect GPIO 49, slot power GPIO 50 |
| IR-cut / light | IR-cut GPIO 65/66 (day: 66 high, 65 low); IR LED GPIO 2, white LED GPIO 55 |
| Status LEDs | green GPIO 26, red GPIO 58 (both active low) |
| Pan/tilt | two HZF-24BYJ48 steppers, GPIO 7/6/4/8 and 10/9/5/11, no limit switches |
| Audio | AK3918 codec (`ak_pcm`), speaker amplifier GPIO 69 active high |
| Button | GPIO 56 is a door-bell button in the stock application; the stock firmware has no factory-reset button |
| Ethernet | none |

## What you need

- a microSD card, 64 MB or larger, formatted FAT32;
- a stable power source — do not interrupt power while the camera writes the
  firmware (a power bank is a good idea);
- a recovery path in case something goes wrong: a UART console or an external
  SPI programmer — see [SPI flash chip interfacing](flash-chip-interfacing.md)
  and [Equipment for flashing](equipment-flashing.md).

The installation itself needs no disassembly, no TFTP and no UART: everything
is on the card, and the stock firmware starts the installation by itself.

## 1. Prepare the card

Format the card as FAT32 with an **MBR partition table and a single primary
partition** — a superfloppy (a card without a partition table) is better not
used: the stock system mounts the first partition at `/tmp/sdcard`. Do not
write anything to the device with `dd`: the card stays a plain FAT32 drive,
and it holds exactly four entries:

| Entry | What it is |
|---|---|
| `firmware.bin.ak3918av100` | the OpenIPC firmware — kernel and root filesystem in one image |
| `firmware.bin.ak3918av100.md5sum` | its md5 sidecar, next to the image |
| `u-boot-ak3918av100-nor.bin` | the OpenIPC U-Boot for NOR flash |
| `test_shell/install.sh` | the installation script — a plain text file you create |

Both firmware files come from the WCM-P52 profile image in the `latest`
release of [OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest):
download
[ak3918av100_lite_moes-p52-nor-split.tgz](https://github.com/OpenIPC/builder/releases/download/latest/ak3918av100_lite_moes-p52-nor-split.tgz),
unpack it and copy `firmware.bin.ak3918av100` and
`firmware.bin.ak3918av100.md5sum` to the root of the card.

`u-boot-ak3918av100-nor.bin` comes from the `latest` release of
[OpenIPC/firmware](https://github.com/OpenIPC/firmware/releases/tag/latest):
[u-boot-ak3918av100-nor.bin](https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ak3918av100-nor.bin).
Copy it to the card root as well. The script checks it before any write: the
image must fit the 0x40000 boot area and carry the load address the AV100
boot ROM starts from (`0x80DFFC00` at file offset `0x20`) — a wrong binary is
refused, not flashed.

The installation script is plain text. Create a directory named `test_shell`
in the card root and save the script below into it as `install.sh`:

- the file name is exactly `install.sh` — no `.txt` appended (Windows hides
  extensions; check in the file manager's address bar);
- save it with LF line endings (Unix), not CRLF;
- location: `test_shell/install.sh`, directly under the card root.

```sh
#!/bin/sh
#
# Moes P52 -- blob-free SD-card install via the stock test_shell mechanism.
#
# The stock firmware runs every file from /tmp/sdcard/test_shell/ as root
# ~5 s after boot (rootfs2/bin/check_test_shell.sh).  This script uses that
# to install OpenIPC.
#
# The SD card holds only these files:
#   firmware.bin.ak3918av100        split firmware  (7143424 B, builder release)
#   firmware.bin.ak3918av100.md5sum its md5 sidecar
#   u-boot-ak3918av100-nor.bin      OpenIPC U-Boot for NOR
#   test_shell/install.sh           this script (text, no embedded binaries)
#
# No blobs beyond those: the 64 KiB OpenIPC environment is generated ON THE
# CAMERA from the built-in defaults inside u-boot-ak3918av100-nor.bin
# (strings + awk CRC32), and every flash write is erase + dd + readback
# verify with stock and /tmp tools only.  No uImage, root.sqsh4, DTB, env
# binaries or envtool are needed or used.  The stock U-Boot worker finds
# none of its fixed update-file names on the card, boots as usual, and
# check_test_shell then runs this script.
#
# Two stages, one boot:
#   stage A (stock rootfs still intact):
#     marker check -> SD file checks -> /proc/mtd checks -> env generation
#     -> u-boot slice buffers built from the ACTUAL file size (every write
#     buffer exists and is size-checked before the first flash write)
#     -> full stock backup (mtd0..mtd8) to the SD -> runtime kit to /tmp
#     -> re-exec stage B detached (setsid) from /tmp.
#   stage B (interpreter, loader, libc, script -- all in /tmp tmpfs):
#     kill stock apps (app_watchdog FIRST) -> take over the hw watchdog ->
#     umount /etc/config and /usr -> write U-Boot (mtd0..mtd3 head), env
#     (mtd3 tail + mtd4 head), firmware (mtd4/mtd8/mtd7/mtd6), rootfs
#     (mtd5) LAST -> sync -> release the watchdog -> p52-done marker ->
#     reboot.
#
# Every flash write is erase+write+verify and can simply be re-run; the
# p52-done marker on the SD stops automatic re-runs once install completed.
# Log: /tmp/sdcard/p52-install.log (+ /dev/console).
# Backup: /tmp/sdcard/p52-backup/ (mtd0..mtd8 + MANIFEST.txt).
#

SD=/tmp/sdcard
LOG=$SD/p52-install.log
MARKER=$SD/p52-done
BKDIR=$SD/p52-backup
FW=$SD/firmware.bin.ak3918av100
FWMD5=$FW.md5sum
UB=$SD/u-boot-ak3918av100-nor.bin

FW_SIZE=7143424           # split firmware.bin, flashed at 0x50000
UBOOT_LOAD_LE="00fcdf80"  # bytes at file offset 0x20: load address 0x80DFFC00
ENV_SIZE=65536            # OpenIPC env: 4 B CRC32 + 65532 B data
ENV_DATA=65532

# stock partition table: idx  hex_size  dec_size  name  (offsets cumulative)
MTD_TABLE="0 00037000 225280 UBOOT
1 00001000 4096 ENV
2 00001000 4096 ENVBK
3 00010000 65536 DTB
4 00190000 1638400 KERNEL
5 00226000 2252800 ROOTFS
6 00064000 409600 CONFIG
7 00010000 65536 FACTORY
8 0038d000 3723264 APP"

# fixed PATH: /usr (= rootfs2) carries most applets used in stage A (awk, od,
# strings, md5sum, sha256sum, cmp, setsid, wc, head, printf); /bin (rootfs1)
# has dd, cat, grep, mkdir, mv, cp, date, df.  /usr is still mounted during
# stage A; stage B unmounts it and runs only /tmp tools through bb().
PATH=/bin:/sbin:/usr/bin:/usr/sbin
export PATH

# offline-test seams: the real paths on the camera, overridable in the harness
PROC_MTD=${PROC_MTD:-/proc/mtd}
SYS_MTD=${SYS_MTD:-/sys/class/mtd}

WROTE=0  # die() truth flag: set to 1 immediately before the first flash erase

log() {
    echo "p52-install: $*" >> "$LOG" 2>/dev/null
    echo "p52-install: $*" > /dev/console 2>/dev/null
}

die() {
    log "FATAL: $*"
    if [ "$WROTE" = "1" ]; then
        log "flash writes were ALREADY STARTED -- the stock system may be gone"
        log "do NOT count on the stock re-running test_shell on the next boot"
        log "keep the camera powered; inspect $LOG and $BKDIR"
        log "recovery: UART console, or an SPI programmer + the stock backup"
        log "(restore one partition: dd if=$BKDIR/mtdN.bin of=/dev/mtdN bs=4096)"
    else
        log "no flash writes were made -- the stock system is intact"
        log "retry: power-cycle; the stock re-runs test_shell while $MARKER is absent"
    fi
    # stage B diagnostics: stop feeding and disable the hw watchdog so the
    # camera is held for inspection instead of rebooting with half a state
    if [ -n "$WDTFEED" ]; then
        kill "$WDTFEED" 2>/dev/null
        echo V > /dev/watchdog 2>/dev/null
        log "watchdog stopped; the camera is held for diagnostics"
    fi
    exit 1
}

# ===========================================================================
# stage A: validate, generate env, back up, kit, detach into stage B
# ===========================================================================
if [ "$1" != "--run" ]; then

    mkdir -p "$SD" 2>/dev/null
    [ -f "$LOG" ] && mv -f "$LOG" "$LOG.1" 2>/dev/null
    : > "$LOG" 2>/dev/null || { echo "p52-install: cannot write $LOG" > /dev/console; exit 1; }
    log "=== Moes P52 SD install (test_shell) starting, pid $$ ==="

    if [ -f "$MARKER" ]; then
        log "marker $MARKER exists -- install already completed, doing nothing"
        exit 0
    fi

    # ------------------------------------------------------------ SD files
    [ -f "$FW" ]    || die "$FW not found"
    [ -f "$FWMD5" ] || die "$FWMD5 not found"
    [ -f "$UB" ]    || die "$UB not found"

    fsize=$(wc -c < "$FW")
    [ "$fsize" = "$FW_SIZE" ] || die "firmware size is $fsize, expected $FW_SIZE -- wrong file?"
    cd "$SD" || die "cannot cd $SD"
    md5sum -c "$FW.md5sum" >> "$LOG" 2>&1 || die "firmware md5 mismatch (md5sum -c failed)"

    usize=$(wc -c < "$UB")
    [ "$usize" -gt 200000 ] 2>/dev/null || die "u-boot too small ($usize B) -- wrong file?"
    [ "$usize" -le 262144 ] || die "u-boot does not fit 0x40000 ($usize B)"
    ubload=$(od -v -An -tx1 -j32 -N4 "$UB" | awk '{printf "%s%s%s%s", $1, $2, $3, $4}')
    [ "$ubload" = "$UBOOT_LOAD_LE" ] || die "u-boot load@0x20 is 0x$ubload, expected 0x80DFFC00 -- this image does not boot from the AV100 ROM"
    ubsha=$(sha256sum "$UB" | awk '{print $1}')
    log "u-boot: $usize B, load ok (0x80DFFC00), sha256 $ubsha"

    # ------------------------------------------------------------ /proc/mtd
    mtdchk() {
        # mtdchk <idx> <hex_size> <name>
        es=$(cat "$SYS_MTD/mtd$1/erasesize" 2>/dev/null)
        [ "$es" = "4096" ] || die "mtd$1 erasesize is $es, expected 4096 -- wrong camera"
        # /proc/mtd lines look like:  mtd0: 00037000 00001000 "UBOOT"
        got=$(awk -v i="mtd$1:" '$1 == i { print $2 }' "$PROC_MTD")
        [ "$got" = "$2" ] || die "mtd$1 size is 0x$got, expected 0x$2 ($3) -- wrong flash layout"
    }
    [ -r "$PROC_MTD" ] || die "no /proc/mtd"
    [ "$(grep -c '^mtd[0-9]*:' "$PROC_MTD")" = "9" ] || die "expected 9 mtd partitions, got $(grep -c '^mtd[0-9]*:' "$PROC_MTD")"
    mtdchk 0 00037000 UBOOT
    mtdchk 1 00001000 ENV
    mtdchk 2 00001000 ENVBK
    mtdchk 3 00010000 DTB
    mtdchk 4 00190000 KERNEL
    mtdchk 5 00226000 ROOTFS
    mtdchk 6 00064000 CONFIG
    mtdchk 7 00010000 FACTORY
    mtdchk 8 0038d000 APP
    log "flash layout: 9 partitions, erasesize 4096, sizes match the stock P52 table"

    # ------------------------------------------------- u-boot slice buffers
    # The u-boot write plan depends on the actual file size: mtd0..mtd2 take
    # the file up to their partition size, the remainder goes to the mtd3
    # head (0x39000..usize, at most 0x7000 before the env at 0x40000).  All
    # buffers are built and size-checked HERE -- a size surprise must never
    # surface after the first flash write.  Each buffer is 0xFF-padded to a
    # 4K boundary (erase granularity) and may be empty when the file is
    # shorter than its target region (the erase then leaves clean 0xFF).
    ubslice() { # ubslice <lo> <hi> <outfile>: ub[lo..min(hi, usize)) + 0xFF pad
        hi=$2
        [ "$usize" -lt "$hi" ] && hi=$usize
        len=$((hi - $1))
        [ "$len" -gt 0 ] || len=0
        blk=$((len / 4096))
        rem=$((len - blk * 4096))
        {
            if [ "$blk" -gt 0 ]; then dd if="$UB" bs=4096 skip=$(($1 / 4096)) count=$blk 2>/dev/null; fi
            if [ "$rem" -gt 0 ]; then dd if="$UB" bs=1 skip=$(($1 + blk * 4096)) count="$rem" 2>/dev/null; fi
            if [ "$rem" -ne 0 ]; then
                awk -v n="$(( (4096 - rem) / 4 ))" 'BEGIN{for(i=0;i<n;i++) printf "\377\377\377\377"}'
            fi
        } > "$3" || die "u-boot slice $3 failed"
        want=$(( ((len + 4095) / 4096) * 4096 ))
        [ "$(wc -c < "$3")" = "$want" ] || die "u-boot slice $3 is $(wc -c < "$3") B, expected $want"
        # independent content cross-check: re-read the same range in one dd
        # (no slice arithmetic) and compare md5 -- a wrong skip must never
        # reach the flash, the stage-B verify only proves flash == buffer
        chk=$(dd if="$UB" bs=4096 skip=$(($1 / 4096)) count=$(( ((len + 4095) / 4096) )) 2>/dev/null \
              | head -c "$len" | md5sum | awk '{print $1}')
        gotm=$(head -c "$len" "$3" | md5sum | awk '{print $1}')
        [ "$gotm" = "$chk" ] || die "u-boot slice $3 content mismatch -- refusing to flash"
    }
    ubslice 0      225280 /tmp/ub-mtd0.bin   # -> mtd0   @0 (file 0x00000..0x37000)
    ubslice 225280 229376 /tmp/ub-mtd1.bin   # -> mtd1   @0 (file 0x37000..0x38000)
    ubslice 229376 233472 /tmp/ub-mtd2.bin   # -> mtd2   @0 (file 0x38000..0x39000)
    ubslice 233472 262144 /tmp/ub-mtd3.bin   # -> mtd3 head (file 0x39000..usize)
    ub3buf=$(wc -c < /tmp/ub-mtd3.bin)
    [ "$ub3buf" -le 28672 ] || die "u-boot tail buffer is $ub3buf B -- does not fit mtd3 before the env (max 28672)"
    log "u-boot buffers built for usize=$usize: mtd0=$(wc -c < /tmp/ub-mtd0.bin) mtd1=$(wc -c < /tmp/ub-mtd1.bin) mtd2=$(wc -c < /tmp/ub-mtd2.bin) mtd3head=$ub3buf"

    # -------------------------------------------------------- generate env
    # The OpenIPC U-Boot carries its default environment as NUL-terminated
    # strings inside the binary.  Extract with stock tools: start at the
    # first default variable, keep every "name=value" line (bare names such
    # as board_name are legal entries too) until the first non-variable.
    log "generating the OpenIPC env from the built-in defaults in $UB"
    strings "$UB" > /tmp/uboot.strings
    awk '
        BEGIN { on = 0 }
        {
            if (!on) {
                if ($0 == "bootcmd=run bootflash") { on = 1; print }
                next
            }
            if ($0 ~ /^[A-Za-z_][A-Za-z0-9_]*=/) { print; next }
            if ($0 ~ /^[A-Za-z_][A-Za-z0-9_]*$/) { print; next }
            exit
        }
    ' /tmp/uboot.strings > /tmp/env.vars
    [ -s /tmp/env.vars ] || die "could not extract the default env from the u-boot binary"
    for key in '^bootcmd=' '^bootdelay=1$' '^bootargs=' \
               '^mtdparts=spi0\.0:256k\(boot\),64k\(env\),2048k\(kernel\),5120k\(rootfs\),7168k@0x50000\(firmware\),-\(rootfs_data\)$' \
               '^bootflash=' '^mtdids=' '^mtds=' '^kernaddr=0x50000$' '^rootaddr=0x250000$' \
               '^kernsize=0x200000$' '^rootsize=0x500000$' '^osmem=64M$'; do
        grep -Eq "$key" /tmp/env.vars || die "extracted env lacks /$key/ -- refusing to build a partial env"
    done
    nvars=$(wc -l < /tmp/env.vars)
    [ "$nvars" -ge 40 ] || die "only $nvars env variables extracted -- extraction is wrong"
    log "env: $nvars variables extracted, all mandatory keys present"

    # var blob: every line + NUL, then one extra NUL (end-of-list empty entry)
    : > /tmp/env-vars.bin
    while IFS= read -r line; do
        printf '%s\000' "$line" >> /tmp/env-vars.bin
    done < /tmp/env.vars
    printf '\000' >> /tmp/env-vars.bin

    # data = var blob + zero padding, exactly 65532 bytes
    dd if=/dev/zero of=/tmp/env-data.bin bs=$ENV_DATA count=1 2>/dev/null
    dd if=/tmp/env-vars.bin of=/tmp/env-data.bin bs=4096 conv=notrunc 2>/dev/null
    [ "$(wc -c < /tmp/env-data.bin)" = "$ENV_DATA" ] || die "env data is $(wc -c < /tmp/env-data.bin) B, expected $ENV_DATA"

    # CRC32 (zlib, little-endian) over the 65532 data bytes.  awk never sees
    # a NUL byte: the identical byte sequence is fed as text -- each line's
    # chars + one NUL per variable, one terminator NUL, then the zero padding.
    vsize=$(wc -c < /tmp/env-vars.bin)
    pad=$((ENV_DATA - vsize))
    CRCDUMP=$(awk -v pad="$pad" '
        function crc_init(   i, j, c) {
            for (i = 0; i < 256; i++) {
                c = i
                for (j = 0; j < 8; j++) {
                    if (and(c, 1)) c = xor(rshift(c, 1), 3988292384)
                    else c = rshift(c, 1)
                }
                TAB[i] = c
            }
        }
        function crc_upd(c, b) { return xor(rshift(c, 8), TAB[and(xor(c, b), 255)]) }
        BEGIN {
            ORD = ""
            for (i = 32; i <= 126; i++) ORD = ORD sprintf("%c", i)
            crc_init()
            crc = 4294967295
        }
        {
            n = length($0)
            for (i = 1; i <= n; i++) {
                k = index(ORD, substr($0, i, 1))
                if (k == 0) exit 9
                crc = crc_upd(crc, k + 31)
            }
            crc = crc_upd(crc, 0)
        }
        END {
            crc = crc_upd(crc, 0)
            for (i = 0; i < pad; i++) crc = crc_upd(crc, 0)
            crc = xor(crc, 4294967295)
            printf "%d %d %d %d\n", and(crc, 255), and(rshift(crc, 8), 255), \
                   and(rshift(crc, 16), 255), and(rshift(crc, 24), 255)
        }
    ' /tmp/env.vars)
    [ "$(echo "$CRCDUMP" | wc -w)" = "4" ] || die "CRC computation failed (empty or bad output)"
    read B0 B1 B2 B3 <<EOF
$CRCDUMP
EOF
    printf "\\$(printf '%03o' "$B0")\\$(printf '%03o' "$B1")\\$(printf '%03o' "$B2")\\$(printf '%03o' "$B3")" > /tmp/env-crc.bin
    cat /tmp/env-crc.bin /tmp/env-data.bin > /tmp/env-openipc-64k.bin
    [ "$(wc -c < /tmp/env-openipc-64k.bin)" = "$ENV_SIZE" ] || die "env file is $(wc -c < /tmp/env-openipc-64k.bin) B, expected $ENV_SIZE"
    # parse-back: strings over the data must reproduce the variable list
    strings /tmp/env-data.bin > /tmp/env-parseback.txt
    cmp -s /tmp/env.vars /tmp/env-parseback.txt || die "env parse-back differs from the extracted variables"
    log "env built: /tmp/env-openipc-64k.bin ($ENV_SIZE B = CRC32 LE + $nvars vars + zero padding)"

    # ------------------------------------------------------------ sd space
    avail=$(df -k "$SD" | awk 'NR==2{print $4}')
    [ "$avail" -ge 10240 ] 2>/dev/null || die "only ${avail} KiB free on the SD, need >= 10 MiB for the stock backup"

    # -------------------------------------------------------------- backup
    # Nothing has been written at this point: in the test_shell method the
    # stock U-Boot worker finds none of its fixed update-file names on the
    # card and boots as usual, so mtd0..mtd8 below are genuine stock contents.
    # Full 8 MiB backup completes before any kill or flash write.
    mkdir -p "$BKDIR" || die "cannot create $BKDIR"
    log "backup: reading mtd0..mtd8 to $BKDIR (stock is still intact)"
    off=0
    {
        echo "# Moes P52 -- full stock flash backup (8 MiB), taken by test_shell/install.sh"
        echo "# taken $(date) BEFORE any write: in the test_shell method nothing on the"
        echo "# flash is replaced before this backup, so mtd0..mtd8 are genuine stock."
        echo "# restore a partition from OpenIPC/UART:  dd if=mtdN.bin of=/dev/mtdN bs=4096"
        echo "# the MAC address lives in FACTORY (mtd7) and is overwritten by the install."
        echo "# idx offset    size     md5                              name"
    } > "$BKDIR/MANIFEST.txt"
    # set -- word-splits the table in the main shell: die and off both work
    set -- $MTD_TABLE
    while [ $# -ge 4 ]; do
        idx=$1; hsize=$2; dsize=$3; name=$4; shift 4
        dd if=/dev/mtd$idx of="$BKDIR/mtd$idx.bin" bs=4096 count=$((dsize / 4096)) 2>>"$LOG" \
            || die "backup read mtd$idx failed -- nothing has been written to flash"
        got=$(wc -c < "$BKDIR/mtd$idx.bin")
        [ "$got" = "$dsize" ] || die "backup mtd$idx is $got B, expected $dsize"
        md5=$(md5sum "$BKDIR/mtd$idx.bin" | awk '{print $1}')
        printf 'mtd%s 0x%06x %8s %s %s\n' "$idx" "$off" "$dsize" "$md5" "$name" >> "$BKDIR/MANIFEST.txt" \
            || die "cannot write $BKDIR/MANIFEST.txt (SD full or read-only?)"
        off=$((off + dsize))
    done
    [ "$off" = "8388608" ] || die "backup covered $off B, expected 8388608"
    sync
    log "backup: mtd0..mtd8 + MANIFEST.txt done (8388608 B)"

    # ---------------------------------------------------------- runtime kit
    # After the rootfs (mtd5) erase nothing from /bin or /lib may run: copy
    # the interpreter, loader, libc and mtd_debug to /tmp and re-exec.
    log "copying the runtime kit to /tmp (survives the rootfs erase)"
    cp /bin/busybox /tmp/busybox               || die "cp busybox"
    cp /lib/ld-uClibc.so.0 /tmp/ld-uClibc.so.0 || die "cp loader"
    cp /lib/libc.so.0 /tmp/libc.so.0           || die "cp libc"
    cp /bin/mtd_debug /tmp/mtd_debug           || die "cp mtd_debug"
    cp /bin/busybox /tmp/sh                    || die "cp sh (for telnetd -l)"
    for f in /tmp/busybox /tmp/ld-uClibc.so.0 /tmp/libc.so.0 /tmp/mtd_debug; do
        [ -s "$f" ] || die "runtime kit file $f is missing/empty"
    done

    cp "$0" /tmp/install.sh 2>/dev/null \
        || cp "$SD/test_shell/install.sh" /tmp/install.sh 2>/dev/null \
        || die "self-copy to /tmp/install.sh failed"
    [ -s /tmp/install.sh ] || die "self-copy is empty"

    # sanity: the kit must execute before we depend on it
    LD_LIBRARY_PATH=/tmp /tmp/ld-uClibc.so.0 /tmp/busybox true 2>>"$LOG" \
        || die "the /tmp runtime kit does not execute"

    log "stage A complete; detaching into stage B (flash phase)"
    setsid /tmp/ld-uClibc.so.0 /tmp/busybox sh /tmp/install.sh --run >> "$LOG" 2>&1 &
    log "stage B started, pid $!"
    exit 0
fi

# ===========================================================================
# stage B: everything below runs from /tmp through the explicit loader.
# NO /bin, /lib or /usr command may be used past this point.
# ===========================================================================

export LD_LIBRARY_PATH=/tmp
bb()  { /tmp/ld-uClibc.so.0 /tmp/busybox "$@"; }
mtd() { /tmp/ld-uClibc.so.0 /tmp/mtd_debug "$@"; }

[ -f "$MARKER" ] && { log "marker appeared between stages -- doing nothing"; exit 0; }
cd /tmp || die "no /tmp"
[ -f /tmp/env-openipc-64k.bin ] || die "/tmp/env-openipc-64k.bin is gone (reboot between stages?)"
[ "$(bb wc -c < /tmp/env-openipc-64k.bin)" = "$ENV_SIZE" ] || die "env file corrupted"
[ -x /tmp/busybox ] && [ -x /tmp/mtd_debug ] || die "runtime kit missing"

# ------------------------------------------------------------------- kills
# app_watchdog first: it reboots the camera when apps_main dies.  The stock
# updater (rootfs2/bin/ota) uses the same kill list.
log "killing stock applications (app_watchdog first; stock console output stops here)"
bb killall -9 app_watchdog 2>/dev/null
bb killall -9 syslogd klogd tcpsvd ftpd telnetd 2>/dev/null
bb killall -9 wpa_supplicant hostapd udhcpd 2>/dev/null
for pid in $(bb ps | bb grep /usr | bb grep -v grep | bb awk '{print $1}'); do
    kill -9 "$pid" 2>/dev/null
done

# the hw watchdog does NOT stop on an unexpected close (ak_top_wdt) -- take
# over feeding for the whole flash phase
(
    while :; do
        echo 1 > /dev/watchdog 2>/dev/null
        bb sleep 3
    done
) &
WDTFEED=$!
log "watchdog feeding taken over (pid $WDTFEED)"

# best-effort remote access for debugging (telnetd is a stock busybox applet,
# so /tmp/busybox provides it); the install continues headless on failure
bb telnetd -l /tmp/sh 2>>"$LOG" \
    || log "WARN: telnetd restart failed -- install continues headless"

# mtd6 (CONFIG) backs /etc/config and mtd8 (APP) backs /usr: erasing a
# partition under a live filesystem corrupts both, so a failed unmount is
# fatal and happens BEFORE the first erase.  Not mounted -> not an error.
if bb grep -q " /etc/config " /proc/mounts 2>/dev/null; then
    bb umount /etc/config 2>>"$LOG" \
        || die "/etc/config is mounted and umount failed -- not flashing under a live filesystem"
    log "umount /etc/config ok"
else
    log "/etc/config not mounted"
fi
if bb grep -q " /usr " /proc/mounts 2>/dev/null; then
    bb umount /usr 2>>"$LOG" \
        || die "/usr is mounted and umount failed -- not flashing under a live filesystem"
    log "umount /usr ok"
else
    log "/usr not mounted"
fi

# -------------------------------------------------------------- flash phase
# wr = erase + dd write (all writes are 4K-aligned in offset and length, as
# the ak_spiflash driver requires); vfy = readback through the char device
# + md5 comparison against the source slice.
wr() {
    # wr <mtdN> <erase_off> <erase_len> <file> <skip> <seek> <count>
    mtd erase /dev/$1 $2 $3 || die "erase $1 failed"
    bb dd if=$4 of=/dev/$1 bs=4096 skip=$5 seek=$6 count=$7 2>>"$LOG" || die "write $1 failed"
    bb sync
}
vfy() {
    # vfy <mtdN> <off> <len> <file> <skip> <count>
    mtd read /dev/$1 $2 $3 /tmp/vr.bin || die "readback $1 failed"
    want=$(bb dd if=$4 bs=4096 skip=$5 count=$6 2>/dev/null | bb md5sum | bb awk '{print $1}')
    got=$(bb md5sum /tmp/vr.bin | bb awk '{print $1}')
    [ "$want" = "$got" ] || die "verify failed on $1 at 0x$2 (read $got, want $want)"
    log "$1 @0x$2 ($3 B) written and verified"
}

log "================================================================="
log "POINT OF NO RETURN: the next write replaces the stock U-Boot."
log "Do NOT power off until this script reboots the camera."
log "================================================================="
bb sleep 2

# --- OpenIPC U-Boot over UBOOT/ENV/ENVBK + DTB head ------------------------
# Slice buffers were built from the ACTUAL file size in stage A; counts below
# derive from the buffers, never from a hardcoded size.  Re-check them here,
# before the first erase; each region is erased whole and then written with
# what it holds -- whatever a shorter file does not cover stays clean 0xFF.
#   mtd0 <- ub-mtd0.bin (file 0x00000..0x37000)
#   mtd1 <- ub-mtd1.bin (file 0x37000..0x38000; empty -> clean 0xFF)
#   mtd2 <- ub-mtd2.bin (file 0x38000..0x39000; empty -> clean 0xFF)
#   mtd3 head <- ub-mtd3.bin (file 0x39000..EOF; gap up to env 0x7000 = 0xFF)
ub0=$(bb wc -c < /tmp/ub-mtd0.bin)
ub1=$(bb wc -c < /tmp/ub-mtd1.bin)
ub2=$(bb wc -c < /tmp/ub-mtd2.bin)
ub3=$(bb wc -c < /tmp/ub-mtd3.bin)
[ "$((ub0 % 4096))" -eq 0 ] && [ "$ub0" -gt 0 ] && [ "$ub0" -le 225280 ] || die "bad ub-mtd0 buffer ($ub0 B)"
[ "$((ub1 % 4096))" -eq 0 ] && [ "$ub1" -le 4096 ] || die "bad ub-mtd1 buffer ($ub1 B)"
[ "$((ub2 % 4096))" -eq 0 ] && [ "$ub2" -le 4096 ] || die "bad ub-mtd2 buffer ($ub2 B)"
[ "$((ub3 % 4096))" -eq 0 ] && [ "$ub3" -le 28672 ] || die "bad ub-mtd3 buffer ($ub3 B)"
log "u-boot buffers re-checked: mtd0=$ub0 mtd1=$ub1 mtd2=$ub2 mtd3head=$ub3"
WROTE=1   # from the first erase on, die() tells the partial-flash truth

mtd erase /dev/mtd0 0 225280 || die "erase mtd0 failed"
bb dd if=/tmp/ub-mtd0.bin of=/dev/mtd0 bs=4096 skip=0 seek=0 count=$((ub0 / 4096)) 2>>"$LOG" \
    || die "write mtd0 failed"
bb sync
vfy mtd0 0 "$ub0" /tmp/ub-mtd0.bin 0 $((ub0 / 4096))

if [ "$ub1" -gt 0 ]; then
    mtd erase /dev/mtd1 0 4096 || die "erase mtd1 failed"
    bb dd if=/tmp/ub-mtd1.bin of=/dev/mtd1 bs=4096 skip=0 seek=0 count=$((ub1 / 4096)) 2>>"$LOG" \
        || die "write mtd1 failed"
    bb sync
    vfy mtd1 0 "$ub1" /tmp/ub-mtd1.bin 0 $((ub1 / 4096))
else
    mtd erase /dev/mtd1 0 4096 || die "erase mtd1 failed"
    log "mtd1 stays erased 0xFF (u-boot shorter than 0x38000)"
fi
if [ "$ub2" -gt 0 ]; then
    mtd erase /dev/mtd2 0 4096 || die "erase mtd2 failed"
    bb dd if=/tmp/ub-mtd2.bin of=/dev/mtd2 bs=4096 skip=0 seek=0 count=$((ub2 / 4096)) 2>>"$LOG" \
        || die "write mtd2 failed"
    bb sync
    vfy mtd2 0 "$ub2" /tmp/ub-mtd2.bin 0 $((ub2 / 4096))
else
    mtd erase /dev/mtd2 0 4096 || die "erase mtd2 failed"
    log "mtd2 stays erased 0xFF (u-boot shorter than 0x39000)"
fi
mtd erase /dev/mtd3 0 28672 || die "erase mtd3 head failed"
if [ "$ub3" -gt 0 ]; then
    bb dd if=/tmp/ub-mtd3.bin of=/dev/mtd3 bs=4096 skip=0 seek=0 count=$((ub3 / 4096)) 2>>"$LOG" \
        || die "write mtd3 (u-boot tail) failed"
    bb sync
    vfy mtd3 0 "$ub3" /tmp/ub-mtd3.bin 0 $((ub3 / 4096))
fi
[ "$ub3" -lt 28672 ] && log "mtd3 head gap before the env stays erased 0xFF (stock DTB bytes are unused by OpenIPC)"

# --- OpenIPC env (64K at flash 0x40000) ------------------------------------
#   mtd3 offset 0x7000 (erase 9 blocks) <- env blocks 0..8
#   mtd4 offset 0      (7 blocks)       <- env blocks 9..15
# CONFIG_ENV_APPEND is not set: a partial env would replace the defaults
# wholesale, so the full generated 64K is mandatory.
mtd erase /dev/mtd3 28672 36864 || die "erase mtd3 (env head) failed"
bb dd if=/tmp/env-openipc-64k.bin of=/dev/mtd3 bs=4096 skip=0 seek=7 count=9 2>>"$LOG" || die "env write mtd3 failed"
bb sync
vfy mtd3 28672 36864 /tmp/env-openipc-64k.bin 0 9
mtd erase /dev/mtd4 0 1638400 || die "erase mtd4 failed"
bb dd if=/tmp/env-openipc-64k.bin of=/dev/mtd4 bs=4096 skip=9 seek=0 count=7 2>>"$LOG" || die "env write mtd4 failed"
bb sync
vfy mtd4 0 28672 /tmp/env-openipc-64k.bin 9 7
log "env: 64K written and verified at flash 0x40000..0x50000"

# --- firmware.bin (7143424 B = 1744 blocks) at flash 0x50000..0x720000 -----
#   mtd4 blocks  7..399  <- file blocks    0..392   (after the env head)
#   mtd8 blocks  0..684  <- file blocks 1059..1743   (tail 0xE0000 stays 0xFF: rootfs_data)
#   mtd7 blocks  0..15   <- file blocks 1043..1058   (FACTORY; the MAC is in the backup)
#   mtd6 blocks  0..99   <- file blocks  943..1042
#   mtd5 blocks  0..549  <- file blocks  393..942   (the RUNNING root: LAST)
bb dd if="$FW" of=/dev/mtd4 bs=4096 skip=0 seek=7 count=393 2>>"$LOG" || die "firmware write mtd4 failed"
bb sync
vfy mtd4 28672 1609728 "$FW" 0 393
wr  mtd8 0 3723264 "$FW" 1059 0 685;  vfy mtd8 0 2805760 "$FW" 1059 685
wr  mtd7 0 65536   "$FW" 1043 0 16;   vfy mtd7 0 65536   "$FW" 1043 16
wr  mtd6 0 409600  "$FW" 943 0 100;   vfy mtd6 0 409600  "$FW" 943 100

# the running root goes last: past this erase only /tmp and the SD exist
wr  mtd5 0 2252800 "$FW" 393 0 550;   vfy mtd5 0 2252800 "$FW" 393 550

# ------------------------------------------------------------------- finish
bb sync
kill "$WDTFEED" 2>/dev/null
echo V > /dev/watchdog 2>/dev/null || log "WARN: watchdog V-close failed (reboot handles it)"
echo "installed $(bb date)" > "$MARKER" 2>>"$LOG" || log "WARN: could not create $MARKER"
log "install complete: OpenIPC U-Boot + env + split firmware written and verified"
log "stock backup: $BKDIR (incl. FACTORY/mtd7 with the MAC); log: $LOG"
log "rebooting into OpenIPC; expect its failsafe AP or its own network config"
bb sync
bb sleep 1
bb reboot -f || log "WARN: reboot command failed -- power-cycle manually"
exit 0
```

Leave at least 10 MiB free on the card: before the first write the script
saves a complete flash backup into `p52-backup/` (8 MiB) next to its log.

**Add nothing else to the card.** The stock U-Boot worker of the P52 looks
only for its fixed update-file names (`uImage`, `root.sqsh4`, `usr.sqsh4` and
a DTB) and flashes whatever it finds into its fixed slots.
With none of them on the card it replaces nothing and the stock firmware
boots as usual — about five seconds after start the stock `check_test_shell`
service runs every file from `test_shell/` as root, and that is what starts
the installation. This is also why the backup it makes is complete: when the
script reads the flash, nothing on it has been replaced yet. A missing,
misnamed or wrong-sized file does not break anything either: the script
checks everything before the first write and refuses to run, leaving the
stock system intact.

<details>
<summary>What the script does and why this way</summary>

**Why `test_shell` and not an installer image.** The stock U-Boot worker of
the P52 updates the camera blindly: on every boot it looks for its fixed
update-file names (`uImage`, `root.sqsh4`, `usr.sqsh4`, a DTB) and writes
each one it finds into its fixed flash slot — four slots in total. An
installer kernel and rootfs on the card would therefore replace the stock
DTB/KERNEL/ROOTFS slots before the installer could even run. Unlike the oQo
ICF001, whose vendor U-Boot runs a card script through `ppsMmcTool.txt` and a
held reset button, the P52 worker has no such hook — but the stock Linux
runs every file from `test_shell/` on the card as root about five seconds
after boot (the vendor's own `check_test_shell.sh` service). So the card
carries only the release files and one text script, which the stock system
starts itself, with full rights.

**Why there is no environment file on the card.** The 64 KiB OpenIPC
environment is generated on the camera: the script extracts the default
environment strings built into `u-boot-ak3918av100-nor.bin` (`strings`),
checks the mandatory keys (`bootcmd`, `mtdparts`, addresses, sizes) and
computes the CRC32 with the stock `awk`. A binary env file on the card could
go stale and mismatch the U-Boot build; an environment generated on the spot
always matches it.

**Why the backup is complete.** Because the stock worker finds nothing to
flash, the stock system boots unchanged, and the script reads all nine
partitions — `mtd0`–`mtd8`, the whole 8 MiB chip — into `p52-backup/` before
the first erase, recording the md5 of each one in `MANIFEST.txt`.

**What is written where** (the 8 MiB NOR):

- the OpenIPC U-Boot, from `0x0` to the end of the file (`0x3D72C` bytes for
  the released image), over the stock UBOOT/ENV/ENVBK partitions and the head
  of DTB (mtd3); whatever the file does not cover, including the gap before
  the environment, stays erased 0xFF. The stock partition table is not
  changed and no second reboot is needed;
- the OpenIPC environment, 64 KiB at `0x40000`–`0x50000` (the tail of mtd3
  and the head of mtd4); the full 64 KiB is written, because the OpenIPC
  U-Boot replaces its whole built-in default environment with what it reads
  from flash;
- `firmware.bin.ak3918av100` (7 143 424 bytes) at `0x50000`–`0x720000`,
  across mtd4/mtd8/mtd7/mtd6, with the running root filesystem (mtd5) erased
  and written last — past that erase only `/tmp` and the card exist. The tail
  of the chip above the image, `0x720000`–`0x800000`, stays erased 0xFF: that
  is `rootfs_data`, the writable overlay of OpenIPC. The MAC address lives in
  FACTORY (mtd7); the installation overwrites it, and the original MAC is in
  `p52-backup/mtd7.bin`.

Every write is erase + write + readback verify, chunk by chunk, and every
buffer is built and size-checked before the first erase — a size surprise
cannot surface in the middle of writing.

</details>

## 2. Install OpenIPC

1. Power the camera off, insert the prepared card and apply power. Do not hold
   any button: there is no reset button, and neither telnet nor UART is needed
   for the installation.
2. The stock firmware starts as usual; about five seconds later the stock
   service runs `test_shell/install.sh` as root, and the script:
   - checks the card files (sizes, md5) and the flash layout in `/proc/mtd`;
   - generates the 64 KiB OpenIPC U-Boot environment on the camera, from the
     built-in default environment inside `u-boot-ak3918av100-nor.bin`
     (`strings` plus an `awk` CRC32) — no environment file is downloaded;
   - saves a full backup of `mtd0`–`mtd8` into `p52-backup/` on the card,
     with a `MANIFEST.txt`;
   - copies a small runtime kit into `/tmp`, stops the stock applications and
     the hardware watchdog, unmounts `/usr` and `/etc/config`;
   - writes the OpenIPC U-Boot over the stock partitions (mtd0, mtd1, mtd2
     and the head of mtd3), without changing the partition table;
   - writes the environment to `0x40000`–`0x50000`, then
     `firmware.bin.ak3918av100` from `0x50000` (mtd4, mtd8, mtd7, mtd6, and
     the running root filesystem mtd5 last), verifying every chunk by
     readback;
   - syncs, releases the watchdog, leaves a `p52-done` marker on the card and
     reboots the camera.

   Everything is logged to `p52-install.log` on the card and to the console.
3. Do not interrupt power and do not remove the card until the camera reboots
   into OpenIPC — writing takes a few minutes.
4. When OpenIPC has started, remove the card. The `p52-done` marker makes a
   repeated run do nothing, but it is better not to keep the card inside.

## 3. First boot

On its first boot the camera has no network yet. The image ships with the
Wi-Fi onboarding access point (`BR2_PACKAGE_OPENIPC_WIFI_AP=y` in the builder
profile), so the setup AP is there. Connect to it and set up Wi-Fi as
described in
[Setup access point (Wi-Fi onboarding)](setup-access-point.md). Wi-Fi
credentials can also be set with a QR code if the image includes the scanner —
see [Wireless settings](wireless-settings.md#or-show-the-camera-a-qr-code).

The camera also announces itself over mDNS as `ak3918av100-sc3336.local`
and `openipc.local`; its address can also be found in the router's DHCP
lease table. The WebUI is at `http://<camera-address>/`.

## 4. Updates

Once OpenIPC is running, use the standard [sysupgrade](sysupgrade.md) from the
WebUI or the command line.

## If something goes wrong

- **The script stopped with an error.** On error it stops feeding the hardware
  watchdog and exits, leaving the camera powered on for inspection (if the
  flash phase had started, it also tries to keep a temporary telnet daemon
  from `/tmp` alive). The log is in `p52-install.log` on the card and on the
  UART console; keep the card with the log and the backup.
  - If the log ends with `no flash writes were made`, the stock system is
    intact: reboot the camera, and it will run the script again by itself.
  - After `POINT OF NO RETURN` / `flash writes were ALREADY STARTED` do not
    count on the stock system running `test_shell` again on the next boot.
    Restore the flash from `p52-backup/`: over UART (115200 8N1), or from a
    running OpenIPC with `dd if=mtdN.bin of=/dev/mtdN bs=4096`, or with an
    external SPI programmer.
- **Never cut the power while the bootloader is being written** — the log
  prints `POINT OF NO RETURN` at that moment. A camera left without a
  bootloader can only be restored with an external SPI programmer — see
  [SPI flash chip interfacing](flash-chip-interfacing.md) and
  [Equipment for flashing](equipment-flashing.md). Keep your full backup
  available for this.

## Links

- [Backup stock firmware](backup-stock-firmware.md);
- [Setup access point (Wi-Fi onboarding)](setup-access-point.md);
- [Wireless settings](wireless-settings.md);
- [First boot](first-boot.md);
- [Failsafe recovery](failsafe-recovery.md);
- [sysupgrade](sysupgrade.md).
