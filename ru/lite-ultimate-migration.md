# OpenIPC Wiki
[Оглавление](../README.md)

Переход между lite и ultimate без UART
--------------------------------------

Ultimate — расширенная прошивка: драйверы Wi-Fi, ZeroTier, MQTT-клиент Mosquitto
(собственная [поддержка MQTT](../en/majestic-mqtt.md) в Majestic есть и в lite) и, для
большинства чипов, модели, которые нужны
[распознаванию объектов](../en/object-detection.md#which-cameras) и следованию PTZ. Ей нужна **NOR-флешка на 16 МБ**. Здесь описано, как перевести
камеру с lite на ultimate и обратно по сети, сохранив настройки: пароли,
SSH-ключи, `majestic.yaml` и всё остальное в `/overlay`.

Последовательная консоль не нужна. `sysupgrade` проверяет всё, что может, до того,
как тронуть флешку, и при проблеме отказывается начинать. Защиты нет только от
**пропадания питания во время записи флешки** (около минуты). Делайте это на камере с
надёжным питанием, и в любом случае сначала сделайте резервную копию, как описано ниже.

### 1. Что у вас сейчас

На камере:

```console
root@openipc:~# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00040000 00010000 "u-boot"
mtd1: 00010000 00010000 "env"
mtd2: 00fb0000 00010000 "firmware"
mtd3: 001e0000 00010000 "kernel"
mtd4: 00dd0000 00010000 "rootfs"
mtd5: 00730000 00010000 "rootfs_data"
```

Если `mtd2` — это `firmware`, как здесь, размер флешки виден по ней: `00fb0000` — это
16 МБ, `007b0000` — 8 МБ. На 8 МБ ultimate не помещается, дальше читать не нужно.

Если `mtd2` — это `kernel`, на камере ещё старая разметка с отдельными разделами ядра и
rootfs. Сложите все размеры, кроме `firmware`, если он есть ниже в списке (он
перекрывает остальные): `0x1000000` — это 16 МБ, `0x800000` — 8 МБ. Переразмечать
вручную ничего не нужно: обновление ниже заодно переведёт камеру на текущую разметку
([NOR split layout](../en/nor-split-layout.md)).

`grep BUILD /etc/os-release` покажет, что за прошивка стоит сейчас.
`BUILD_OPTION` — это `lite` или `ultimate`. `BUILD_PLATFORM` с двумя
подчёркиваниями (`hi3516ev300_lite_xm-85h50ai`) означает **профиль устройства**
из [OpenIPC/builder](https://github.com/OpenIPC/builder). Переводите его на
другой профиль того же устройства из релизов builder, а не на общую прошивку:
в профиле драйверы и настройки этой платы.

### 2. Резервная копия всей флешки

На компьютере, подставив адрес и пароль камеры:

```console
$ ssh root@192.0.2.10 'for m in $(sed -n "/firmware/d; s/^mtd\([0-9]*\):.*/\1/p" /proc/mtd); do cat /dev/mtdblock$m; done' > camera-backup.bin
$ ls -l camera-backup.bin
-rw-r--r-- 1 user user 16777216 ... camera-backup.bin
```

Команда читает все разделы из `/proc/mtd`, кроме `firmware`, в том порядке, в каком они лежат на
чипе (почему не подойдёт маска оболочки, объяснено в
[Backing up firmware](../en/backup-stock-firmware.md)). Это для старой разметки. Если
`mtd2` — это `firmware`, читайте только `mtdblock0`, `mtdblock1` и `mtdblock2`:
`kernel`, `rootfs` и `rootfs_data` лежат внутри `firmware`:

```console
$ ssh root@192.0.2.10 'cat /dev/mtdblock0 /dev/mtdblock1 /dev/mtdblock2' > camera-backup.bin
```

Размер файла должен быть ровно 16777216 байт. Сохраните этот файл. В нём вся камера:
по нему можно вернуть что угодно, а мы можем в точности воспроизвести проблему
(см. [Если что-то пошло не так](#если-что-то-пошло-не-так)).

В нём же лежат хэш вашего пароля, ключи Wi-Fi и SSH, так что не выкладывайте
его публично.

### 3. Репетиция на компьютере (по желанию)

[qemu-hisilicon](https://github.com/OpenIPC/qemu-hisilicon) запускает вашу
копию как виртуальную камеру, вместе с её загрузчиком. Можно сначала проделать
весь переход там и увидеть результат, не трогая настоящую камеру.

Рецепт проверен на `hi3516ev300`. В README проекта указано, на каких SoC
загружается Linux. На компьютере с Linux:

```console
$ git clone https://github.com/OpenIPC/qemu-hisilicon && cd qemu-hisilicon
$ bash qemu/setup.sh            # сборка QEMU, один раз
$ cp ../camera-backup.bin rehearsal.bin
$ ./qemu-src/build/qemu-system-arm -M hi3516ev300,sensor=none,flash-file=rehearsal.bin \
    -m 128M -nographic -serial file:console.txt -monitor none \
    -nic user,hostfwd=tcp::2222-:22
```

В имени машины укажите свой SoC. Работайте с **копией**: всё, что пишет
виртуальная камера, попадает в этот файл.

- Через минуту она отвечает на `ssh -p 2222 root@127.0.0.1` с паролем вашей
  камеры.
- Проделайте на ней обновление, описанное ниже. В `console.txt` видны
  загрузка и прошивка.
- Картинки не будет: сенсора у виртуальной камеры нет, и стример может не
  запуститься. Репетиция проверяет разметку, загрузку и настройки.

### 4. Переход на другой вариант

Сначала проверьте, что нужный пакет опубликован: в
[релизе прошивки](https://github.com/OpenIPC/firmware/releases/tag/latest), а для профиля
устройства — в [релизе builder](https://github.com/OpenIPC/builder/releases/tag/latest).
Его имя заканчивается на `-nor-split.tgz` или `-nor-<вариант>-split.tgz`. Пакеты без
`-split` старые и больше не собираются, их не берите.

Затем на камере:

```console
root@openipc:~# sysupgrade --force_ver \
    --url=https://github.com/OpenIPC/firmware/releases/download/latest/openipc.hi3516ev300-nor-ultimate-split.tgz
```

Подставьте свой SoC в имя файла.

- `--force_ver` нужен, потому что ночные сборки lite и ultimate имеют одну и ту
  же версию. Без него sysupgrade напишет `Same version, nothing to update` и
  перезагрузится, ничего не записав.
- Не добавляйте `-z`. Без него `sysupgrade` сначала обновляет сам себя, а старой версии
  это нужно, чтобы понять такой пакет.
- Профилю устройства нужен ещё и `--force_soc`, а также его собственный образ:
  `https://github.com/OpenIPC/builder/releases/download/latest/<soc>_ultimate_<устройство>-nor-split.tgz`.

Когда начнётся запись, SSH-сессия оборвётся. Камера перезагрузится сама и сохранит
настройки. Если они не помещаются рядом с большей прошивкой, `sysupgrade` сообщит об этом
и ничего не запишет: уберите лишнее из `/overlay` (старые копии, логи) или добавьте `-n`,
чтобы начать с заводских настроек. Тогда камера поднимется **непринятой**, без пароля (см.
[Сброс к заводским настройкам и «непринятая» камера](first-boot.md)).

### 5. Проверка и адрес будущих обновлений

```console
root@openipc:~# grep BUILD_OPTION /etc/os-release
BUILD_OPTION=ultimate
root@openipc:~# fw_printenv upgrade
```

Если последняя команда вывела адрес, будущие обновления берутся оттуда, и он всё ещё
указывает на прежний вариант: следующий `sysupgrade -k -r` вернул бы его. У профиля
устройства такой адрес есть всегда. Замените его:

```console
root@openipc:~# fw_setenv upgrade <URL, с которого только что прошились>
```

Если выведено `## Error: "upgrade" not defined`, менять ничего не нужно.

### Обратно на lite

Точно так же, с пакетом lite: `openipc.<soc>-nor-lite-split.tgz` или собственный профиль
lite этого устройства, если он есть в релизе builder. Место, которое занимал ultimate,
достанется настройкам.

### Если что-то пошло не так

- **`sysupgrade` отказался.** Он печатает причину, и ничего не записано.
- **Он пишет, что в пакете нет ядра или rootfs, или не может его распаковать.** На камере
  старый `sysupgrade`, который не обновил сам себя. См.
  [Firmware from before the split layout](../en/sysupgrade.md#firmware-from-before-the-split-layout).
- **Камера не вернулась.** Понадобится UART: см.
  [Recovery from U-Boot](../en/nor-split-layout.md#recovery-from-u-boot). Программатором
  можно записать обратно и вашу резервную копию.
- Откройте issue в [OpenIPC/firmware](https://github.com/OpenIPC/firmware/issues), приложив
  вывод `sysupgrade`, а также `cat /proc/mtd` и `fw_printenv` до перехода. Уберите из
  `fw_printenv` пароли Wi-Fi. Саму копию отправляйте только **лично**, не прикладывая к
  issue: в ней ваши пароли и ключи.
