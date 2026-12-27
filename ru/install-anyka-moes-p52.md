# OpenIPC Wiki
[Оглавление](../README.md)

Установка на Moes WCM-P52 (Anyka AK3918AV100)
==============================================

Эта инструкция — для **Anyka AK3918AV100**-варианта камеры Moes WCM-P52
(Tuya, 4 МП, indoor PTZ). Под тем же названием модели продаётся версия на
Ingenic T31 — это другой SoC и другой порт OpenIPC; перед прошивкой проверьте
`/proc/cpuinfo` или стоковую прошивку.

> [!WARNING]
> Способ установки экспериментальный и на реальной WCM-P52 ещё **не**
> проверялся. Офлайн проверен только сам скрипт: генерация окружения и план
> записи прогнаны на стоковом busybox (QEMU не умеет моделировать чтение
> SD-карты из Linux стоковой прошивки). Не прошивайте камеру без пути
> восстановления — UART-консоль (115200 8N1) или внешний SPI-программатор — и
> сохраните бэкап: скрипт делает полный бэкап флеша сам, в `p52-backup/` на
> карте, до первой записи; скопируйте этот каталог с карты.

## Железо

| | |
|---|---|
| Модель | Moes WCM-P52 (Tuya), Anyka-вариант |
| SoC | Anyka AK3918AV100N, ARM926EJ-S, Linux 4.4.282 |
| RAM / флеш | 64 МиБ / 8 МиБ SPI NOR |
| Сенсор | SmartSens SC3336, 2-lane MIPI, I2C 0x30, reset GPIO 19, pwdn GPIO 18 |
| Wi-Fi | AltoBeam ATBM6012B на USB (`007a:888b`), отдельного power GPIO нет |
| microSD | MMC1, детект GPIO 49, питание слота GPIO 50 |
| IR-cut / свет | IR-cut GPIO 65/66 (день: 66=1, 65=0); ИК-лампа GPIO 2, белая — GPIO 55 |
| Индикаторы | зелёный GPIO 26, красный GPIO 58 (оба active-low) |
| Pan/tilt | два шаговика HZF-24BYJ48, GPIO 7/6/4/8 и 10/9/5/11, концевиков нет |
| Аудио | кодек AK3918 (`ak_pcm`), усилитель динамика GPIO 69 active-high |
| Кнопка | GPIO 56 — кнопка звонка в стоковом приложении; заводской reset-кнопки нет |
| Ethernet | нет |

## Что понадобится

- microSD-карта, FAT32, 64 МБ или больше;
- стабильное питание — не прерывайте питание во время записи прошивки
  (подойдёт power bank);
- путь восстановления на случай неудачи: UART-консоль или внешний
  SPI-программатор — см.
  [SPI flash chip interfacing](../en/flash-chip-interfacing.md) и
  [Equipment for flashing](../en/equipment-flashing.md).

Для самой установки разборка, TFTP и UART не нужны: всё лежит на карте, а
установку запускает сама стоковая прошивка.

## 1. Подготовьте карту

Отформатируйте карту в FAT32, обязательно с **таблицей разделов MBR и одним
primary-разделом** — superfloppy (карту без таблицы разделов) лучше не
использовать: сток монтирует первый раздел в `/tmp/sdcard`. Ничего не пишите
на устройство через `dd`: карта остаётся обычным FAT32-диском, на котором
ровно четыре записи:

| Запись | Что это |
|---|---|
| `firmware.bin.ak3918av100` | прошивка OpenIPC — ядро и rootfs одним образом |
| `firmware.bin.ak3918av100.md5sum` | её md5-sidecar, рядом с образом |
| `u-boot-ak3918av100-nor.bin` | OpenIPC U-Boot для NOR-флеш |
| `test_shell/install.sh` | скрипт установки — текстовый файл, создаёте сами |

Оба файла прошивки берутся из профильного образа WCM-P52 в `latest`-релизе
[OpenIPC/builder](https://github.com/OpenIPC/builder/releases/tag/latest):
скачайте
[ak3918av100_lite_moes-p52-nor-split.tgz](https://github.com/OpenIPC/builder/releases/download/latest/ak3918av100_lite_moes-p52-nor-split.tgz),
распакуйте и скопируйте `firmware.bin.ak3918av100` и
`firmware.bin.ak3918av100.md5sum` в корень карты.

`u-boot-ak3918av100-nor.bin` берётся из `latest`-релиза
[OpenIPC/firmware](https://github.com/OpenIPC/firmware/releases/tag/latest):
[u-boot-ak3918av100-nor.bin](https://github.com/OpenIPC/firmware/releases/download/latest/u-boot-ak3918av100-nor.bin).
Скопируйте его тоже в корень карты. Скрипт проверяет его до любых записей:
образ должен помещаться в загрузочную область 0x40000 и нести адрес загрузки,
с которого стартует boot ROM AV100 (`0x80DFFC00` по смещению `0x20`), —
неверный бинарник будет отвергнут, а не записан.

Скрипт установки — обычный текстовый файл. Создайте в корне карты каталог
`test_shell` и сохраните в него текст скрипта ниже как `install.sh`:

- имя файла ровно `install.sh` — без приписанного `.txt` (Windows прячет
  расширения; проверьте в адресной строке проводника);
- сохраняйте с LF-переводами строк (Unix), не CRLF;
- расположение: `test_shell/install.sh`, прямо в корне карты.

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

Оставьте на карте не меньше 10 МиБ свободно: до первой записи скрипт пишет
туда полный бэкап флеша (`p52-backup/`, 8 МиБ) рядом с логом.

**Больше ничего на карту не кладите.** Стоковый U-Boot worker P52 ищет только
свои фиксированные имена файлов обновлений (`uImage`, `root.sqsh4`,
`usr.sqsh4` и DTB) и пишет каждый найденный в свой фиксированный слот. Если ни одного из них на карте нет, он ничего не перезаписывает, сток
грузится как обычно — а через ~5 секунд после старта стоковый сервис
`check_test_shell.sh` запускает от root каждый файл из `test_shell/` на
карте. Это и есть запуск установки; поэтому и бэкап получается полный: когда
скрипт читает флеш, на ней ещё ничего не заменено. Отсутствующий, неверно
названный или не того размера файл тоже ничего не ломает: скрипт проверяет
всё до первой записи и отказывается работать, сток остаётся целым.

<details>
<summary>Что делает скрипт и почему так</summary>

**Почему `test_shell`, а не образ-инсталлятор.** Стоковый U-Boot worker P52
обновляет камеру вслепую: при каждой загрузке он ищет на карте свои
фиксированные имена файлов обновлений (`uImage`, `root.sqsh4`, `usr.sqsh4`,
DTB) и каждый найденный пишет в свой фиксированный слот флеша — всего четыре
слота. Поэтому ядро и rootfs инсталлятора на карте перезаписали бы стоковые
слоты DTB/KERNEL/ROOTFS ещё до того, как инсталлятор запустится. В отличие от
oQo ICF001, где вендорский U-Boot запускает скрипт с карты через
`ppsMmcTool.txt` и удержание reset-кнопки, у worker P52 такого крючка нет —
зато стоковый Linux через ~5 секунд после старта сам запускает от root
каждый файл из `test_shell/` на карте (штатный сервис
`check_test_shell.sh`). Так что на карте только файлы релизов и один
текстовый скрипт, который сток стартует сам, с полными правами.

**Почему на карте нет env-файла.** 64-килобайтное окружение OpenIPC
генерируется на камере: скрипт извлекает встроенные в
`u-boot-ak3918av100-nor.bin` дефолтные строки окружения (`strings`),
проверяет обязательные ключи (`bootcmd`, `mtdparts`, адреса, размеры) и
считает CRC32 стоковым `awk`. Бинарный env-файл на карте мог бы устареть и
не совпасть со сборкой U-Boot; сгенерированное на месте окружение совпадает
всегда.

**Почему бэкап полный.** Стоковый worker не находит на карте ничего для
записи, сток грузится неизменным, и скрипт до первого стирания читает все
девять разделов — `mtd0`–`mtd8`, весь чип на 8 МиБ — в `p52-backup/`, с md5
каждого в `MANIFEST.txt`.

**Что и куда пишется** (NOR на 8 МиБ):

- OpenIPC U-Boot — с `0x0` до конца файла (`0x3D72C` байт у релизного образа)
  поверх стоковых разделов UBOOT/ENV/ENVBK и головы DTB (mtd3); всё, что файл
  не покрывает, включая зазор перед окружением, остаётся стёртым 0xFF.
  Таблица разделов не меняется, второго ребута нет;
- окружение OpenIPC, 64 КиБ, в `0x40000`–`0x50000` (хвост mtd3 и голова
  mtd4); пишется весь 64К — OpenIPC U-Boot заменяет им целиком свои
  встроенные дефолты;
- `firmware.bin.ak3918av100` (7 143 424 байта) в `0x50000`–`0x720000`, через
  mtd4/mtd8/mtd7/mtd6, причём работающая rootfs (mtd5) стирается и пишется
  последней — после этого стирания существуют только `/tmp` и карта. Хвост
  чипа над образом, `0x720000`–`0x800000`, остаётся стёртым 0xFF: это
  `rootfs_data`, перезаписываемый оверлей OpenIPC. MAC-адрес живёт в FACTORY
  (mtd7); установка его перезаписывает, оригинальный — в
  `p52-backup/mtd7.bin`.

Каждая запись — стирание + запись + readback-верификация по кускам, и все
буферы собираются и проверяются по размеру до первого стирания — сюрприз с
размером не может вылезти посреди записи.

</details>

## 2. Установка OpenIPC

1. Выключите камеру, вставьте подготовленную карту и подайте питание. Кнопку
   держать не нужно: reset-кнопки у камеры нет, и ни telnet, ни UART для
   установки не требуются.
2. Сток грузится как обычно; через ~5 секунд стоковый сервис запускает
   `test_shell/install.sh` от root, и скрипт:
   - проверяет файлы на карте (размеры, md5) и раскладку флеша в
     `/proc/mtd`;
   - генерирует 64-килобайтное окружение OpenIPC U-Boot прямо на камере из
     встроенных дефолтов внутри `u-boot-ak3918av100-nor.bin` (`strings` плюс
     `awk` с CRC32) — никакого env-файла скачивать не нужно;
   - сохраняет полный бэкап `mtd0`–`mtd8` в `p52-backup/` на карте вместе с
     `MANIFEST.txt`;
   - копирует небольшой runtime-кит в `/tmp`, останавливает стоковые
     приложения и аппаратный watchdog, размонтирует `/usr` и `/etc/config`;
   - пишет OpenIPC U-Boot поверх стоковых разделов (mtd0, mtd1, mtd2 и голова
     mtd3), не меняя таблицу разделов;
   - пишет окружение в `0x40000`–`0x50000`, затем
     `firmware.bin.ak3918av100` с `0x50000` (mtd4, mtd8, mtd7, mtd6, а
     работающая rootfs mtd5 — последней), с readback-верификацией каждого
     куска;
   - делает `sync`, останавливает watchdog, оставляет на карте маркер
     `p52-done` и перезагружает камеру.

   Всё пишется в лог `p52-install.log` на карте и в консоль.
3. Не прерывайте питание и не вынимайте карту, пока камера не перезагрузится
   в OpenIPC, — запись занимает несколько минут.
4. Когда OpenIPC запустится, выньте карту. Маркер `p52-done` сделает
   повторный запуск безвредным, но карту лучше не оставлять внутри.

## 3. Первый запуск

При первом запуске сети ещё нет. В образ включена точка доступа онбординга
(`BR2_PACKAGE_OPENIPC_WIFI_AP=y` в профиле builder), так что точка настройки
будет. Подключитесь к ней и настройте Wi-Fi по инструкции
[Настройка точки доступа (Wi-Fi onboarding)](setup-access-point.md).
Учётные данные Wi-Fi можно также задать QR-кодом, если в образе есть
сканер — см. [Wireless settings](wireless-settings.md#или-покажите-камере-qr-код).

Камера объявляет себя в mDNS как `ak3918av100-sc3336.local` и
`openipc.local`; адрес также виден в таблице DHCP-аренд роутера. WebUI — по
адресу `http://<адрес-камеры>/`.

## 4. Обновления

После запуска OpenIPC используйте штатный [sysupgrade](../en/sysupgrade.md) через
WebUI или командную строку.

## Если что-то пошло не так

- **Скрипт остановился с ошибкой.** При ошибке он прекращает кормить
  аппаратный watchdog и завершается, оставляя камеру включённой для
  диагностики (если фаза записи уже началась, он пробует оставить временный
  telnet-демон из `/tmp`). Лог — в `p52-install.log` на карте и в
  UART-консоли; сохраните карту с логом и бэкапом.
  - Если в логе `no flash writes were made`, сток цел: перезагрузите камеру —
    и сток сам запустит скрипт снова.
  - После `POINT OF NO RETURN` / `flash writes were ALREADY STARTED` не
    считайте, что сток перезапустит `test_shell` при следующей загрузке.
    Восстановите флеш из `p52-backup/`: по UART (115200 8N1), из работающего
    OpenIPC командой `dd if=mtdN.bin of=/dev/mtdN bs=4096` или внешним
    SPI-программатором.
- **Не отключайте питание, пока пишется загрузчик** — в этот момент в логе
  напечатано `POINT OF NO RETURN`. Камеру без загрузчика можно восстановить
  только внешним SPI-программатором — см.
  [SPI flash chip interfacing](../en/flash-chip-interfacing.md) и
  [Equipment for flashing](../en/equipment-flashing.md). Держите полный бэкап
  под рукой.

## Ссылки

- [Бэкап стоковой прошивки](../en/backup-stock-firmware.md);
- [Настройка точки доступа (Wi-Fi onboarding)](setup-access-point.md);
- [Wireless settings](wireless-settings.md);
- [Первый запуск](first-boot.md);
- [Failsafe recovery](failsafe-recovery.md);
- [sysupgrade](../en/sysupgrade.md).
