# OpenIPC Wiki
[Table of Content](../README.md)

Licence plate reading in Majestic
---------------------------------

The camera reads the licence plates of the vehicles in its picture by itself,
with no server and no cloud: everything runs on the camera's neural processor
(NPU). A plate it reads shows up in the web interface, in the analytics
events, in the ONVIF metadata and, if you want, in the video itself, so that a
recorder keeps it.

There are two plate models:

- **`lpr-world-v2`** reads the plates of **nine countries**: Russia (and the
  Soviet-era format), the Netherlands, Germany, Belgium, France, Poland,
  Spain, Italy and China, and says which country each plate is from. It is
  the larger one, and it is in the images on NAND flash: NT98566 (ultimate),
  RV1126 and RV1109 (ultimate).
- **The first model** reads Russian and Soviet-era plates only. It is in the
  images on NOR flash (SigmaStar, Hi3516CV6xx, GK7205V5x0), which have no
  room for the nine-country model. There are two ways to replace it: put the
  nine-country model on an SD card (see
  [below](#the-nine-country-model-on-an-sd-card)), or choose it in your own
  firmware build: every model package (`sgsnpu-models`, `svpnpu-models`,
  `xmnpu-models`, `xmdpu-models` and the rest) has a "Licence-plate model"
  choice.

We especially want to hear from people who install cameras in these
countries: where plates read right, where they go wrong, and in what
conditions. How to send it is [at the end of the page](#feedback).

### What you need

- **A camera on one of the chips with a neural processor**, and an image that
  has the models:

  | chip | image | models |
  |---|---|---|
  | SigmaStar SSC378DE | ultimate | in the image, `.img` |
  | SigmaStar SSC338Q, SSC30KD, SSC30KQ | ultimate | in the image, `.img` |
  | HiSilicon Hi3516CV610, CV613 | ultimate | in the image, `.om`; only on a board with more than 64 MB of RAM |
  | Goke GK7205V500, V510, V530 | ultimate | in the image, `.xmm`; only on a board with more than 64 MB of RAM. The nine-country model is release v10 of [OpenIPC/xmnpu-models](https://github.com/OpenIPC/xmnpu-models/releases) (v9's does not read on this chip) |
  | Novatek NT98566 | ultimate | in the image, `.nvtm`; only on a board with more than 64 MB of RAM |
  | Rockchip RV1126, RV1109 | ultimate (the only image these chips have) | in the image, `.rknn` |
  | Xiongmai XM530V200 | lite | **not in the image**: the `.dpu` files of an [OpenIPC/xmdpu-models](https://github.com/OpenIPC/xmdpu-models/releases) release go on the SD card, and `lpr.modelDir` names their directory; `yolov8n.dpu` goes there too, to find vehicles (`objectDetect.npuModel`), because the detector in the image finds people only. Release v1 is the first model, for Russian plates; v2 is the nine-country model. A firmware build of your own can put the model in the image (the "Licence-plate model" choice of the `xmdpu-models` package), but it does not fit in 8 MB of NOR |

  The Hi3516CV608 runs the CV610's models, but on a board with 64 MB of RAM
  (which is the usual one) the neural processor does not start: there is not
  enough memory. The SSC377 and NT98562 have no ultimate image, and the lite
  images have no models. No other chip reads plates, the GK7205V200/V300 and
  Hi3516EV200/EV300 among them: they have no neural processor.

  A camera without the model files logs which files are missing and goes on
  detecting objects.
- **A recent nightly image.** The feature is new; older builds do not have
  it. To check a build: `curl http://localhost/api/v1/config.json` must have
  an `lpr` section, and `ls /usr/share/majestic/npu/lpr*` (on the XM530V200,
  the directory in `lpr.modelDir`) must list the model files: the
  nine-country model is `lpr-world-v2.json` with the `lpr-world-v2-*` and
  `lpr-spotter-v13b*` files, the first model is the `lpr_*` files. Without
  the section the build knows nothing about plates; without the files plate
  reading does not start even when the section is there, and the camera logs
  which files are missing. On the GK7205V5x0 and XM530V200 the nine-country
  model needs a Majestic built on 11 December 2026 or later
  (`master+02d1dfd`); an older one logs "does not load on the accelerator" on
  the XM530V200, and refuses v9's model on the GK7205V5x0.
- **Object detection on, with vehicles**: plates are read on the vehicles the
  object detector finds.

### How to turn it on

In the web interface:

1. **Settings → Events → Object detection**: turn on **Enable** and **Vehicles**.
2. **Settings → Events → Licence plates**: turn on **Read licence plates**.
3. Save. Plates start appearing in the **Plates read** list on the same page.

The same in `/etc/majestic.yaml`:

```yaml
objectDetect:
  enabled: true
  vehicles: true
lpr:
  enabled: true
```

On the XM530V200 the models are on the SD card, so you also give their
directory and the detector model that finds vehicles (the detector in the
image finds people only). For example, with the files of an
OpenIPC/xmdpu-models release copied to a directory `xmdpu` on the card:

```yaml
objectDetect:
  enabled: true
  vehicles: true
  npuModel: /mnt/mmcblk0p1/xmdpu/yolov8n.dpu
lpr:
  enabled: true
  modelDir: /mnt/mmcblk0p1/xmdpu
```

If object detection is off, or does not look for vehicles, the **Licence
plates** page warns you and says what to turn on.

### The nine-country model on an SD card

An image on NOR flash does not carry the nine-country model, but you can put
it on an SD card: `lpr.modelDir` gives Majestic the model directory on any
chip (the web interface does not show this setting; set it in
`/etc/majestic.yaml` or with `cli`). The files are all the `lpr-*` files of
the release for your chip:

| chip | release |
|---|---|
| SigmaStar SSC378DE | [OpenIPC/sgsnpu-models](https://github.com/OpenIPC/sgsnpu-models/releases) v4 |
| SigmaStar SSC338Q, SSC30KD, SSC30KQ | OpenIPC/sgsnpu-models i6e-v2 |
| HiSilicon Hi3516CV610, CV613 | [OpenIPC/svpnpu-models](https://github.com/OpenIPC/svpnpu-models/releases) cv610-v2 |
| Goke GK7205V5x0 | [OpenIPC/xmnpu-models](https://github.com/OpenIPC/xmnpu-models/releases) v10 |
| Xiongmai XM530V200 | [OpenIPC/xmdpu-models](https://github.com/OpenIPC/xmdpu-models/releases) v2 |

For example, with the files copied to a directory `lpr` on the card:

```sh
cli -s .lpr.modelDir /mnt/mmcblk0p1/lpr
killall -HUP majestic
```

The log should then say `Plates read with lpr-world-v2: 90 glyphs, 82 plate
formats, countries ru cn nl de be fr pl es it`. If a file is missing, the
camera says which. The vehicle detector stays the one in the image (except on
the XM530V200, see above). We have not yet run the nine-country model on
SigmaStar or Hi3516CV6xx hardware; if you try it, tell us how it does.

### How it works

- **Once per vehicle.** The camera looks at each vehicle it finds while the
  vehicle moves, and reads its plate at full resolution rather than from the
  scaled-down picture the detector uses: at the sensor's resolution on the
  SSC378DE, and from the main stream on the other chips. On the RV1126 and
  RV1109 all four outputs of the image processor (ISPP) are taken (main
  stream, second stream, JPEG snapshots and the detector), so the RGA
  graphics block cuts the vehicle out of a main-stream picture. The XM530V200
  has no free scaler, and there the CPU cuts it out. A plate is published
  when several **confident** reads agree (two by default, at least 60% on
  average), or when one read is at least 90% sure. After that the vehicle is
  not read again. The same vehicle coming back into the picture within a
  minute is one plate, not two.
- **An unsure read does not count.** A read counts only if the whole plate is
  read at 50% or more, its least sure character at 60% or more, and the plate
  is at least 16 pixels high in the picture. Otherwise two identical but
  unsure reads (of a headlight's glare, or a distant blurred vehicle) would
  make a false plate. The thresholds were set on 2,000 real plates: of the
  reads that count, about 1% are wrong on large plates, and 2–3% on plates
  18–24 pixels high.
- **A vehicle coming closer is watched on.** While a vehicle is not read with
  confidence and its box grows (it drives towards the camera, the plate gets
  bigger), the camera gives it extra tries. A standing vehicle is read at
  most once a second.
- **Glare.** If a cut-out plate is almost all white with no dark characters
  left in it (IR light or a headlight burning it out), an unsure read of it
  does not count, and it is marked "glare". A plate lit by the sun that
  still has dark characters reads as usual.
- **A radiator grille looks like a plate.** The most plate-like thing on a
  vehicle can be a grille, a sign or a sticker. If a read does not count
  (unsure, glare, too small), the camera reads the next plate-like rectangle
  on the same vehicle straight away, up to three per look. The first read
  that passes the thresholds counts, or, if none does, the most confident one
  (a glare read gives way to any read without glare, so that glare does not
  beat the plate itself). Each extra rectangle costs one read without the
  plate search (12 ms of neural processor on the NT98566).
- **An unconfirmed plate.** If a vehicle leaves (or the camera runs out of
  tries) without a confident read, the camera reports its best read once,
  marked "unconfirmed", if that read was at least 5% sure. A zero read of
  glare is not reported at all. If the same plate is confirmed later, it is
  published again, confirmed.
- **A still scene costs nothing.** If nothing in the picture moves, the
  camera does not look for plates. A standing vehicle whose plate has been
  read is not read again either.
- **Fallback** (`lpr.fallback`, on by default). If something moves but no
  vehicle is found, for example only the front of a car shows at a barrier,
  the camera looks for a plate in the moving part of the picture.
- **Formats.** A plate is confirmed sooner if it has a known format of one of
  the model's countries: Russian `А123ВС77`, `А123ВС777`, Soviet `Ж1234ЛП`,
  Dutch, German and so on; each country's formats are in the model itself. A
  plate in another format can be published too, but it takes twice as many
  agreeing reads. Letters that look the same in the Cyrillic and Latin
  alphabets are given in Latin: `A123BC77`.

### Settings

| key | default | what it does |
|---|---|---|
| `lpr.enabled` | `false` | read plates |
| `lpr.fallback` | `true` | look for a plate also where something moves and no vehicle is found |
| `lpr.minVehicleWidth` | `0` | vehicles narrower than this (in main-stream pixels) are not read; `0` is a twentieth of the picture's width |
| `lpr.confirmReads` | `2` | how many confident reads must agree for a plate to be published, 1 to 4; they must be at least 60% sure on average |
| `lpr.debug` | `false` | keep pictures of the last plates read (see below) |
| `lpr.modelDir` | empty | the directory of the model files; empty is `/usr/share/majestic/npu`. Needed on the XM530V200, where the models are on the SD card, and to use a model from a card on any chip |
| `lpr.model` | empty | which model to read with, by name (`lpr-world-v2`); empty is the one installed, and of several, the newest whose files are all there. The camera logs which model it reads with |

Changes apply as soon as they are saved; the camera does not need a restart.

If the picture is rotated (`image.rotate`), plate reading turns off, and the
settings page says so.

### Where the plates show

- **Web interface, Settings → Events → Licence plates, the Plates read list.** The last
  32 plates with their time, the overall confidence ("Whole plate", the
  probability that all characters are right at once) and a bar under each
  character: green if the character was read with confidence (90% and up),
  yellow if not. Each row says where the plate came from (a vehicle the
  detector found, or motion without a vehicle), how many tries it took and
  which reads agreed (the Details button). Unconfirmed plates are marked
  "Unconfirmed" and have a filter of their own. The list fills in when the
  page opens and then updates by itself.
- **`GET /api/v1/plates`**: the same 32 plates as JSON, newest first: the
  plate, its confidence (`conf`), its characters (`chars`), the reads that
  agreed (`agreedReads`), the plate's height in pixels (`plateHeight`), the
  number of tries (`looks`) and `"unconfirmed": true` on an unconfirmed one.
  With `?after=N` only reads newer than read N come back, which suits a
  recorder polling the camera. The camera keeps only the last 32 reads and
  loses them on a reboot: poll it more often than 32 vehicles can pass (once
  a second is plenty). For the camera's owner only: share links cannot reach
  this address.
- **`/api/v1/analytics` and `/ws/analytics`**: an event `"src":"plate"` with
  the plate in `text`, each character's confidence in `chars` (percent, one
  per character), the read's number in `read`, and `"unconfirmed": true` on
  an unconfirmed one. A plate is current for two seconds; then the event is
  withdrawn.
- **ONVIF**: in the metadata the plate is `tt:LicensePlateInfo/tt:PlateNumber`
  on the vehicle object, for recorders and VMSs that read ONVIF analytics;
  the confidence is in the `Likelihood` attribute. ONVIF has no "unconfirmed"
  mark, and `Likelihood` does not give it away: an unconfirmed plate can have
  a high confidence (a vehicle that left after a single 80% read, say). If
  the recorder needs to tell unconfirmed plates apart, take the plates from
  `/api/v1/plates`, `/ws/analytics` or NETIP.
- **NETIP** (XM recorders): the plate with its confidence in
  `CarPlateAccuracy`, and `"Unconfirmed": true` on an unconfirmed one.
- **The system log**: every published plate, with its country code.
- **Recordings**: with `records.metadata` on, the plates go into the
  recorded files' metadata.

Plates are kept in the camera's memory only. After a reboot the list is
empty.

### The plate's country

The nine-country model says which country each plate is from, and how sure
it is: the ISO 3166 country code in lower case (`ru`, `nl`, `de`, `cn` …) and
a confidence in percent. The model sees the country in the plate's picture,
and the format sharpens it: a plate that fits a country's formats weighs more
for that country. The camera adds up all of a vehicle's reads rather than
taking one.

- In the web interface, in the **Plates read** list: the country code in a
  box beside the plate ("NL") and the country's name.
- In `GET /api/v1/plates`, `/api/v1/analytics` and `/ws/analytics`: the field
  `"region":{"code":"nl","conf":94}`.
- In the ONVIF metadata: `tt:CountryCode` on the plate (two capital letters,
  `NL`) with the confidence in `Likelihood`.
- In the recordings' metadata (`records.metadata`) too.

The first, Russian model has no country: the `region` field does not appear,
and the camera does not make one up.

**Who can see the plates.** The plate list (`/api/v1/plates`) and the
pictures are for the camera's owner only. But the analytics events
(`/api/v1/analytics`, `/ws/analytics`) and the ONVIF metadata are open to
accounts allowed to watch video only: such users see the plates of passing
vehicles as they are read. Keep this in mind when you give someone access to
video only.

**Unconfirmed plates and alarms.** An unconfirmed plate is the camera's
guess: `X401XX150`, say, for a vehicle whose plate is `X404XX150`. Do not
act on it (open a barrier, raise an alarm from a list): wait for a confirmed
plate, or check it against the pictures.

### How many vehicles were read in the last hour

Above the list on the Licence plates page, the "Last hour" line says how many
vehicles the camera saw in the last hour and how each ended: plate read,
unconfirmed, plate in glare, plate too small, no plate found, plate
unreadable. In `GET /api/v1/plates` it is the `vehicles` field.

What to do if there are many:

- **in glare**: the plates are burnt out, mostly at night under IR light:
  lower the IR power or the exposure;
- **too small**: the plate is under 16 pixels high in the picture: zoom in,
  or put the camera closer to where vehicles pass.

### Pictures as evidence (debug mode)

To check that the camera read a plate right, turn on **Debug: keep pictures
of the reads** (`lpr.debug: true`). It is off by default.

The camera then keeps two pictures for each of the last 12 plates read:

- **the vehicle** as the reader saw it, with the plate outlined (about
  35 KB);
- **the plate itself**, cut out and straightened, exactly what was read
  (about 4 KB).

The pictures show in the **Plates read** list beside the plate; a click opens
them at full size. They are also at
`/api/v1/plates/<read number>/vehicle.jpg` and `.../plate.jpg`, for the
owner only as well.

The pictures are kept in memory, not on a card. Turning off debug mode or
plate reading deletes the pictures already taken; the plates stay in the
list.

The pictures show other people's vehicles and plates, that is, personal
data. Turn this mode on to check and tune, not for good.

### Plates in the video, for a recorder

If a recorder records only video, the plates can go into the picture itself
through the OSD. A guard looking through a recording then sees both the
vehicle and its plate.

There are two ways, both set in the overlay's template (**Camera → OSD**, the
**Licence plate** item of the template builder):

- **A board** (SigmaStar only): `%{plates}` at the start of the template. The
  last 8 plates (or `%{plates:N}`, up to 16), newest at the top, each with its time. Each
  character is green if read with confidence and yellow if not; an
  unconfirmed plate is all yellow, with a `?` at the end. A new plate has a
  white frame for 10 seconds. Text after the code becomes the board's title.
  The board is drawn in 0.7 of the clock's font size; the overlay's `size`
  scales it further. On other chips `%{plates}` shows only the latest plate,
  as a single line.
- **A single line**: `%{plate:N}`: one plate with its time,
  `12:31:05 A123BC77`, where `N` says which one counting from the end (1 is
  the latest, up to 32). Such lines can go anywhere in the picture, one per
  overlay.

Both can drop a plate after a time: `%{plates:8:30m}` shows only plates
younger than 30 minutes, `%{plate:1:90s}` younger than 90 seconds. Units:
`s`, `m`, `h`; a number without a unit is minutes. Without a time a plate
stays until newer ones push it out. A plate not from today shows the date
instead of the seconds: `27.11 23:59`.

Example:

```yaml
osd:
  enabled: true
  overlays:
    1:
      template: "%{plates} Gate 2"
      anchor: top-right
    2:
      template: "Before it: %{plate:2}"
      anchor: bottom-left
```

Plates in the video are seen by everyone who sees the video: RTSP viewers,
share links, the recorder and everyone with access to the recordings. The
plate list in the web interface, by contrast, is for the owner only. Weigh
this before turning it on.

### Performance

Measured on the lab's cameras:

| chip | plate read, neural processor | object detector (yolov8n) | picture for the read arrives after |
|---|---|---|---|
| SigmaStar SSC378DE | 17–19 ms | 35–38 ms | 270–290 ms |
| SigmaStar SSC338Q, SSC30Kx | ~45 ms | 29 ms | 14–102 ms, usually 36 |
| HiSilicon Hi3516CV608 | 43 ms | 86 ms | 7–98 ms, usually 39 |
| Goke GK7205V510 | 20–35 ms (first model: 23) | 25.5 ms | 8–95 ms |
| Novatek NT98566 | 25 ms (first model: 19–26) | 16.5 ms | 33–67 ms; up to 0.5 s, see below |
| Rockchip RV1109 | 17.5–18 ms | 32 ms | 29–38 ms |
| Xiongmai XM530V200 | 200–280 ms (first model: 126) | ~188 ms | 74–116 ms |

- The RV1109 was measured with its neural processor at 600 MHz, the clock
  the firmware sets (934 MHz on the RV1126).
- The nine-country model reads the plate whole and also row by row, about
  one and a half times the work of the first model. On the NT98566 that is
  25 ms instead of 19.5 on the same pictures; the table has the nine-country
  model's numbers for the NT98566, GK7205V510 and XM530V200, and only the
  first model's on the other chips.
- A "read" is finding the plate on the vehicle, straightening it and reading
  its characters. If the first rectangle found is not a plate, each next one
  adds a straightening and a read (12 ms on the NT98566).
- "Picture arrives after" is the time from the decision to read a vehicle to
  the picture it is read from. The longer it is, the further a fast vehicle
  gets; the camera aims ahead along the vehicle's motion.
- On the NT98566 with a sensor wider than 2560 pixels, a full-size main
  stream and JPEG snapshots on (`jpeg.enabled`), the picture for a read comes
  from the JPEG snapshots and arrives after 100–479 ms: the main stream is
  kept compressed there, to fit in memory. With JPEG snapshots off, or a
  smaller main stream, it arrives after 33–67 ms.
- The Hi3516CV610 and CV613 have not been measured on hardware yet: their
  neural processor is five times the CV608's on paper (1 TOPS against 0.2),
  with the same models.
- The main stream keeps its frame rate with one read a second (SSC378DE:
  3840×2160, 30 frames a second) or one every two seconds (NT98566). On the
  RV1126 and RV1109, also when vehicles are read on almost every detector
  frame.
- Extra memory: 4.5 MB of video memory on the SSC378DE, 5.6 MB on the CV608,
  about 8 MB of pool and 2.5 MB of process memory on the NT98566, 4.8 MB of
  process memory on the XM530V200, 1.2 MB of process memory on the RV1109.
- An 8-line board in 4K video takes 800×704 pixels, is redrawn only on a new
  plate and does not lower the frame rate.

### Which chip to choose

If the camera is chosen for plates, by these measurements:

1. **RV1109, RV1126**: a read on the RV1109 is as fast as on the SSC378DE,
   the picture arrives after 30–40 ms, and everything is in the image these
   chips ship with. The RV1126 has the same neural processor at a higher
   clock.
2. **SSC378DE**: fast reads, the plate is read at the sensor's resolution,
   and it has been tested the most. Its weak point: the picture arrives
   after 0.3 seconds.
3. **SSC338Q, SSC30Kx** and **GK7205V5x0**: the picture arrives quickly;
   the GK7205V5x0 computes twice as fast.
4. **Hi3516CV610, CV613**: on paper they could rank high, but they have not
   been tested on hardware. The **CV608**'s detector is the slowest of all
   but the XM530V200's, and on a board with 64 MB of RAM it does not work at
   all.
5. **NT98566**: fast compute and a fast picture, but with a wide sensor at
   full size and JPEG snapshots on, the picture arrives after 0.3–0.5
   seconds; no plates in the video.
6. **XM530V200**: the slowest, and the models go on an SD card.

Chips without a neural processor (GK7205V200/V300, Hi3516EV200/EV300 and
others) do not read plates.

### Accuracy

The nine-country model as it runs on the camera (quantized, as on
SigmaStar), on real plates it was not trained on, reads exactly right
**98.7%** of Russian plates, **93.2%** of Dutch plates, **95.1%** of Chinese
plates (the CRPD set) and **90.3%** on the hard pictures of CCPD (tilt,
blur, bad weather), no more than half a percent below the full model on a
computer. This is a check on pictures where the plate's position is known in
advance. How well it all works on real cameras at roads and barriers (by
day, at night under IR light, at an angle, in dirt and snow) we do not know
yet. That is exactly the feedback we need.

### Limitations

- The nine-country model is in the NAND images only (NT98566, RV1126,
  RV1109); the other chips have the first model, Russian and Soviet-era
  plates only, and can take the nine-country model from an SD card (see
  above) or a firmware build of your own. Plates of other countries
  (Belarus, Kazakhstan, Ukraine, the United Kingdom and so on) the model
  does not know; it may give something similar, but do not rely on it.
- Motorcycle, transit and other special plates have not been tested.
- With the picture rotated (`image.rotate`), plate reading is off.
- The board of plates in the video (OSD) is drawn on SigmaStar only; the other
  chips show single lines.
- Plates and pictures do not survive a reboot.

### Feedback

Any feedback is welcome, especially:

- **misreads**: what the plate was and what the camera read;
- **unconfirmed plates** (Unconfirmed) with the pictures from debug mode:
  these are exactly the cases the model is unsure about;
- **the "Last hour" line** from your camera, if it has many plates in glare
  or too small, and how the camera is mounted;
- **conditions**: distance to the vehicle, angle, time of day, IR light,
  weather, the main stream's resolution;
- **plates the camera did not find at all**;
- **plates of other countries**: if you need them, say which countries and
  how many cameras;
- **wrong countries**: if the camera mixes up a plate's country.

The most useful thing is the pair of debug pictures (the vehicle and the cut
out plate) for a misread: they show where exactly the camera went wrong.
Remember the pictures show other people's plates: send pictures of your own
vehicles, or of those whose owners agree.

Write here: [github.com/OpenIPC/majestic/issues](https://github.com/OpenIPC/majestic/issues),
with "LPR" in the title.
