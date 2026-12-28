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
| `test_shell/install.sh` | скрипт установки — текстовый файл, копируете из приложения в конце этой страницы |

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
`test_shell` и сохраните в него, как `test_shell/install.sh`, полный текст
скрипта из [приложения](#приложение-test_shellinstallsh) в конце этой
страницы:

- имя файла ровно `install.sh` — без приписанного `.txt` (Windows прячет
  расширения; проверьте в адресной строке проводника; некоторые редакторы
  при сохранении дописывают `.txt` — переименуйте файл, если он появился);
- сохраняйте с LF-переводами строк (Unix), не CRLF;
- расположение: `test_shell/install.sh`, прямо в корне карты, не в подпапке
  внутри `test_shell`.

Оставьте на карте не меньше 20 МиБ свободно: до первой записи скрипт пишет
туда полный бэкап флеша рядом с логом — девять образов разделов (8 МиБ) плюс
весь чип одним образом `stock-8M.bin` (ещё 8 МиБ).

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

- OpenIPC U-Boot — с `0x0` до конца файла поверх стоковых разделов
  UBOOT/ENV/ENVBK и головы DTB (mtd3); всё, что файл не покрывает, включая
  зазор перед окружением, остаётся стёртым 0xFF. Таблица разделов не
  меняется, второго ребута нет;
- окружение OpenIPC, 64 КиБ, в `0x40000`–`0x50000` (хвост mtd3 и голова
  mtd4); пишется весь 64К — OpenIPC U-Boot заменяет им целиком свои
  встроенные дефолты;
- `firmware.bin.ak3918av100` с `0x50000`: до любых записей скрипт проверяет
  фактический размер файла — образ должен помещаться в firmware-область
  раскладки OpenIPC, 7168 КиБ с `0x50000` (`0x50000`–`0x750000`, часть
  `7168k@0x50000(firmware),-(rootfs_data)` в `mtdparts` U-Boot) — и
  раскладывает его по стоковым разделам, покрывающим этот диапазон адресов,
  так что флеш читается как один сплошной образ. Работающая rootfs (mtd5)
  стирается и пишется последней — после этого стирания существуют только
  `/tmp` и карта. Всё над концом образа остаётся стёртым 0xFF; хвост чипа,
  `0x750000`–`0x800000` (704 КиБ), — это `rootfs_data`, перезаписываемый
  оверлей OpenIPC. MAC-адрес живёт в FACTORY (mtd7); установка его
  перезаписывает, оригинальный — в `p52-backup/mtd7.bin`.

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
   - сохраняет полный бэкап в `p52-backup/` на карте: образы девяти разделов
     `mtd0`–`mtd8`, весь чип одним образом `stock-8M.bin`, вместе с
     `MANIFEST.txt`;
   - копирует небольшой runtime-кит в `/tmp`, останавливает стоковые
     приложения и аппаратный watchdog, размонтирует `/usr` и `/etc/config`;
   - пишет OpenIPC U-Boot поверх стоковых разделов (mtd0, mtd1, mtd2 и голова
     mtd3), не меняя таблицу разделов;
   - пишет окружение в `0x40000`–`0x50000`, затем
     `firmware.bin.ak3918av100` с `0x50000` по стоковым разделам (работающая
     rootfs mtd5 — последней), с readback-верификацией каждого куска;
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
  диагностики. Лог — в `p52-install.log` на карте и в UART-консоли; сохраните
  карту с логом и бэкапом.
  - Если в логе `no flash writes were made`, сток цел: перезагрузите камеру —
    и сток сам запустит скрипт снова.
  - После `POINT OF NO RETURN` / `flash writes were ALREADY STARTED` не
    считайте, что сток перезапустит `test_shell` при следующей загрузке.
- **Восстановление стоковой прошивки.** Бэкап в `p52-backup/` содержит
  подлинное стоковое содержимое всех девяти разделов (`mtd0.bin`–`mtd8.bin`,
  md5 каждого — в `MANIFEST.txt`); кроме того, скрипт сохраняет туда весь
  чип одним образом — `stock-8M.bin` (8 388 608 байт). Если у вас более
  старый бэкап без него, тот же образ всего чипа можно склеить из девяти
  файлов по порядку, `mtd0.bin`…`mtd8.bin`.
  Восстанавливайте **целый образ на 8 МиБ**, а не отдельные разделы:
  - внешним SPI-программатором — см.
    [SPI flash chip interfacing](../en/flash-chip-interfacing.md) и
    [Equipment for flashing](../en/equipment-flashing.md);
  - или из командной строки U-Boot по UART (115200 8N1): с образом,
    загруженным в RAM, — `sf probe; sf erase 0 0x800000` и
    `sf write <адрес> 0 0x800000`.
  Не пытайтесь восстанавливаться из работающего OpenIPC записью
  `p52-backup/mtdN.bin` в `/dev/mtdN`: нумерация и раскладка разделов у
  OpenIPC отличаются от стоковых, а `dd` ничего не стирает — получится
  испорченная смесь, а не стоковая прошивка.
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

## Приложение: test_shell/install.sh

Скопируйте весь блок ниже в файл `test_shell/install.sh` в корне карты:
LF-переводы строк, имя файла ровно `install.sh`.

<details>
<summary>test_shell/install.sh</summary>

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
#   firmware.bin.ak3918av100        split firmware (builder release: post-image-split
#                                   pads it to 64 KiB; at most 7168 KiB -- see FW_MAX)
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
#     marker check -> install lock (mkdir, atomic on FAT32) -> SD file
#     checks (the md5 sidecar must name firmware.bin.ak3918av100 and its
#     md5 must match the file; the expected md5 is saved for stage B)
#     -> /proc/mtd checks -> env generation
#     -> u-boot slice buffers built from the ACTUAL file size (every write
#     buffer exists and is size-checked before the first flash write)
#     -> full stock backup (mtd0..mtd8 + the whole 8 MiB stock-8M.bin) to
#     the SD (an existing COMPLETE backup from an interrupted attempt is
#     kept, never overwritten) -> runtime kit to /tmp -> re-exec stage B
#     detached (setsid) from /tmp.
#   stage B (script + tools in /tmp tmpfs; a second tmpfs goes over /lib
#   holding the loader+libc so execs keep working after the rootfs erase):
#     smoke-test mtd_debug -> snapshot the validated firmware to
#     /tmp/fw.snapshot (size + md5 checked against stage A's expected
#     value; every write and verify below reads ONLY this snapshot, the
#     mutable SD file is no longer trusted) -> kill stock apps
#     (app_watchdog FIRST) -> take over the hw watchdog -> umount
#     /etc/config and /usr -> write U-Boot (mtd0..mtd3 head), env (mtd3
#     tail + mtd4 head), firmware (actual file size: mtd4 after the env
#     head, then mtd8, mtd7, mtd6, rootfs mtd5 LAST; every stock partition
#     is erased whole and only the file's blocks are written, so everything
#     from 0x50000+fsize to 0x800000 -- unused firmware-area tail AND
#     rootfs_data 0x750000..0x800000 -- stays erased 0xFF) -> sync ->
#     release the watchdog -> p52-done marker -> reboot.
#
# Re-run policy: a failure BEFORE the first flash write removes the
# p52-in-progress lock, so the next boot retries automatically.  A failure
# AFTER the first write -- or power loss mid-flash -- keeps the lock:
# further test_shell runs do nothing, which protects the stock backup;
# recovery is manual (UART console or SPI programmer, see die() below).
# The p52-done marker stops automatic re-runs once install completed.
# Log: /tmp/sdcard/p52-install.log (+ /dev/console).
# Backup: /tmp/sdcard/p52-backup/ (mtd0..mtd8 + stock-8M.bin + MANIFEST.txt).
#

SD=/tmp/sdcard
LOG=$SD/p52-install.log
MARKER=$SD/p52-done
LOCK=$SD/p52-in-progress
BKDIR=$SD/p52-backup
FW=$SD/firmware.bin.ak3918av100
FWMD5=$FW.md5sum
UB=$SD/u-boot-ak3918av100-nor.bin

FW_MAX=7340032            # the OpenIPC firmware area: 7168 KiB = 0x700000 at
                          # 0x50000, so the file must end at or before 0x750000
                          # where rootfs_data begins (env default
                          # 7168k@0x50000(firmware),-(rootfs_data)); the actual
                          # file size is checked, never assumed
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
        log "the lock $LOCK stays on the card: further test_shell runs do"
        log "nothing while it exists (it protects $BKDIR from being replaced)"
        log "keep the camera powered; inspect $LOG and $BKDIR"
        log "recovery: UART console, or an SPI programmer + the stock backup"
        log "restore the WHOLE 8 MiB image $BKDIR/stock-8M.bin: flash it with"
        log "an SPI programmer, or from a U-Boot prompt over UART after loading"
        log "it into RAM: sf probe; sf erase 0 0x800000; sf write <addr> 0 \${filesize}"
        log "NEVER dd a single mtdN.bin onto /dev/mtdN from a running OpenIPC:"
        log "its mtd numbering and layout differ from stock and dd does not erase"
    else
        # nothing written: drop the lock so the next boot retries cleanly
        rm -rf "$LOCK" 2>/dev/null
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

    # ---------------------------------------------------------- install lock
    # A second run (another test_shell pass, next boot) while this install is
    # running -- or after a run that already started flash writes -- must
    # never touch the backup or the flash.  mkdir is the atomic
    # test-and-create available on FAT32 (vfat has no hard/symlinks and no
    # reliable O_EXCL through every stock tool).
    if [ -e "$LOCK" ]; then
        log "lock $LOCK exists -- an install is (or was) already running; doing nothing"
        log "(if the previous run failed DURING flash writes, keep the lock: it"
        log "protects $BKDIR; remove it manually only after checking $LOG)"
        exit 0
    fi
    mkdir "$LOCK" 2>/dev/null || { log "cannot create the lock $LOCK -- refusing to run"; exit 0; }
    log "lock created: $LOCK"

    # ------------------------------------------------------------ SD files
    [ -f "$FW" ]    || die "$FW not found"
    [ -f "$FWMD5" ] || die "$FWMD5 not found"
    [ -f "$UB" ]    || die "$UB not found"

    fsize=$(wc -c < "$FW")
    [ "$fsize" -gt 0 ] 2>/dev/null || die "firmware file is empty -- wrong file?"
    [ $((fsize % 4096)) -eq 0 ] || die "firmware size $fsize is not a multiple of 4096 -- wrong file?"
    # post-image-split.sh pads the split image to the 64 KiB erase block
    # (truncate -s %65536), so every builder firmware.bin is a 64 KiB
    # multiple; anything else is not the file the release produced
    [ $((fsize % 65536)) -eq 0 ] || die "firmware size $fsize is not a multiple of 65536 -- post-image-split pads to 64 KiB, wrong file?"
    [ "$fsize" -le "$FW_MAX" ] || die "firmware is $fsize B -- does not fit the 7168 KiB firmware area (flash 0x50000..0x750000)"
    log "firmware: $fsize B (multiple of 64 KiB, fits 0x50000..$(printf '0x%x' $((0x50000 + fsize))))"
    cd "$SD" || die "cannot cd $SD"
    # the sidecar must name THIS firmware file: one line "<md5>  firmware.bin.ak3918av100".
    # md5sum -c alone would happily verify whatever file the sidecar names --
    # so parse it, require our name, and compare the md5 of $FW explicitly;
    # the expected value is saved for the stage-B snapshot check.
    fwlines=$(awk 'END { print NR }' "$FWMD5")
    [ "$fwlines" -le 1 ] 2>/dev/null \
        || die "$FWMD5 holds $fwlines lines -- expected exactly one '<md5>  firmware.bin.ak3918av100'"
    fwexpect=$(awk 'NR == 1 { sub(/\r$/, "", $1); print $1; exit }' "$FWMD5")
    fwname=$(awk 'NR == 1 { sub(/\r$/, "", $2); print $2; exit }' "$FWMD5")
    [ "$fwname" = "firmware.bin.ak3918av100" ] \
        || die "sidecar $FWMD5 names '$fwname', not firmware.bin.ak3918av100 -- refusing to trust it for $FW"
    case "$fwexpect" in
        *[!0-9a-f]*|'') die "sidecar md5 '$fwexpect' is not a lowercase hex md5" ;;
    esac
    [ "${#fwexpect}" -eq 32 ] || die "sidecar md5 '$fwexpect' is not 32 hex chars"
    fwgot=$(md5sum "$FW" | awk '{print $1}')
    [ "$fwgot" = "$fwexpect" ] \
        || die "firmware md5 mismatch: $FW is $fwgot, the sidecar expects $fwexpect"
    echo "$fwexpect" > /tmp/fw.expected.md5 || die "cannot write /tmp/fw.expected.md5"
    log "firmware md5 ok ($fwgot); expected md5 saved for the stage-B snapshot check"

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
                if (k == 0) { bad = 1; exit }
                crc = crc_upd(crc, k + 31)
            }
            crc = crc_upd(crc, 0)
        }
        END {
            if (bad) exit 1
            crc = crc_upd(crc, 0)
            for (i = 0; i < pad; i++) crc = crc_upd(crc, 0)
            crc = xor(crc, 4294967295)
            printf "%d %d %d %d\n", and(crc, 255), and(rshift(crc, 8), 255), \
                   and(rshift(crc, 16), 255), and(rshift(crc, 24), 255)
        }
    ' /tmp/env.vars) \
        || die "CRC computation failed (awk error -- invalid character in the env variables?)"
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
    # (checked here, inside the fresh-backup path: when an existing complete
    # backup is kept below, no large SD write happens in this run)
    avail=$(df -k "$SD" | awk 'NR==2{print $4}')
    [ "$avail" -ge 20480 ] 2>/dev/null \
        || die "only ${avail} KiB free on the SD, need >= 20 MiB: nine partition images (8 MiB) + the whole stock-8M.bin image (8 MiB) + margin"

    # -------------------------------------------------------------- backup
    # Nothing has been written at this point: in the test_shell method the
    # stock U-Boot worker finds none of its fixed update-file names on the
    # card and boots as usual, so mtd0..mtd8 below are genuine stock contents.
    # Full 8 MiB backup completes before any kill or flash write.
    # An existing COMPLETE backup (interrupted attempt before any flash
    # write, or a re-run after an early error) is kept untouched -- never
    # silently replaced: a fresh "backup" could capture already-flashed
    # state and destroy the only genuine stock copy.
    if [ -f "$BKDIR/MANIFEST.txt" ] && grep -q 'full image stock-8M.bin md5:' "$BKDIR/MANIFEST.txt"; then
        log "backup: $BKDIR already holds a COMPLETE backup -- keeping it untouched (never overwritten)"
        log "backup: it was taken before ANY flash write of the run that made it;"
        log "backup: if this card was used on another camera, check its MANIFEST first"
    else
        if [ -e "$BKDIR" ]; then
            # an earlier run died during the backup itself (MANIFEST has no
            # final hash line) -- that run never reached a flash write, so
            # the flash right now is still stock and a fresh backup is safe;
            # keep the incomplete one for diagnostics
            mv "$BKDIR" "$BKDIR.stale" 2>/dev/null \
                || die "$BKDIR holds an incomplete backup and $BKDIR.stale is in the way -- resolve manually"
            log "incomplete backup moved to $BKDIR.stale; taking a fresh one"
        fi
        mkdir -p "$BKDIR" || die "cannot create $BKDIR"
        log "backup: reading mtd0..mtd8 to $BKDIR (stock is still intact)"
        off=0
        {
            echo "# Moes P52 -- full stock flash backup (8 MiB), taken by test_shell/install.sh"
            echo "# taken $(date) BEFORE any write: in the test_shell method nothing on the"
            echo "# flash is replaced before this backup, so mtd0..mtd8 are genuine stock."
            echo "#"
            echo "# RESTORE THE WHOLE CHIP, never single partitions: stock-8M.bin (hashed"
            echo "# at the end of this manifest) is the complete 8 MiB stock image --"
            echo "# mtd0.bin..mtd8.bin concatenated in order, 8388608 bytes.  Flash it"
            echo "# with an external SPI programmer, or load it into RAM from a U-Boot"
            echo "# prompt over UART (e.g. fatload mmc 0 <addr> stock-8M.bin) and write:"
            echo "#   sf probe; sf erase 0 0x800000; sf write <addr> 0 \${filesize}"
            echo "# NEVER dd a single mtdN.bin onto /dev/mtdN from a running OpenIPC:"
            echo "# its mtd numbering and layout differ from this stock table and dd"
            echo "# performs no erase -- that path corrupts the flash."
            echo "#"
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
        # the whole-image file a restore actually needs: the nine partitions in
        # flash order, size-checked and hashed
        cat "$BKDIR/mtd0.bin" "$BKDIR/mtd1.bin" "$BKDIR/mtd2.bin" "$BKDIR/mtd3.bin" \
            "$BKDIR/mtd4.bin" "$BKDIR/mtd5.bin" "$BKDIR/mtd6.bin" "$BKDIR/mtd7.bin" \
            "$BKDIR/mtd8.bin" > "$BKDIR/stock-8M.bin" \
            || die "assembling stock-8M.bin failed (SD full?) -- nothing has been written to flash"
        got=$(wc -c < "$BKDIR/stock-8M.bin")
        [ "$got" = "8388608" ] || die "stock-8M.bin is $got B, expected 8388608"
        {
            echo "# full image stock-8M.bin sha256: $(sha256sum "$BKDIR/stock-8M.bin" | awk '{print $1}')"
            echo "# full image stock-8M.bin md5:    $(md5sum "$BKDIR/stock-8M.bin" | awk '{print $1}')"
        } >> "$BKDIR/MANIFEST.txt" || die "cannot write $BKDIR/MANIFEST.txt (SD full or read-only?)"
        sync
        log "backup: mtd0..mtd8 + stock-8M.bin (whole 8 MiB stock image) + MANIFEST.txt done"
    fi

    # ---------------------------------------------------------- runtime kit
    # After the rootfs (mtd5) erase nothing from /bin or /lib may run: the
    # binaries AND their interpreter (/lib/ld-uClibc.so.0, baked into every
    # ELF's PT_INTERP) both live on mtd5.  Copy the interpreter, libc and
    # the two tools we need to /tmp now; stage B bind-mounts a /tmp
    # directory holding copies of the loader and libc OVER /lib, so execs
    # keep resolving /lib/ld-uClibc.so.0 after mtd5 is gone.  (The loader
    # cannot be run as a program itself: this uClibc build answers
    # "Standalone execution is not enabled".)
    log "copying the runtime kit to /tmp (survives the rootfs erase)"
    cp /bin/busybox /tmp/busybox               || die "cp busybox"
    cp /lib/ld-uClibc.so.0 /tmp/ld-uClibc.so.0 || die "cp loader"
    cp /lib/libc.so.0 /tmp/libc.so.0           || die "cp libc"
    cp /bin/mtd_debug /tmp/mtd_debug           || die "cp mtd_debug"
    for f in /tmp/busybox /tmp/ld-uClibc.so.0 /tmp/libc.so.0 /tmp/mtd_debug; do
        [ -s "$f" ] || die "runtime kit file $f is missing/empty"
    done

    cp "$0" /tmp/install.sh 2>/dev/null \
        || cp "$SD/test_shell/install.sh" /tmp/install.sh 2>/dev/null \
        || die "self-copy to /tmp/install.sh failed"
    [ -s /tmp/install.sh ] || die "self-copy is empty"

    # sanity: the kit must execute before we depend on it (the rootfs, and
    # with it the interpreter, is still intact here)
    /tmp/busybox true 2>>"$LOG" || die "the /tmp runtime kit does not execute"

    log "stage A complete; detaching into stage B (flash phase)"
    setsid /tmp/busybox sh /tmp/install.sh --run >> "$LOG" 2>&1 &
    log "stage B started, pid $!"
    exit 0
fi

# ===========================================================================
# stage B: everything below runs from /tmp binaries.  A directory on /tmp
# holding the loader and libc is bind-mounted OVER /lib BEFORE any kill or
# erase, so every exec keeps resolving the interpreter path
# /lib/ld-uClibc.so.0 even after mtd5 -- the running rootfs -- is erased.
# No /bin, /usr or real-/lib file may be relied on past this point.
# ===========================================================================

export LD_LIBRARY_PATH=/tmp
bb()  { /tmp/busybox "$@"; }
mtd() { /tmp/mtd_debug "$@"; }

[ -f "$MARKER" ] && { log "marker appeared between stages -- doing nothing"; rm -rf "$LOCK" 2>/dev/null; exit 0; }
cd /tmp || die "no /tmp"
[ -f /tmp/env-openipc-64k.bin ] || die "/tmp/env-openipc-64k.bin is gone (reboot between stages?)"
[ "$(bb wc -c < /tmp/env-openipc-64k.bin)" = "$ENV_SIZE" ] || die "env file corrupted"
[ -x /tmp/busybox ] && [ -x /tmp/mtd_debug ] || die "runtime kit missing"

# interpreter insurance: a directory on /tmp (tmpfs on the camera -- the
# type is proven by the stock fstab) holding the loader and libc is
# bind-mounted OVER /lib, so every exec keeps resolving the interpreter
# path /lib/ld-uClibc.so.0.  The stock rootfs is a read-only squashfs, so a
# WRITABLE /lib proves the mount took effect.  (The tmpfs cannot be
# populated after it covers /lib: the very first exec would need the loader
# it is supposed to receive.)
mkdir /tmp/kitlib 2>/dev/null
cp /tmp/ld-uClibc.so.0 /tmp/libc.so.0 /tmp/kitlib/ || die "cannot stage the loader+libc in /tmp/kitlib"
[ -s /tmp/kitlib/ld-uClibc.so.0 ] && [ -s /tmp/kitlib/libc.so.0 ] \
    || die "/tmp/kitlib is incomplete -- refusing to start the flash phase"
bb mount -o bind /tmp/kitlib /lib 2>>"$LOG" \
    || die "cannot bind-mount /tmp/kitlib over /lib -- the flash phase would lose its interpreter"
echo kit > /lib/.p52-kit 2>/dev/null \
    || die "/lib is still read-only -- the bind mount did not take effect"
/tmp/busybox true 2>>"$LOG" || die "the runtime kit does not execute with the /lib bind mount"
log "/lib is now /tmp/kitlib (tmpfs): execs survive the rootfs erase"

# smoke-test mtd_debug the same way, while die() can still truthfully say
# "no flash writes were made": if it cannot exec (loader/library missing
# from the kit), stop here -- a broken mtd_debug must never surface after
# the first erase.  A usage/argument error exit (1) is fine: the binary ran.
/tmp/mtd_debug 2>/dev/null
rc=$?
[ "$rc" -ne 126 ] && [ "$rc" -ne 127 ] \
    || die "/tmp/mtd_debug cannot exec (rc $rc: loader/library missing in the kit?) -- refusing to start the flash phase"
log "mtd_debug runs (no-arg smoke exit $rc)"

# ------------------------------------------------- immutable firmware snapshot
# The SD file is mutable and the flash phase must not trust it mid-flight:
# copy it to tmpfs ONCE, size- and md5-check the copy against the value
# stage A validated (the sidecar, saved in /tmp/fw.expected.md5), and let
# every write and every readback-verify below read ONLY this snapshot.  A
# copy failure or any mismatch dies here -- before the first flash write.
[ -f /tmp/fw.expected.md5 ] || die "/tmp/fw.expected.md5 is gone (reboot between stages?)"
fwexpect=$(bb cat /tmp/fw.expected.md5)
case "$fwexpect" in
    *[!0-9a-f]*|'') die "/tmp/fw.expected.md5 does not hold an md5 hex string" ;;
esac
[ "${#fwexpect}" -eq 32 ] || die "/tmp/fw.expected.md5 is not a 32-char md5"
bb cp "$FW" /tmp/fw.snapshot || die "cannot copy the firmware to /tmp/fw.snapshot (tmpfs full?)"
FWSRC=/tmp/fw.snapshot   # every write and verify below reads ONLY the snapshot
fsize=$(bb wc -c < /tmp/fw.snapshot)
[ "$fsize" -gt 0 ] 2>/dev/null || die "firmware snapshot is empty (copy failed?)"
[ $((fsize % 65536)) -eq 0 ] || die "firmware snapshot size $fsize is not a multiple of 65536 -- wrong file?"
[ "$fsize" -le "$FW_MAX" ] || die "firmware snapshot is $fsize B -- does not fit the 7168 KiB firmware area (flash 0x50000..0x750000)"
fwsnap=$(bb md5sum /tmp/fw.snapshot | bb awk '{print $1}')
[ "$fwsnap" = "$fwexpect" ] \
    || die "firmware snapshot md5 mismatch (snapshot $fwsnap, expected $fwexpect) -- the SD file changed after stage A validated it"
log "firmware snapshot ok: /tmp/fw.snapshot, $fsize B, md5 $fwsnap == stage A expectation"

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

# no rescue shell past this point: wpa_supplicant is killed above and the
# board has no Ethernet, so diagnostics are the SD log and the UART console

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
# vfy = readback through the char device + md5 comparison against the source
# slice; every write is 4K-aligned in offset and length (the ak_spiflash
# driver requires it) and every region is erased whole before its write.
vfy() {
    # vfy <mtdN> <off> <len> <file> <skip> <count>
    hoff=$(bb printf '0x%x' "$2")
    mtd read /dev/$1 $2 $3 /tmp/vr.bin || die "readback $1 failed"
    want=$(bb dd if=$4 bs=4096 skip=$5 count=$6 2>/dev/null | bb md5sum | bb awk '{print $1}')
    got=$(bb md5sum /tmp/vr.bin | bb awk '{print $1}')
    [ "$want" = "$got" ] || die "verify failed on $1 at $hoff (read $got, want $want)"
    log "$1 @$hoff ($3 B) written and verified"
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
bb dd if=/tmp/ub-mtd0.bin of=/dev/mtd0 bs=4096 skip=0 seek=0 count=$((ub0 / 4096)) conv=notrunc 2>>"$LOG" \
    || die "write mtd0 failed"
bb sync
vfy mtd0 0 "$ub0" /tmp/ub-mtd0.bin 0 $((ub0 / 4096))

if [ "$ub1" -gt 0 ]; then
    mtd erase /dev/mtd1 0 4096 || die "erase mtd1 failed"
    bb dd if=/tmp/ub-mtd1.bin of=/dev/mtd1 bs=4096 skip=0 seek=0 count=$((ub1 / 4096)) conv=notrunc 2>>"$LOG" \
        || die "write mtd1 failed"
    bb sync
    vfy mtd1 0 "$ub1" /tmp/ub-mtd1.bin 0 $((ub1 / 4096))
else
    mtd erase /dev/mtd1 0 4096 || die "erase mtd1 failed"
    log "mtd1 stays erased 0xFF (u-boot shorter than 0x38000)"
fi
if [ "$ub2" -gt 0 ]; then
    mtd erase /dev/mtd2 0 4096 || die "erase mtd2 failed"
    bb dd if=/tmp/ub-mtd2.bin of=/dev/mtd2 bs=4096 skip=0 seek=0 count=$((ub2 / 4096)) conv=notrunc 2>>"$LOG" \
        || die "write mtd2 failed"
    bb sync
    vfy mtd2 0 "$ub2" /tmp/ub-mtd2.bin 0 $((ub2 / 4096))
else
    mtd erase /dev/mtd2 0 4096 || die "erase mtd2 failed"
    log "mtd2 stays erased 0xFF (u-boot shorter than 0x39000)"
fi
mtd erase /dev/mtd3 0 28672 || die "erase mtd3 head failed"
if [ "$ub3" -gt 0 ]; then
    bb dd if=/tmp/ub-mtd3.bin of=/dev/mtd3 bs=4096 skip=0 seek=0 count=$((ub3 / 4096)) conv=notrunc 2>>"$LOG" \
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
bb dd if=/tmp/env-openipc-64k.bin of=/dev/mtd3 bs=4096 skip=0 seek=7 count=9 conv=notrunc 2>>"$LOG" || die "env write mtd3 failed"
bb sync
vfy mtd3 28672 36864 /tmp/env-openipc-64k.bin 0 9
mtd erase /dev/mtd4 0 1638400 || die "erase mtd4 failed"
bb dd if=/tmp/env-openipc-64k.bin of=/dev/mtd4 bs=4096 skip=9 seek=0 count=7 conv=notrunc 2>>"$LOG" || die "env write mtd4 failed"
bb sync
vfy mtd4 0 28672 /tmp/env-openipc-64k.bin 9 7
log "env: 64K written and verified at flash 0x40000..0x50000"

# --- firmware.bin (actual file size) at flash 0x50000..0x750000 ------------
# File block b (4096-byte blocks) lands at flash block 80 + b (0x50000), so
# each stock partition receives exactly the file blocks whose flash addresses
# fall inside it; the counts derive from the ACTUAL fsize of the immutable
# snapshot (/tmp/fw.snapshot) verified above -- never from a hardcoded size.
#   mtd4 0x49000..0x1D9000 <- file blocks 0..392   (seek 7: after the env head;
#          mtd4 was erased whole by the env step -- no second erase here)
#   mtd5 0x1D9000..0x3FF000 <- file blocks 393..942   (the RUNNING root: LAST)
#   mtd6 0x3FF000..0x463000 <- file blocks 943..1042
#   mtd7 0x463000..0x473000 <- file blocks 1043..1058 (FACTORY; MAC is backed up)
#   mtd8 0x473000..0x800000 <- file blocks 1059..
# Every partition is erased whole whether or not the file reaches it, so the
# whole flash tail from 0x50000 + fsize to 0x800000 stays clean 0xFF: the
# unused tail of the firmware area (up to 0x750000) AND rootfs_data
# (0x750000..0x800000, 704 KiB, per the env default
# 7168k@0x50000(firmware),-(rootfs_data)).  Write order: mtd8 -> mtd7 ->
# mtd6 -> mtd5 LAST (mtd4 goes right after the env above).
nb=$((fsize / 4096))
c4=$nb;             [ "$c4" -gt 393 ]  && c4=393
c8=$((nb - 1059)); [ "$c8" -lt 0 ] && c8=0; [ "$c8" -gt 909 ] && c8=909
c7=$((nb - 1043)); [ "$c7" -lt 0 ] && c7=0; [ "$c7" -gt 16 ]  && c7=16
c6=$((nb - 943));  [ "$c6" -lt 0 ] && c6=0; [ "$c6" -gt 100 ] && c6=100
c5=$((nb - 393));  [ "$c5" -lt 0 ] && c5=0; [ "$c5" -gt 550 ] && c5=550
# the five ranges must tile the file exactly -- belt and braces over the clamp
[ "$((c4 + c5 + c6 + c7 + c8))" -eq "$nb" ] \
    || die "firmware chunk arithmetic broke ($c4+$c5+$c6+$c7+$c8 != $nb)"
log "firmware plan: $fsize B = $nb blocks; chunks mtd4=$c4 mtd8=$c8 mtd7=$c7 mtd6=$c6 mtd5=$c5 (written last)"
if [ "$c4" -gt 0 ]; then
    bb dd if="$FWSRC" of=/dev/mtd4 bs=4096 skip=0 seek=7 count=$c4 conv=notrunc 2>>"$LOG" || die "firmware write mtd4 failed"
    bb sync
    vfy mtd4 28672 $((c4 * 4096)) "$FWSRC" 0 $c4
else
    log "mtd4 holds no firmware bytes -- stays erased beyond the env head"
fi

mtd erase /dev/mtd8 0 3723264 || die "erase mtd8 failed"
if [ "$c8" -gt 0 ]; then
    bb dd if="$FWSRC" of=/dev/mtd8 bs=4096 skip=1059 seek=0 count=$c8 conv=notrunc 2>>"$LOG" || die "firmware write mtd8 failed"
    bb sync
    vfy mtd8 0 $((c8 * 4096)) "$FWSRC" 1059 $c8
else
    log "mtd8 gets no firmware bytes -- stays erased 0xFF"
fi

mtd erase /dev/mtd7 0 65536 || die "erase mtd7 failed"
if [ "$c7" -gt 0 ]; then
    bb dd if="$FWSRC" of=/dev/mtd7 bs=4096 skip=1043 seek=0 count=$c7 conv=notrunc 2>>"$LOG" || die "firmware write mtd7 failed"
    bb sync
    vfy mtd7 0 $((c7 * 4096)) "$FWSRC" 1043 $c7
else
    log "mtd7 (FACTORY) gets no firmware bytes -- stays erased 0xFF"
fi

mtd erase /dev/mtd6 0 409600 || die "erase mtd6 failed"
if [ "$c6" -gt 0 ]; then
    bb dd if="$FWSRC" of=/dev/mtd6 bs=4096 skip=943 seek=0 count=$c6 conv=notrunc 2>>"$LOG" || die "firmware write mtd6 failed"
    bb sync
    vfy mtd6 0 $((c6 * 4096)) "$FWSRC" 943 $c6
else
    log "mtd6 gets no firmware bytes -- stays erased 0xFF"
fi

# the running root goes last: past this erase only /tmp and the SD exist
mtd erase /dev/mtd5 0 2252800 || die "erase mtd5 failed"
if [ "$c5" -gt 0 ]; then
    bb dd if="$FWSRC" of=/dev/mtd5 bs=4096 skip=393 seek=0 count=$c5 conv=notrunc 2>>"$LOG" || die "firmware write mtd5 failed"
    bb sync
    vfy mtd5 0 $((c5 * 4096)) "$FWSRC" 393 $c5
else
    log "mtd5 gets no firmware bytes -- stays erased 0xFF"
fi

# ------------------------------------------------------------------- finish
bb sync
kill "$WDTFEED" 2>/dev/null
echo V > /dev/watchdog 2>/dev/null || log "WARN: watchdog V-close failed (reboot handles it)"
if echo "installed $(bb date)" > "$MARKER" 2>>"$LOG"; then
    bb rm -rf "$LOCK" 2>/dev/null   # p52-done now blocks re-runs; drop the lock
else
    log "WARN: could not create $MARKER -- keeping $LOCK as the re-run blocker"
fi
log "install complete: OpenIPC U-Boot + env + split firmware ($fsize B) written and verified"
log "stock backup: $BKDIR (incl. stock-8M.bin, the whole 8 MiB stock image with the MAC); log: $LOG"
log "rebooting into OpenIPC; expect its failsafe AP or its own network config"
bb sync
bb sleep 1
bb reboot -f || log "WARN: reboot command failed -- power-cycle manually"
exit 0
```

</details>
