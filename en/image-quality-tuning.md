# OpenIPC Wiki
[Table of Content](../README.md)

Overview
--------

Each SoC manufacturer has its own software to adjust picture quality:

* HiSilicon - PQTools
* Novatek - isptool
* Fullhan - Coolview
* SigmaStar - its own IQ tool, which it gives only to its SDK licensees. OpenIPC
  has none, so see [SigmaStar: the sensor `.bin` files](#sigmastar-the-sensor-bin-files)
  for what the camera uses instead

## HiSilicon based boards

### EV300 family

#### Run server module on OpenIPC boards

```console
$ pqtools

.....

dev mounted
libs mounted
pqtools:begin to run
the s32Result is 1
g_bUseSpecAWB is 0
port is : 4321

<HI_PQT_Network_Init>(1486)bind ok!
pqtools:server(port:4321)begin to listen
pqtools:Waiting for connection from client!
```

#### Run server module on XM boards

For sake of simplicity we wse public NFS server:

```console
$ mount -o nolock 95.217.179.189:/srv/ro /utils/
$ cd /utils/ittb_ev300_V1.0.1.2/
$ LD_LIBRARY_PATH=lib ./ittb_control

...
pqtools:Waiting for connection from client!
```

#### Run client software on Windows

Download and install [MATLAB Compiler Runtime][mcr].

Download [PQTools][pqt] and extract a zip archive somewhere on your PC.

Launch `HiPQTools.exe`, select `Hi3516EV200_V1.0.1.2`, type IP address of your
camera and click `OK`.


### Goke boards (gk7205v200, gk7205v210, gk7205v300)

Same shape, different build of both halves. On the camera:

```console
$ pqtools
```

It fetches the board-side server and starts it. On the PC, use the Goke build
of PQTools rather than the EV300 one — they are not interchangeable, and a
profile exported through the wrong one will not load back (see *If the camera
refuses the file* below).

Download [PQTools for Goke][pqt-gk].

While you are tuning: `isp.externalTuner`
-----------------------------------------

The camera tunes itself while you are tuning it, and the two write the same
settings.

- **Four ladders follow the light**, pushed about every ten seconds: dynamic
  range, dehaze, gamma and 3D noise reduction. Dynamic range and dehaze are
  keyed on gain, gamma on exposure.
- **Automatic image tuning** moves contrast, saturation and dehaze every
  couple of seconds. It does not touch brightness or hue — see
  [Automatic image tuning](automatic-image-tuning.md).

So a value you set in PQTools can be gone before you have finished looking at
it — switch to another tab and back, and it reads as though the camera ignored
you.

Hand the camera over for the length of the session:

```console
$ cli -s .isp.externalTuner true
```

No restart, and the video keeps running. While it is set the camera stops
writing the image pipeline: the ladders stand down, automatic tuning stops,
and a day/night change does not re-read the profile. Give it back when you are
done:

```console
$ cli -s .isp.externalTuner false
```

The camera takes the picture back within about ten seconds, and reconciles a
day/night change that happened while you had it.

**Nothing you do in PQTools is saved by this.** It stops the camera
overwriting you; it does not write anything down. Export your `.bin`, or
download the text profile, before you clear the key.

Available from the late-September 2026 nightly builds. On an older build it
takes two steps, and they are not equivalent — one is for the session, the
other is permanent:

```console
$ cli -s .image.tuning false
```

stops automatic image tuning, live and without interrupting the video. Set it
back to `true` when you are done.

The ladders need the profile edited: set `Enable` to `"0"` in the ladder
sections you are tuning — each has a daylight section and an `ir_` twin — in a
**copy** of the profile, and point `isp.iqProfile` at the copy. That silences
those ladders for as long as the camera runs that file, so keep the original
and put it back afterwards.

One group needs the text profile edited by hand whatever you do: the
asymmetric tone-mapping controls on the dynamic-range page — asymmetry, second
pole, compress and stretch. The text format has no place to write those as a
single value; they exist only as an ISO ladder, and a reading taken off a
camera is one rung of it. So tune them live to find the numbers you want, then
write them into the ladder rows for the light you tuned under, in both the
daylight section and its `ir_` twin.

Keeping the picture you tuned
-----------------------------

PQTools changes the running camera and nothing else. Close it, or reboot, and
the tuning is gone. To keep it, export it from PQTools as a **`.bin`** profile,
put that file on the camera, and point the camera at it.

### 1. Export from PQTools

Use PQTools' own export. You get a single binary file — on a gk7205v300 it is
100904 bytes; the size differs by SoC, and that exact size matters, so do not
edit or convert the file.

### 2. Put it somewhere that survives a reboot

`/tmp` does not. Anywhere under `/etc` does — the camera keeps a writable
overlay there:

On the camera:

```console
$ mkdir -p /etc/sensors/iq
```

Then from the PC, with the exported file beside you:

```console
> scp tuned.bin root@<camera>:/etc/sensors/iq/tuned.bin
```

Copy it, do not retype or paste it — the exact byte count is part of what makes
the file valid.

### 3. Point the camera at it

```console
$ cli -s .isp.iqProfile /etc/sensors/iq/tuned.bin
```

Or set **Image quality profile** on the camera's settings page. Either way the
camera picks the profile up on its own — no restart, and the video keeps
running.

**The name matters.** A file whose name ends in `.ini` is read as a text
profile; anything else is read as a PQTools binary profile. Call the file
`tuned.bin`, `tuned.pq`, anything — just not `something.ini`.

The camera reports which profile it took and whether it loaded. The picture is
the real test: look at it before and after.

**What a binary profile covers.** All of the imaging settings — it is a
picture of the whole imaging block, not a list of the ones somebody changed —
so the camera applies none of its own defaults over the top of it.

> **This changed in late September 2026.** Earlier builds wrote their own
> sharpening, noise reduction and local contrast over an accepted profile,
> a moment after accepting it. Those three were silently not yours. If you
> tuned them and the camera never looked right, that is why; re-import on a
> current build and they survive.

Two things it does not carry, whatever build you are on:

- **Anything that follows the gain.** A binary profile is one set of values,
  taken at one moment, so dynamic range and dehaze hold what was imported
  instead of tracking the light. A text profile carries those as ISO tables,
  and a camera on a `.bin` has none. Fine on a bench; think before shipping a
  camera that way.
- **3D noise reduction**, which is not part of the imaging block the file is a
  picture of — so the camera writes its own table there, on a `.bin` exactly
  as it would with no profile at all.

### 4. To bake it into a firmware image

Put the file in the image's overlay, at the same path, and set
`isp.iqProfile` in the `majestic.yaml` the image ships. Every camera flashed
with that image then comes up on your tuning.

### If the camera refuses the file

The camera reports a size mismatch — the profile it was given against the size
a profile for this camera has to be. That means the file came from somewhere
else: a different SoC, a different SDK generation, or a different build of
PQTools.

A binary profile is not portable and cannot be converted. Export it again from
a camera of the same kind, through the PQTools build for that kind.

SigmaStar: the sensor `.bin` files
----------------------------------

A SigmaStar camera keeps its picture tuning in one binary file per sensor, in
`/etc/sensors/` — `imx335.bin`, `sc2335.bin` and so on. It is the same kind of
thing as a HiSilicon profile (colour, gamma, noise reduction, sharpening, the
exposure route), in SigmaStar's own format.

### Where the files come from

They are not built. They come from camera and SDK vendors, made with
SigmaStar's own tuning tool, and the firmware carries them as they are, one set
per chip family:

```
general/package/sigmastar-osdrv-<family>/files/sensor/configs/<sensor>.bin
```

in [OpenIPC/firmware](https://github.com/OpenIPC/firmware/tree/master/general/package)
— `infinity6` (SSC325, SSC325DE), `infinity6b0` (SSC333, SSC335, SSC337 and
their DE versions), `infinity6c` (SSC377 and SSC378 in all their versions) and
`infinity6e` (SSC338Q, SSC30KQ, SSC30KD). A build installs every
file for the family into `/etc/sensors/`, or only the board's own sensor when
the board sets one. A file is specific to the chip family as well as to the
sensor, so an `imx335.bin` from `infinity6e` is not a substitute for the
`infinity6c` one.

The FPV images add their own, tuned for a fast shutter, named
`<sensor>_<family>.bin` (`imx415_infinity6e.bin`, `imx335_infinity6c.bin`).
Older guides call these `imx415_fpv.bin` and `imx335_fpv.bin`; those names were
retired, and current images do not have them.

There is no tool in OpenIPC that makes one of these files, and no way to turn a
HiSilicon `.ini` or `.bin` into one. If your sensor has none:

- **Take it from the stock firmware.** The vendor's own firmware for your camera
  almost always carries the file its picture was tuned with. Unpack your
  [backup](backup-stock-firmware.md) (`binwalk -e` finds the squashfs) and look
  for a `.bin` named after the sensor, often beside the vendor's other IQ files.
  [Tapo C120](device-tapo-c120.md) is a worked example.
- **Borrow a sibling.** A file for another sensor from the same manufacturer
  and the same chip family is the usual stopgap. Expect the colour to be off;
  it will not damage anything.

To add one to a build, put it in that `configs/` directory and add the sensor's
name to the `case` in the family's `load_sigmastar` script, which is what
[firmware#1825](https://github.com/OpenIPC/firmware/pull/1825) did for the
SC3336.

### Which file a camera uses

The camera names the file after the sensor it detected — `ipcinfo -s` prints
that name — and loads `/etc/sensors/<sensor>.bin`. To use another file, point
`isp.sensorConfig` at it, either as a full path or as a bare sensor name:

```sh
cli -s .isp.sensorConfig /etc/sensors/imx335.bin
killall -HUP majestic
```

The FPV images set `isp.sensorConfig` to their `<sensor>_<family>.bin` file on
first boot. A file you copy to the camera yourself lands in the overlay, so it
survives a reboot and an ordinary upgrade, and goes away with `firstboot`.

What a `.ini` profile does, and does not, carry
-----------------------------------------------

Cameras ship text profiles in `/etc/sensors/iq/`, one per sensor. These are the
vendor's tuning files, and they are large — a couple of dozen sections.

> **This changed in September 2026.** The camera used to read two sections of
> such a file and ignore the rest, so editing most of one changed nothing.
> Builds from late September 2026 read most of it. If you tried this before
> and it did nothing, try again on a current build.

On the gen-4 families — hi3516ev200/ev300, hi3516cv500/av300, gk7205v200,
gk7205v300 and gk7205v500 — sharpening, noise reduction, dynamic range, local
contrast, dehaze, defect pixels, the auto-exposure route and the metering
weights are read, and so are white balance, the colour matrices and saturation,
along with the ISO-indexed ladders for dynamic range, dehaze, gamma, noise
reduction and black level. gk7205v210 shares the gk7205v200 build, so it
behaves the same.

On the Hi3516CV610 family, sharpening, noise reduction, demosaicing, 3D noise
reduction, local contrast, dehaze, defect pixels, the metering weights,
chromatic aberration, saturation, the auto-exposure section and route, and the
gamma ladder are read. A stock camera's own file for these chips, with its
`cl_` sections by day and `ir_` by night, reads as it stands.

Nothing is read on the older families, whose profiles are written in a
different vocabulary.

Each of those sections appears twice in a vendor profile: once for daylight,
and once with an `ir_` prefix for when the IR-cut filter is out of the light
path. The camera switches between the two halves as it moves between its day
and night settings.

The camera prints a summary at startup naming the profile it read, which half
of it, and anything in the file it could not use or does not read. If an edit
appears to change nothing, that summary is the first thing to check.

> **The gamma ladder started working in late September 2026, and the picture
> moves.** Three of the six profiles the EV200 family ships — `f23.ini`,
> `imx335.ini` and `sc2335.ini` — wrote the two threshold arrays of their
> gamma sections in different units, one as ISO numbers and one as exposure
> numbers. There is no reading of such a pair that works, so the camera
> refused the section and gamma stayed wherever the sensor's own driver left
> it. Two of those three are what the images actually install.
>
> Current builds ignore the array that is in the wrong unit and switch on the
> other, and the shipped files have been corrected to match, so a camera now
> runs the gamma curves its profile was tuned with. Measured on a hi3516ev300
> with an IMX335 against a colour chart: highlights rise about 24 levels of
> luma, midtones about 13, and the deepest shadow patch falls about 14. It is
> a contrast curve appearing where none was applied before. If you tuned
> around its absence, that tuning wants revisiting.

Two traps worth knowing before editing a ladder:

- **`[dynamic_dehaze]` does nothing until `isp.dehaze` is `-1`** — on the
  families that have that key, which is hi3516ev200/ev300 and
  gk7205v200/v300/v500. Any other value puts the dehaze block in manual mode,
  where the automatic strength the ladder writes is ignored. `-1` hands the
  block to the profile, and automatic image tuning then leaves that one knob
  alone and goes on tuning the rest — it takes effect live, without a
  restart. The default is unchanged, so no camera moves without being told
  to. Elsewhere the key does not exist and the ladder simply runs.
- **The ISO counts written in a shipped profile are not always the array
  lengths.** Some files declare one count and list one more value than that.
  The camera reads the arrays for what they hold and requires them to agree
  with each other, rather than trusting the count.

A section whose values do not parse — a row shorter than the chip's table, a
value out of range — is refused whole rather than applied in part.

`isp.*` settings in `/etc/majestic.yaml` are applied on top of the profile, so
where both have an opinion the setting wins. See
[Majestic configuration](majestic-config.md).

### Getting your tuning back out as text

There is no converter from a `.bin` to a `.ini`, and there cannot be one: a
binary profile carries no record of which named setting any part of it came
from, so there is nothing for a converter to read.

What works is the other direction — asking the camera what it is currently
running. From the late-September 2026 nightly builds:

```console
> curl -u root:PASSWORD -o profile-day.ini \
      http://<camera>/api/v1/isp/profile.ini
```

That writes the camera's live image settings out as an `.ini` in the same
vocabulary the shipped profiles use, and it loads straight back in through
`isp.iqProfile`. So a PQTools session, or a `.bin` imported once, can be turned
into text you can read, edit, diff, send to somebody else or bake into an
image.

Three things are deliberately not in that file, each said in its own comments
where you would otherwise go looking:

- **The day/night half the camera was not in.** It holds one set of settings,
  not two, so a camera in its night settings writes out `ir_` sections. To
  capture both, download once in daylight and once at night — under **two
  different names**, as above, or the second overwrites the first. A camera
  running a `.bin` has no halves at all; the file says so at the top and
  writes out the one set there is.
- **An ISO-indexed ladder from a file that has changed.** The camera holds
  the rung it is running at, not the ladder that produced it, so the ladders
  (the 3D noise reduction table included) are copied from the profile file
  they were loaded from. If that file has been edited since it was loaded, the
  copy is refused and a comment names each ladder left out, rather than show
  tuning the camera is not running. A ladder switched off in the profile is
  not copied either.
- **One dynamic-range setting**, for the same reason in a smaller way. Where a
  ladder is driving it the file says so in place of the number; with no ladder
  loaded it is ordinary tuning and is written out normally.

The black level the camera is subtracting is not a section, but the file
carries it as a comment, with whether the sensor's own calibration set it or a
black-level ladder did. A wrong one crushes and tints the shadows, and nothing
else in the file would show it.

One more caveat: the auto-exposure section is what the camera is *running*,
which is not the profile's values if you have set `isp.aeSpeed`,
`isp.aeTolerance`, `isp.aeBlackDelay` or `isp.aeWhiteDelay` — those are applied
on top. The file carries a comment saying so.

Verified on a gk7205v300 with an IMX335 sensor, running the IMX335 profile the
images ship: nine sections download and load back section for section.

Exporting again then gives an identical file. That holds from the first
export, a profile with a dynamic-range ladder included: the file leaves the
ladder-driven setting out but carries the ladder, so loading it puts the same
ladder back in charge.

Downloading while `isp.externalTuner` is set gives you that setting too: with
the ladder stood down, what the camera holds is what you put there, which is
the one number you were trying to capture.

### Which profile a camera picks on its own

With `isp.iqProfile` unset the camera looks for
`/etc/sensors/iq/<sensor>.ini` matching the sensor it detected, and falls back
to `/etc/sensors/iq/default.ini`. An explicit setting always wins.

> **This changed in September 2026 too.** The camera used to go straight to
> `default.ini`, which is a fixed link to one sensor's profile per SoC family
> — so an IMX335 camera could be running the IMX307 tuning with `imx335.ini`
> installed beside it. On an older build, point `isp.iqProfile` at the file
> named after your own sensor.

[mcr]: https://ssd.mathworks.com/supportfiles/MCR_Runtime/R2012a/MCR_R2012a_win32_installer.exe
[pqt]: https://openipc.org/utilities
[pqt-gk]: https://github.com/openipc/pqtools/raw/master/gk7205v200/PQTools.tgz

