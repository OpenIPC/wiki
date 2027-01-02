# OpenIPC Wiki
[Table of Content](../README.md)

Majestic Streamer
-----------------

### Preamble

Majestic is a video streaming application, the heart of our firmware (in
relation to camera/video surveillance functionality). Majestic is configurable
via /etc/majestic.yaml file, and has many features/services enabled by default.
Unneeded options can be switched off for better security and performance. See /etc/majestic.full for configuration options.

### Lite, Ultimate and FPV

Majestic is published in three flavours. They are one streamer with a different
set of optional parts compiled in, picked for what the camera is *for* rather
than for what it costs:

- **Lite** — the everyday build, and what almost every camera runs. Everything
  a surveillance camera is expected to do, including audio, two-way talk,
  WebRTC in the browser and pushing to YouTube.
- **Ultimate** — Lite plus the extras that only some owners ask for: MP3 audio,
  WebP snapshots, and snapshots that can be cropped, made greyscale or sent
  progressively without a second encoder.
- **FPV** — a latency-first build for flying. Audio, WebRTC, SIP and RTMP are
  compiled out, leaving a binary about half the size of Lite that does one
  thing: put a picture on a radio link and get out of the way.

Which one a camera runs is fixed by the firmware image, not by a setting. Ask
the binary:

```
root@openipc-hi3516ev200:~# majestic -v
Lite HiSilicon (hi3516ev200), 1.0.0, 2026-08-27 09:14
```

The first word is the flavour. It also appears in the first line of the log at
every start.

#### In every build

Nothing in the list below depends on the flavour. FPV has all of it too.

H.264 and H.265 encoding on two channels · MJPEG · JPEG, HEIF and YUV
snapshots · RTSP server, with MJPEG over RTSP · HLS · MP4 recording to a card ·
ONVIF and WS-Discovery · netip and IPEYE · mDNS · RTP push over `udp://` and
`unix:` · OSD with privacy masks, where the SoC has them (see
[What each SoC family can do](#what-each-soc-family-can-do)) · motion detection · night mode ·
the web interface, the HTTP API and HTTPS.

#### What the flavours change

| | FPV | **Lite** | Ultimate |
|---|:---:|:---:|:---:|
| Microphone, speaker, `/audio.*` endpoints | — | ✅ | ✅ |
| Opus, AAC, G.711 A-law / µ-law, raw PCM | — | ✅ | ✅ |
| [MP3][mp3] audio (`/audio.mp3`, `audio.codec: mp3`) | — | — | ✅ |
| [Microphone processing](#microphone-processing-vqe) — noise reduction, AGC, high-pass (`audio.vqe`) | — | —² | ✅¹ |
| [WebP][webp] snapshots (`/image.webp`) | — | — | ✅ |
| Crop and greyscale snapshots on any SoC, without `jpeg.tuned` ([`/image.jpg?crop=`](#crop-and-gray-on-ultimate)) | — | — | ✅ |
| [Progressive][prog] snapshots (`jpeg.toProgressive`) | — | — | ✅ |
| Audio track in MP4 recordings | — | ✅ | ✅ |
| Play a clip on the speaker (`/play_audio`) | — | ✅ | ✅ |
| RTSP back-channel (ONVIF Profile T talkback) | — | ✅ | ✅ |
| WebRTC — browser preview, adaptive bitrate, talkback | — | ✅ | ✅ |
| SIP client (the doorbell use case) | — | ✅ | ✅ |
| RTMP and RTMPS push (YouTube, Telegram, VK…) | — | ✅ | ✅ |

¹ Not on every Ultimate camera — the SoC has to have the engines this is
written against. See [Microphone processing (VQE)](#microphone-processing-vqe).

² Except Anyka AK3918EV200/EV300 and Ingenic, where Majestic does the processing
itself in every build with audio, and Novatek NT9856x, which has [its own keys](#novatek-nt9856x) in
every build with audio.

The one thing FPV gains in exchange is room. Measured on a Goke GK7205V200,
same commit, same toolchain, stripped:

| flavour | binary | vs Lite |
|---|---|---|
| FPV | 500 KB | −45% |
| **Lite** | 913 KB | — |
| Ultimate | 1.37 MB | +54% |

On a camera with 8 MB of flash that difference is the feature.

#### Which cameras get which

Lite is built for nearly every supported SoC. Ultimate is published for
GK7205V200, GK7205V500, Hi3516CV200, Hi3516CV300, Hi3516EV200, the Hi3516CV610
family, SigmaStar infinity6c (SSC378DE and its siblings) and infinity6e,
Novatek NT9856x and the 16 MB Anyka AK3918EV200/EV300 boards. Four families are
Ultimate only, with no Lite build at all, because every board built on them has
the flash for it: Hi3516CV500 (with AV300 and DV300), Hi3519DV500, Rockchip
RV1103/RV1106 and Rockchip RV1126/RV1109. FPV is published for
GK7205V200 and Hi3516EV200 — the two chips the flying builds are actually
flown on.

If a setting or an endpoint from this wiki is missing on your camera, the build
is the first thing to check: a knob absent from the schema is one this binary
was not built with, and the API answers `404` for it rather than accepting a
value nothing would apply. `curl http://localhost/api/v1/config.json` lists
exactly what your build has.

### User levels in the system

Majestic authenticates against the system accounts in `/etc/shadow` — the same
credentials as SSH — and sorts them into two levels:

**root** — full access. The web interface, the API, the terminal and log
sockets, firmware upgrade, everything.

**any other system account** — media only. Such an account can fetch snapshots
and the MJPEG stream, watch over WebSocket video, read what the detectors are
seeing, and work the night-mode switches, but it cannot log in to the interface
or touch the rest of the API. Concretely, the paths it is allowed are
`/image*`, `/mjpeg*`, `/night/*`, `/ws/video`, `/ws/webrtc`, `/ws/analytics`
and `/api/v1/analytics` — the last two because boxes drawn over a picture the
account may already watch reveal nothing further. `/api/v1/analytics` is that
exact path: the per-day movement index under it (`/api/v1/analytics/day`)
describes the premises and stays root-only. It also authenticates for RTSP and
for ONVIF.

The conventional name for such an account is `viewer`, and creating one takes a
line:

```
adduser viewer -s /bin/false -D -H ; echo viewer:123456 | chpasswd
```

A "remember me" session cookie is only ever issued to root, so a media account
has to present its credentials on each request.

A camera whose root password is still empty has not been claimed, and
streams nothing at all: RTSP answers every DESCRIBE with `401`, ONVIF refuses
every request, and HTTP answers `401` everywhere except the claim page
(`/setup.html`, `POST /setup`) and the EULA texts. Discovery (WS-Discovery and
mDNS) keeps answering, so the camera can still be found and claimed. See
[First boot](first-boot.md).

Authentication can be turned off entirely with `system.unsafe: true`. That
opens every endpoint on the camera to anyone who can reach the port — use it on
an isolated bench, not on a network.

### Control signals

| Signal | What it does |
|---|---|
| `SIGHUP` | Re-read `/etc/majestic.yaml` and apply whatever changed, at the smallest cost that will carry it: most keys are pushed straight at the SDK with the stream untouched, some restart one subsystem or rebuild one encoder channel, and only the rest tear the pipeline down and build it again. This is what `cli` asks for after a write, and what `killall -HUP majestic` does by hand. Repeat signals within 3 seconds collapse into one reload. |
| `SIGQUIT` | Release the SDK and the video memory with it, but keep the process running and answering. This is how `sysupgrade` frees RAM for a firmware download. A `SIGHUP` afterwards brings the pipeline back. |
| `SIGINT`, `SIGTERM` | Release the SDK and exit. |
| `SIGUSR2` | Start or end a SIP call — see [SIP](#sip) below. Only in builds with SIP, and only when `sip.enabled` is set. |
| `SIGUSR1` | Reserved by Majestic's thread pool. Do not send it. |

On Ingenic, a `SIGHUP` that arrives while a CGI script is running is postponed
by a second rather than dropped, so a reload during a WebUI action is safe.

```
killall -HUP majestic
```

### Camera related URLs in firmware

Majestic supports multiple audio, video and still image formats, and more.
The full list of endpoints is on the **Majestic Endpoints** page of the camera's
own web interface: open `http://<camera-address>/` in a browser and pick it from
the menu. That page is built from the firmware that is actually running, so it
matches your build rather than whatever was current when a document was written.
It also fills in the camera's own address, uses the right scheme for your setup
(http or https, ws or wss), and says whether the endpoints ask for a password.

A JPEG snapshot can be asked for at a size, quality or crop of its own, rather
than the one `jpeg.*` sets for everybody:

`/image.jpg?width=640&height=360&qfactor=73&gray=1&crop=0x0x1280x720`

| parameter | meaning |
|---|---|
| `crop` | `XxYxWxH` — top-left corner, then size, the same order as `video0.crop`. |
| `gray` | `1` for greyscale. |
| `width`, `height` | Size of this snapshot. |
| `qfactor` | JPEG quality, 1–100. |

On a camera with more than one source, `?camera=N` picks which one the
snapshot comes from — see [A second camera](#a-second-camera).

They fall into two groups, and which group a parameter is in decides what the
camera has to do to serve it.

On a camera whose main stream is in its
[memory-saving mode](memory-tuning.md#memory-saving-main-stream) (some Goke
boards, with the sub stream on), snapshots of the built-in camera are made from
the sub stream instead. Sizes are then fitted to the sub stream's picture, and a
plain `/image.jpg` comes at the sub stream's size. A source chosen with
`?camera=` is not affected.

#### `crop` and `gray`, on Ultimate

An **Ultimate** build cuts a crop out of the captured frame, or drops its
colour, by rearranging what the encoder already produced instead of encoding
anything again. Nothing has to be switched on first, it works on every SoC, and
it costs no quality — the picture inside the crop is the same picture, to the
byte.

It is also much cheaper than the full snapshot it comes from, which is the point
on a slow link. On a 4K camera, a 1280×720 crop is roughly a seventh of the
bytes and a fraction of the work.

One consequence worth knowing. A JPEG is stored in blocks, so a crop that costs
nothing can only *begin* on a 16-pixel boundary. The corner you ask for is
rounded **outwards** — you always get at least the region you asked for, never
less — and the rectangle actually used comes back in a header:

```
$ curl -sD - -o out.jpg 'http://camera/image.jpg?crop=100x100x1280x720' | grep -i x-crop
X-Crop-Applied: 96x96x1284x724
```

Ask for a corner already on the grid (`0x0`, `96x96`, `640x480`…) and you get
exactly the rectangle you named.

#### `width`, `height` and `qfactor`, and everything on Lite

A different size or a different quality cannot be had without encoding the frame
again, and there is exactly one encoder to do that with.

**HiSilicon and Goke only.** Elsewhere the parameters are refused with `501` —
set `jpeg.size` and `jpeg.qfactor` in the config instead.

On **current HiSilicon and Goke builds** (other than hi3516cv100 and the
hi3516cv6xx family) nothing has to be set first and nothing is restarted. The
snapshot is cut from the frame the video stream already has:

- a size larger than that frame comes back at the frame's own size rather than
  being refused, and anything under 32x32 is refused with `400`;
- with `crop`, the rectangle comes back at 1:1 and `width`/`height` are not
  applied to it;
- `jpeg.tuned` is ignored.

Measured on a gk7205v300 with a 2592x1944 sensor and `jpeg.tuned` unset:
`width=640&height=360` gave 640x360, `qfactor=30` the full frame at that
quality, `width=4000&height=3000` 2592x1944, `width=16&height=16` a `400`.

On **hi3516cv100, the hi3516cv6xx family and older builds**, a second
condition applies: `jpeg.tuned` must name the largest size you intend to ask
for, e.g. `jpeg.tuned: 1920x1080`, and Majestic must be restarted after setting
it. It is `off` by default, because the frame buffers it reserves are paid for
whether or not anyone ever asks for a snapshot, and nothing shipped on the
camera does — ONVIF, netip and the web interface all take the plain one. A
request larger than the cap is refused and says so.

Two clients asking for *different* sizes or qualities at the same time is
answered with `409`; asking for the same ones shares a single capture.

On **Lite and FPV** there is no such rearranging built in, so `crop` and `gray`
are served the same way as the rest, under the same conditions.

#### When it says no

A `crop` that is malformed, has a negative corner, is empty, or falls outside
the frame is rejected with `400` rather than quietly ignored. A crop or a
greyscale conversion asked for while another one is still running is answered
with `503`: that transformation *is* the request, so the camera says come back
shortly rather than send an uncropped picture as if nothing had happened. A
plain `/image.jpg` with no parameters is unaffected by any of this. The one
thing that does stop it is
[idle suspension](#stopping-the-sensor-and-isp-when-nothing-is-watching), which
is off unless you turn it on.

### Changing parameters via the HTTP API

Parameters can be changed at runtime through Majestic's HTTP API. Setting a
value applies it to the running streamer and saves it to `/etc/majestic.yaml`
in a single step — there is no need to reload or restart Majestic afterwards.

> Two endpoints are deliberately the exception and save nothing:
> `/api/v1/records/standdown` and `/api/v1/records/resume`, which pause and
> restart the recorder for as long as a card swap takes. See **Recordings, and
> what survives a power cut** below.

Set a single parameter (the key is the config path *without* the leading dot):
```
curl 'http://localhost/api/v1/set?video0.fps=10'
```

Set several parameters at once by posting a JSON document. Group the keys the
same way they are nested in the config file:
```
curl http://localhost/api/v1/config --data-binary @- <<'EOF'
{
  "video0": {
    "codec": "h264",
    "fps": 10
  }
}
EOF
```

> `cli` does the same job from a shell on the camera, and no longer needs a
> `killall` after it:
>
> ```
> cli -s .video0.fps 10
> ```
>
> It writes `/etc/majestic.yaml` and then asks Majestic to reload, so the change
> applies at the same cost the API would charge for it. Use whichever suits the
> job. `cli` is the one that works before Majestic is running — a `customizer.sh`
> seeding a camera on first boot has no API to call — and it can write a key this
> build does not declare. The API is the one that validates: `404` for a key the
> binary does not have, `400` for a value outside its range, and it can be called
> from another machine.

### Experimental Control Features (not yet described in endpoints)

`/metrics` returns everything below in Prometheus text format, plus process,
thread-pool, uptime, allocator and HLS counters. The sub-paths return one group
each:

```
/metrics/venc      encoder counters
/metrics/isp       ISP parameters
/metrics/night     day/night state, decision source, pending switch, lamp duty
/metrics/motion    motion detection state
```
```
/night/ircut
/night/light
/night/light/on    lights the night's lamp, /night/light/off puts it out (POST only)
/night/white       toggles the white lamp, when nightMode.whiteLight is manual
/night/white/on    lights it, /night/white/off puts it out (POST only)
/api/v1/sun        tonight's dusk and dawn at every angle, for a place
```
Example for disable and enable night mode
```
root@openipc-ssc377d:~# wget -q -O - http://localhost/night/off
0
root@openipc-ssc377d:~# wget -q -O - http://localhost/night/on
1
root@openipc-ssc377d:~# wget -q -O - http://localhost/night/toggle
*
```
Example for lighting the white lamp from another machine, such as Home Assistant
or Frigate. Asking twice for the same state changes nothing, which a toggle
cannot promise:
```
curl -u 'USER:PASSWORD' -X POST http://CAMERA-IP/night/white/on
curl -u 'USER:PASSWORD' -X POST http://CAMERA-IP/night/white/off
```
Use a media-only account rather than `root`: it may use `/night/*` and cannot
change settings.
The reply is `1` when the lamp is lit, `0` when it is dark and `-1` when there is
no white lamp the request can reach. `/metrics/night` reports the same state as
`night_white_light`; it asks for no login. These two need a Majestic from 24 November 2026 or later.

### Exposure and gain

`isp.exposure` does not mean the same thing on every camera, and nothing in the
name says so. Before copying a number from one platform to another:

| your camera | what `isp.exposure` is | unit | range | does auto-exposure keep running? |
| --- | --- | --- | --- | --- |
| HiSilicon / Goke | the **longest** auto-exposure may use | **milliseconds** | 0–1000 | yes, unless `isp.aeMode: manual` |
| SigmaStar | the **longest** auto-exposure may use | **milliseconds** | 0–200 | yes |
| Anyka, Novatek, Xiongmai, XMedia | the **longest** auto-exposure may use | **milliseconds** | up to the SoC's own limit, shown in the web interface | yes, unless `isp.aeMode: manual` |
| Fullhan | the **longest** auto-exposure may use | **milliseconds** | up to the SoC's own limit | yes |
| Ingenic (T31) | **the exposure itself** | **microseconds** | 0–65535 | **no** — setting it stops the metering |

So `isp.exposure: 20` asks for a 20 millisecond limit on a HiSilicon camera and
a 20 **microsecond** fixed shutter on an Ingenic one. Three orders of magnitude
apart, and one of them switches automatic exposure off.

Zero, or leaving the key out, means "leave the sensor default alone" everywhere.

The top of that HiSilicon range is the frame period rather than the number in
the table: a camera at 25 fps cannot expose for longer than 40 ms whatever you
ask for. Slowing the sensor down is how you get past it, and
[very long exposure](very-long-exposure.md) is that in full — down to seconds
per frame, for telescopes and other scenes with almost no light in them.

**It does not have to be a whole number.** On HiSilicon, Goke and SigmaStar the
value is read as a decimal, so `isp.exposure: 0.5` is half a millisecond —
1/2000 s — and that is how you ask for the short shutter a moving subject needs.
A whole millisecond is 1/1000 s, which for a number plate on a car is already
too long. The HiSilicon range in the table is a ceiling and a floor rather than
a set of steps: anything down to a microsecond is accepted, though the sensor's
own frame period is what you will really get at the top end. On Ingenic the
value is in microseconds and is rounded to one, so decimals there do nothing.

#### Why your exposure sweep looks like it does nothing

This is the most common report about this section, and the setting is usually
working exactly as intended.

On HiSilicon, Goke and SigmaStar these are **limits handed to auto-exposure**,
not the exposure. Auto-exposure goes on metering inside them, and it holds the
picture at its target brightness by spending gain instead. Raise the exposure
limit and it simply uses less gain; the picture barely moves.

Measured on a 5 MP IMX335 attached to a Goke GK7205V300, changing only
`isp.exposure` and reading the camera's own gauges back:

| `isp.exposure` | `isp_exptime` | `isp_again` | picture |
| ---: | ---: | ---: | --- |
| 1 | 1 000 µs | 31.6× | darker — the gain ran out |
| 10 | 10 000 µs | 13.3× | unchanged |
| 100 | 33 304 µs | 4.1× | unchanged |
| 1 000 | 33 304 µs | 4.0× | unchanged |
| 1 000 000 | 33 304 µs | 3.8× | unchanged |

The last row is there to show how flat the curve is, not as something to repeat:
values above the maximum in the table at the top are refused now, which they
were not when this was measured. Anything from about 100 upwards demonstrates
the same thing.

Two things are happening. **Above about 33 ms the exposure stops growing** —
that is the frame period at `video0.fps: 30`, so everything from 100 upwards
asks for something the frame rate cannot give. And **the gain falls to
compensate** for the rest, from 31.6× down to 3.8×, holding the brightness
steady. A sweep from 1 to 1 000 000 is really a sweep from 1 ms to 33 ms, and
auto-exposure absorbs almost all of it.

There is a second trap. Setting `isp.exposure` **on its own** also hands
auto-exposure a 32× analog gain allowance, because `isp.slowShutter` defaults to
`medium` and that mode fills in the limits you did not give. The thing that
cancels the experiment switches on with the experiment.

To make the exposure actually drive the picture, pin the gains as well:

```yaml
isp:
  exposure: 20      # milliseconds
  aGain: 1          # 1x
  dGain: 1
  ispGain: 1
```

With nothing left to spend, auto-exposure runs up against the limit and the raw
signal becomes proportional to the exposure — measured on the same camera as a
straight line through 5, 10, 20 and 33 ms with a correlation of 0.99992.

**That holds only while the scene is too dark to reach the target at those
gains.** Auto-exposure is still choosing; pinning the gains removes what it
would otherwise spend, it does not force it onto the limit. Brighten the scene,
or raise the limit far enough, and it settles below the limit again and the
sweep flattens — on the same camera, limits of 200 and 500 ms both produced
about 135 ms, because that was already bright enough.

`isp_exposureismax` is how you tell which side of that you are on: `1` means
auto-exposure is against the limit and your number is deciding the picture, `0`
means it chose something lower and the limit is not what matters. Watch it while
you sweep. If you want the exposure held regardless of the scene, that is
`isp.aeMode: manual` below rather than a limit.

#### Telling the camera the exposure instead (HiSilicon and Goke)

Since **majestic's September 2026 builds**:

```yaml
isp:
  aeMode: manual
  exposure: 20      # milliseconds, held
  aGain: 1          # and 1x, held
  dGain: 1
  ispGain: 1
```

`manual` makes the same four keys the **values** rather than the limits. The ISP
stops metering and the picture no longer follows the light. `auto` is the
default and is what a camera has always done.

**Set all four.** A key you leave out is not left metering — it takes the ISP's
own value for it. Measured on the Goke camera above: in a dark room with only
`isp.exposure` given, the gain sat at 1× while automatic exposure had been using
about 31× a moment earlier.

The frame period still bounds the shutter. At 30 fps, manual exposures of 50,
100 and 200 ms all delivered the same 33 ms. `isp.slowShutter` is
auto-exposure's mechanism for buying a longer shutter, so it does nothing here.

#### Ingenic: microseconds, and the key is its own switch

On a T31 `isp.exposure` **is** the exposure, in microseconds, and setting it
stops the metering. There is no `isp.aeMode` — `0` is how you switch it back off.

**T31 only.** A T40 does not carry this setting at all, and will not offer it.
The older T20, T21 and T23 do not either.

Measured on a T31 with an SC2332, asking for a value and reading `isp_exptime`
back: 1 000, 10 000, 30 000 and 60 000 gave 986, 9 976, 29 986 and 59 972 µs.
It tracks one-to-one, rounded to whole sensor integration lines. The maximum is
65 535 µs, a little over 65 ms.

#### The gains are multipliers

**This changed in majestic's September 2026 builds, and it will change what an
existing camera does.** `isp.aGain`, `isp.dGain` and `isp.ispGain` are plain
multipliers now: `aGain: 8` means eight times. They previously had to be written
in the sensor's own fixed-point units on HiSilicon and Goke, where eight times
was `8192`.

**If you set any of them by hand, divide your value by 1024.** A camera left
with the old spelling runs at maximum gain until you do — the number is out of
range, and it is clamped rather than ignored. SigmaStar has always used plain
multipliers and is unaffected. Ingenic has none of these three keys.

`isp.ispGain` is worth one note: it is applied after the raw data has been read,
so it brightens the picture and the JPEG but leaves a
[RAW snapshot](#raw-sensor-data-as-adobe-dng) exactly as it was.

#### Telling auto-exposure where to look

`isp.meterRect` is the window auto-exposure measures. Empty — the default —
means the whole picture.

`isp.meterRect: 960x1494x50x14`

The same spelling as [`motionDetect.roi`](#motion-detection), `osd.privacyMasks`
and `video0.crop`: x and y of the top left point, then width and height, in
pixels of the sensor's own frame. Unlike those, **only one rectangle is used** —
auto-exposure has a single window. A comma-separated list is accepted and the
first is the one that counts, which the camera says in its log rather than
leaving you to wonder about the others.

Reach for it when the subject is much brighter or much darker than the rest of
the scene, and the camera is exposing for the scene. A lit number plate at night
is the case it was written for: it clips to white at the exposure the rest of the
frame needs, and metering the plate alone drops the shutter until the plate is
readable and lets the background go dark.

**The ISP will not meter a window smaller than 256 × 120.** A smaller rectangle
is grown around its own centre to that minimum, clamped to stay inside the
picture, and the camera logs both the rectangle you asked for and the one it is
using. A number plate measured at 50 × 14 px is therefore metered as an area
about forty-four times larger — still far more selective than the whole frame,
but worth knowing before you conclude the setting did nothing.

Removing the key, or setting it to an empty string, puts metering back to the
whole picture without a restart.

Measured on a hi3516ev300 with a 5 MP IMX335, at night under street lighting,
reading `isp_exptime` back after each change:

| what auto-exposure metered | `isp_exptime` | `isp_exposureismax` |
| --- | --- | --- |
| the whole frame (default) | 99 956 µs | 1 |
| 256 × 120 on a dark number plate | 99 956 µs | 1 — unchanged |
| 256 × 120 on brightly lit road surface | **33 274 µs** | 0 |

Both results are the setting working. Metering something dark asks for *more*
exposure, and auto-exposure was already pressed against its slow-shutter
ceiling, so nothing moved. Metering something bright is where it pays.

**Where it works:** hi3516cv500, hi3516av300, hi3516dv300, hi3516ev200,
hi3516ev300, gk7205v200, gk7205v300 and gk7205v500, and on Anyka, Fullhan and
Novatek cameras. A camera that cannot do it
does not offer the key at all, so `GET /api/v1/get?key=isp.meterRect` answering
404 is the check.

#### Which end of the histogram auto-exposure protects

`isp.aeStrategy` takes one of three words:

| value | what it does |
| --- | --- |
| `default` | leaves the ISP's own choice alone — this is the default |
| `highlight` | holds the bright end down, for a scene whose subject is the brightest thing in it |
| `lowlight` | favours the dark end |

`highlight` is the companion to the metering rectangle above: together they are
"expose for the bright thing I pointed at". `default` restores whatever the
sensor's tuning chose, which is not necessarily either of the other two.

Available on most HiSilicon and Goke cameras — not the oldest hi3518 parts, and
not hi3516cv6xx — and on Fullhan, Novatek and Xiongmai. As above, the key is absent where it would do nothing.

#### Anti-flicker: matching the shutter to mains lighting

Mains-powered lighting — most fluorescent tubes and many LED lamps — brightens
and dims at twice the mains frequency: 100 times a second on a 50 Hz supply, 120
on a 60 Hz one. If the shutter is open for anything other than a whole number of
those half-cycles, each frame catches a different slice of the cycle and the
picture shows slow rolling bands of brightness, worst on a rotated or
rolling-shutter frame. `isp.antiFlicker` removes that banding by holding the
shutter to a whole number of half-periods:

| value | for |
| --- | --- |
| `disabled` | daylight, or DC/battery lighting — no constraint, best exposure |
| `50` | 50 Hz mains (most of the world) |
| `60` | 60 Hz mains (the Americas, and parts of Asia) |

Set it to the frequency of the mains your **lights** run on, which is your
region's grid frequency — not the camera's frame rate.

On HiSilicon and Goke cameras running a build from 2026-10-10 or later,
anti-flicker keeps working in a brightly lit room under mains lamps too: the
shutter stays at a whole number of half-cycles however bright the scene is, so
the banding stays away.

That would overexpose a scene brighter than lamps make — daylight that wants a
shutter of a few milliseconds cannot get one shorter than 10 ms (8.3 ms at
60 Hz), and gain is already at its minimum. Daylight does not flicker, so when
a scene is that bright the camera checks whether its light does. If it does
not, anti-flicker steps aside and the scene is exposed normally; it comes back
by itself once the scene darkens. If the light does flicker, anti-flicker stays
on. You may see the picture dim once, for under half a second, when the camera
checks.

The check is available on hi3516ev200, hi3516ev300, hi3518ev300, hi3516dv200,
hi3516cv500, hi3516av300, hi3516dv300 and the Goke gk7205v200/v300/v500
families. Older HiSilicon parts and hi3516cv6xx cannot run it; there
anti-flicker steps aside only when the picture is about three times brighter
than its target, a level no lamp-lit room has reached in testing.

To see which way the camera went, read the shutter from `/metrics` (see
below). With `50` in effect, `isp_exptime` sits within a fraction of a percent
of 10000 microseconds, or of a whole multiple of it in a dimmer scene — 9997
and 39879 on the hi3516ev300 this was measured on (8333 and its multiples at
`60`). A value well below 10000 in a bright scene means anti-flicker has
stepped aside for steady light. The camera log
also records each time anti-flicker steps aside or comes back on — open it in
the web interface, or run `logread` over SSH, and look for messages that
mention anti-flicker.

Older builds behave differently. A build dated 2026-10-09 already holds the
shutter but has no check: on every camera it steps aside at about three times
the target brightness. Builds from 2026-09-20 to 2026-10-08 let the shutter run
free in any bright scene, which avoided overexposure but brought the banding
back in a bright lamp-lit room. If you set `disabled` on one of those builds to
stop a daylit picture blowing out, update to a build from 2026-10-10 or later
first, then set `50` or `60` again; on the older builds that advice does not
hold.

Anti-flicker only works when the sensor runs at the frame rate it is meant
to. On hi3516ev200-family cameras with an SP2305 sensor, firmware built before
2026-10-09 ran the sensor slightly fast, and the bands kept rolling whatever
this was set to; firmware from 2026-10-09 corrects it.

Honoured on HiSilicon/Goke, SigmaStar, Ingenic, Xiongmai and XMedia cameras. Rockchip ignores it.

#### Reading back what the camera actually did

Do not infer it — the camera reports it:

```
curl -s http://192.168.1.10/metrics | grep '^isp_'
```

`/metrics` asks for no login, so anyone who can reach the camera's port can read it.

- `isp_exptime` — the exposure in use, in microseconds. This is the number to
  compare against what you asked for.
- `isp_again`, `isp_dgain`, `isp_ispdgain` — the gains in use, in the sensor's
  own units rather than the multipliers you set.
- `isp_avelum` — the brightness auto-exposure is steering towards.
- `isp_exposureismax` — **read this one first.** `1` means auto-exposure is
  pressed against a limit, so your setting is what is deciding the picture. `0`
  means it chose something below the limit and your setting is not what matters
  right now.

If the `isp_` lines are missing altogether, the image pipeline is asleep — see
[Stopping the sensor and ISP when nothing is watching](#stopping-the-sensor-and-isp-when-nothing-is-watching).
Open a stream, or a snapshot, and ask again.

If your camera is a HiSilicon or Goke one, a
[RAW snapshot](#raw-sensor-data-as-adobe-dng) carries the same information in its
own tags, so `exiftool -ExposureTime -ISO shot.dng` says what was used for that
one frame. On builds **before 2026-09-17** that tag was read a moment after the
frame rather than beside it, so on those it can be up to a second out of date —
which matters only if something was moving in that second, but that is exactly
the case when you are sweeping a setting and capturing as you go. It describes
the frame it is in on current firmware. SigmaStar and Ingenic T31/T23 cameras
serve `/image.dng` too; on SoCs that have no such endpoint it answers 404, and
`/metrics` above is the readback.

Two cautions if you are measuring from the raw data: subtract the file's
`BlackLevel` first, because the pedestal is a large share of a dark frame; and
do not use the ISO tag to normalise, because it includes the ISP digital gain,
which is not in the raw pixels at all.

### Dehaze

`isp.dehaze` is a contrast stretch, and the camera's own setting for it:

| value | what it does |
| --- | --- |
| `125` | the default — the strength the camera has always used |
| `0` | switches dehazing off |
| `1`–`255` | a fixed strength |
| `-1` | hands dehaze to the sensor's image profile, which can vary it with the light — the only way a profile's own dehaze curve runs at all |

It earns its keep in haze — and in overcast daylight, which is the case people
forget: on an hi3516ev300 with a 5 MP IMX335 on an overcast outdoor scene,
turning it off cost **13.5 DN of contrast, about 8%** (p95 − p5 over six fixed
patches of `/image.jpg`, 18 capture pairs), for no measurable change in noise
or edge sharpness. A night scene is the other story, and is where the objection
to it comes from: it never asked for the stretch, and pays for it in shadow
detail. Which is why it is a setting and not a default anyone should feel
obliged to change.

It is applied live, so it can be tried at several values without a break in
the video.

**Where it works:** hi3516ev200, hi3516ev300, gk7205v200, gk7205v300 and
gk7205v500. Other cameras do not offer the key.

Sharpening and noise reduction have no switches of their own: they come from
the sensor's image profile that the firmware ships. Older builds had
`isp.sharpen` and `isp.nr`; they are gone, and a `majestic.yaml` that still
carries them loads as before with those two lines ignored. To change either,
change the profile — see [Image quality tuning](image-quality-tuning.md).

### Auto day/night detection

For how the filter itself is wired and driven — and why a swapped pair gives you
a pink daylight picture — see
[How an IR-cut filter is driven](ircut-filter.md).

**Since September 2026, turning on the light monitor is all it takes.** With

```yaml
nightMode:
  lightMonitor: true
```

and nothing else configured, majestic on HiSilicon, Ingenic, SigmaStar,
Ambarella, Anyka, Fullhan, Novatek, Xiongmai and XMedia switches day/night from the image sensor's own exposure state: night when the
auto-exposure runs out of shutter and gain — a statement that means the same
thing on every camera, so there is nothing to calibrate — and back to day when
the gain settles at daylight levels. Built-in hysteresis and switching delays
ignore a passing cloud, headlights at night, and the IR lamp's own light, and
an anti-flapping guard slows the cycle down if fog ever drives one.

One `lightMonitor` switch selects between three sources, by what else is
configured:

1. `lightSensorPin` set — the hardware light sensor decides (as always);
2. both `minThreshold` and `maxThreshold` set — the legacy raw-gain
   thresholds decide (below), or, with `adcReadout` on a camera that has an
   ADC photocell, the photocell's reading against the same two thresholds;
3. neither — the automatic exposure-based mode above.

The `night_mode_source` gauge on `/metrics` names which one has the wheel
(1 sensor pin, 2 thresholds, 3 a photocell on the ADC, 4 automatic, 5 the sun,
6 set times — 3, 5 and 6 are below), and **Settings → Day / Night** in
the web interface shows the decision live: the watched value charted with the
switching bands shaded, and a countdown when a switch is pending.

The automatic mode can be tuned, in units that mean the same on every camera
(gain as a multiple of 1x):

| Key | Default | Meaning |
| --- | --- | --- |
| `nightMode.autoNightGain` | empty | Go to night when gain reaches this multiple, 1 to 256. Empty = the exposure-based trigger, no number needed. |
| `nightMode.autoDayGain` | 2 | Return to day when gain stays at or below this multiple, 1 to 128. Keep it well under `autoNightGain`. |
| `nightMode.autoNightDelay` | 15 | Seconds the scene must stay dark before night. |
| `nightMode.autoDayDelay` | 60 | Seconds it must stay bright before day. |

#### By the sun, or by the clock

**Since October 2026, automatic mode can switch on where the sun is, or at set
times, instead of on the picture.** The picture is a poor witness to dusk on
exactly the cameras that light their own scene. A white lamp lights the band the
exposure is measured in, so "it got brighter" usually means "I switched the lamp
on", and the camera flips back and forth. The sun's position depends on nothing
the camera does.

`nightMode.switchBy` picks one of five:

| Value | What decides |
| --- | --- |
| `picture` | The exposure-based mode above. The default. |
| `sun` | The sun's height above the horizon. |
| `pictureNearSun` | The picture, except that it cannot bring day in the dark hours: from `windowMinutes` after dusk until `windowMinutes` before dawn. |
| `clock` | Two set times, `nightFrom` and `dayFrom`, local time. |
| `pictureNearClock` | The picture, with no day from `windowMinutes` after `nightFrom` until `windowMinutes` before `dayFrom`. |

`pictureNearSun` is the one to try first on a camera whose lamp makes it flap. A
storm at noon still brings night; what it refuses is a day in the middle of the
night, which can only be the camera's own light.

**The sun needs to know where the camera is.** That is `calibration.latitude`
and `calibration.longitude` — the same two settings the scene calibration uses —
in degrees, south and west negative. Both `0` means "not said".

**The setting is an angle, not "sunset plus some minutes".** Twilight lasts very
different times at different latitudes and seasons: civil twilight is 37 minutes
in Moscow in October, 61 in June and 21 in Singapore. A given angle of the sun
below the horizon is about the same amount of light everywhere.

| Key | Default | Meaning |
| --- | --- | --- |
| `nightMode.sunNightAngle` | -6 | Night once the sun is this many degrees below the horizon. 0 is sunset, -6 civil dusk, -12 nautical dusk; the range is -12 to 6. |
| `nightMode.sunDayAngle` | empty | Day again once the sun is back up to this. Empty means the same angle. A higher number keeps the camera in night a little longer in the morning. |
| `nightMode.nightFrom` | 20:00 | The clock modes: night from this time, 24-hour. |
| `nightMode.dayFrom` | 07:00 | And day from this one. A night may cross midnight. |
| `nightMode.windowMinutes` | 120 | The two NEAR modes: how long after dusk, and before dawn, the picture may still bring day. 10-360. |

The set times are shown only for the two clock modes, and the window only for
the two NEAR modes.

**The sun and the clock never decide alone.** The picture takes over whenever
they cannot answer, and the log says why, once:

- **No place:** the latitude and longitude are not set.
- **No clock:** the camera booted with no battery-backed clock and has not heard
  from a time server yet.
- **The angle is not reached today.** This one matters more than it looks. North
  of about 54° there is no nautical night around midsummer at all, north of
  about 60° no civil night, and beyond the Arctic Circle the sun may not set.
  A camera in Moscow told "night at -12°" would otherwise stay in day mode
  through every night of June, and nothing would look wrong. Astronomical dusk
  (-18°) is not offered: a camera cannot tell it from nautical, and in a town
  street lighting outweighs the sky.
- **Set times that do not read as 24-hour times**, such as `25:00`.

`/metrics` shows the camera's own answer, so nothing has to work it out a second
time:

| Gauge | Meaning |
| --- | --- |
| `night_sun_state` | 0 the sun can answer; 1 no place; 2 no clock; 3 it does not get down to the night angle today; 4 nor up to the day angle. |
| `night_sun_elevation_millidegrees` | The sun's height, thousandths of a degree, negative below the horizon. |
| `night_sun_next_night_seconds`, `night_sun_next_day_seconds` | Until the sun next crosses the night angle going down, and the day angle going up. Absent when it will not within a day and a half. |
| `night_clock_next_night_seconds`, `night_clock_next_day_seconds` | The same for the set times. |
| `night_window_closed` | 1 while the picture may not bring day. Absent when the sun or the clock cannot say, rather than claiming the window is open. |
| `night_days_refused_total` | How many days it asked for in the dark hours and was refused. |

A gauge that cannot be known is left out, never shown as `0`: an elevation of 0
is the sun on the horizon.

**On the Day / Night page** this is chosen rather than typed:

- **Switch day and night by:** the five choices above.
- **Where the camera is:** coordinates, or a map link pasted from Google,
  Apple, Yandex, OpenStreetMap or Bing. The camera's time zone offers its city
  as a first guess.
- **The angle:** chosen on a strip drawn like the twilight diagram, with
  tonight's dusk and dawn under each line. A line the sun does not reach tonight
  is struck through, and the page says so in words.

The times come from the camera itself:

```
curl -u root:password 'http://camera/api/v1/sun?lat=55.75&lon=37.62'
```

It answers with every whole angle from +6 to -12, each with this night's dusk
and dawn as `HH:MM` on the camera's own clock, or `null` where the sun does not
get there. It also gives today's highest and lowest sun and where the sun is
now. Without `lat` and `lon` it answers about the saved place. It needs the
owner's credentials and is not available through a share.

```yaml
nightMode:
  lightMonitor: true
  switchBy: pictureNearSun
calibration:
  latitude: 55.75
  longitude: 37.62
```

#### Who moves the filter and the lamp

Following day and night is not the only thing an actuator can do, so each has a
mode of its own: `nightMode.irCut` and `nightMode.backlight`, both defaulting to
`auto`.

| Value | What it means |
| --- | --- |
| `auto` | Day and night move it. The default, and what every camera does unless told otherwise. |
| `manual` | Dusk and dawn leave it alone and you move it yourself — from the web interface, or `/night/ircut` and `/night/light`. |
| `off` | Nothing moves it at all. It stays wherever it is. |

**None of the three is a way of saying nothing is wired.** All of them keep the
pin numbers configured; what they choose is who decides. That distinction is
worth keeping in mind when reading a diagnosis: a filter in `off` sitting open
in daylight gives you a pink picture, and the cause is the mode rather than
the wiring.

An IR-cut filter takes a moment to swing, and the picture changes before it gets
there — so a frame or two can arrive in colour just as day returns.
`nightMode.transitionDelayMs` (default `0`, range 0-2000) is the pause inside
the switch that covers it: the picture goes grey before the filter opens and
back to colour after it shuts, and this is the gap in between. How long a filter
takes to swing is a property of the board, so there is no number worth
recommending: leave it at `0` unless you actually see the coloured frame, and
then raise it in small steps until you stop seeing it.

#### Legacy raw-gain thresholds

The pre-2026.09 mode, still fully supported: set both thresholds and they take
priority over the automatic mode.

```day < [minThreshold] | hysteresis | [maxThreshold] < night```

**These numbers are per-SoC — read your own camera's `isp_again` before picking
them.** The gauge is in the SDK's own units and they are not comparable between
vendors — even the scale differs (Q10 with 1024 = 1x on HiSilicon and
SigmaStar, log2-gain × 32 on Ingenic), and the ceiling is sensor-specific. A
threshold copied from a HiSilicon example onto an Ingenic camera simply never
trips. The automatic mode exists exactly so nobody has to do this any more.

On a HiSilicon camera reading 1024 on a bright day, minThreshold could be set to
2000; if it reads 32000 on a dark night, maxThreshold could be set to 10000. Watch
`isp_again` at `/metrics` in your own conditions and pick a band inside it, with
minThreshold below maxThreshold so there is hysteresis to sit in.

```
curl http://localhost/api/v1/config --data-binary @- <<'EOF'
{
  "nightMode": {
    "minThreshold": 10,
    "maxThreshold": 50
  }
}
EOF
```

#### A photocell on the ADC

Some boards carry a photoresistor wired to an analog input of the SoC rather
than to a GPIO pad. On those the two thresholds can be read from it instead of
from the sensor gain:

```yaml
nightMode:
  lightMonitor: true
  adcReadout: true
  minThreshold: 300             # in the ADC's own units
  maxThreshold: 380
  #adcInvert: false             # true when the reading RISES with light
```

The ADC keys appear only on cameras that have one: Ingenic, GrainMedia,
Ambarella, Anyka, Fullhan, Novatek, Hi3516EV200 / EV300 / Hi3518EV300 /
GK7205V200 / V300, and Hi3516CV100 / Hi3518CV100 / Hi3518EV100 (readings
0-1023, with a firmware recent enough to ship the ADC driver for that family). A light
sensor pin, if one is set, still outranks the photocell. `night_mode_source`
reads `3` while the photocell has the wheel, and `night_adc_raw` shows the
reading, so pick the thresholds from what it says in your own daylight and
darkness.

Without `adcInvert` the comparison runs the way gain does: a high reading is
dark. A divider wired the other way round reads high in daylight; turn
`adcInvert` on for that and the thresholds swap over.

### A lamp wired the other way round

Some boards drive the illuminator **active-low**: the pad has to be held low to
light it. On those, a camera that has been told nothing lights the lamp all day
and switches it off at nightfall — which is the one fault here that looks like
the camera working, because the lamp is plainly under control, just backwards.

```yaml
nightMode:
  backlightPin: 59
  backlightInvert: true       # default false
```

With it on, night holds the pad low and day holds it high. The lamp is also
left **off** rather than on at the moments the camera is not deciding — while a
day/night setting is being applied, and on an orderly shutdown — which for an
active-low board means the pad is held high rather than simply let go. The
setting describes the lamp rather than the pad, so it covers the dimmable lamp
below as well.

It shows up as *Camera light is inverted* on **Settings → Day / Night** and
applies as soon as it is saved; the video stream is not restarted. There is no
equivalent for the two IR-cut coils and none is needed: they are one H-bridge,
and which way the filter moves is decided by which pad you put in `irCutPin1`.
A single-pad filter has `irCutSingleInvert`, and the daylight sensor has
`lightSensorInvert`.

### A filter pad that is also the lamp's switch

On some cheap domes one of the two IR-cut pads doubles as the enable of the IR
lamp's driver — the Hi3518EV100 GF_YTJ010E board, for one, where pad 7 is both
a filter coil and the lamp (high = dark). After moving the filter majestic
normally brakes the bridge with **both pads low**, and on such a board that
lights the lamp all day.

```yaml
nightMode:
  irCutPin1: 6
  irCutPin2: 7
  irCutParkAtLevel: true        # default false
```

With it on (since October 2026), the filter is still moved by the usual
150 ms pulse, but afterwards both pads rest **high by day and low by night**,
the way the vendor firmware leaves them. Both pads at the same level is a brake
either way, so no current flows through the coil; what changes is which level
the lamp's enable sees. It also holds across a settings save and the start-up
click. Two-pad filters only — a single-pad filter ignores it.

Before this setting, the same board could be run by declaring the shared pad as
a single-pad filter (`irCutPin1: 7`, `irCutSingleInvert: true`, no
`irCutPin2`) and the other pad as the lamp (`backlightPin: 6`,
`backlightInvert: true`). It does give the right result on that board, but
nothing in those settings says the two pads belong together, so prefer
`irCutParkAtLevel` where your build has it.

### PWM backlight: a dimmable lamp

On most HiSilicon, Goke and SigmaStar cameras, and on Novatek and Rockchip, a lamp wired to a PWM pad can be a dimmer
instead of a switch — the in-camera version of the `devmem` backlight scripts
from
[the sandbox](https://github.com/OpenIPC/sandbox/tree/main/scripts/backlight-control):

```yaml
nightMode:
  irLightPwmChannel: pwm1     # none = switched lamp on backlightPin
  backlightPwmFreq: 400       # Hz
  backlightPwmMin: 10         # duty floor, % — LEDs have an ignition threshold
  backlightPwmMax: 100
```

**Which channels your camera offers depends on its SoC**, so the list is not
the same on every board and there is no table of it here that would stay true.
The WebUI's Night mode page shows the ones this camera has, and that is the
answer for almost everyone.

To see the pins behind them, `ipctool reginfo` prints one line per pad with
every function that pad can take, and square brackets around the one it is set
to at the moment:

```
muxctrl_reg4 0x100c0010 0 [GPIO0_4] PWM1 UART1_RXD I2C1_SDA
```

Two things to know before reading that list. `SVB_PWM` and `PMC_PWM` are
**different controllers** — sensor bias supply and power management — so a row
mentioning those is not a lamp channel, however much it looks like one; the
ones that count are named `PWM0`…`PWM7`, or `PWM_OUT0`/`PWM_OUT1` on the older
parts. And the `GPIOx_y` in the same row is the pin that channel takes over,
which majestic numbers eight to a bank: `GPIO0_4` is pin 4, `GPIO2_0` is
pin 16.

A channel is not a pin. Some SoCs bring the same PWM out on two or three
different pads, and then the plain name (`pwm3`) means the usual one while the
others are spelled with the pin they are on (`pwm3@gpio54`). If your lamp is
wired to one of the alternatives, pick that spelling — the plain name would
drive a pin your lamp is not on. Where a channel has only one pad, which is the
common case, there is only the plain name.

The frequency is a real frequency: majestic knows the rate its SoC's PWM block
counts at, so 400 Hz is 400 Hz on a hi3516cv100 as much as on an
hi3516ev300. Anything from 50 Hz to 20 kHz is accepted. If your illuminator
hums or your footage shows banding, move it.

If a channel is set but the lamp cannot be brought up — the wrong pin, or a pin
something else on the board already owns — majestic says so in the log and
falls back to driving `backlightPin` as a plain switch, rather than leaving you
in the dark.

On hi3516cv100 and hi3518ev100, setting a channel here normally also takes it
away from the image processor's own aperture control, which those chips bring
up enabled — unless `isp.iris.type` is `DC`, which reserves it for the lens
instead. See "Iris control, and who owns a PWM channel" below if this camera
has a motorised lens.

With a channel set, `backlightPin` is ignored, but `backlightInvert` is not:
on an active-low driver the duty still reads as brightness, 0 for dark and 100
for full, and the lamp is still left off at the moments the camera is not
deciding.

A duty of 0 is a real off rather than a very low brightness. Dimmer hardware
cannot emit a pulse of no width at all — asked for one it emits its shortest,
which is far too brief to measure and quite bright enough to see on an
illuminator with a driver behind it — so at zero the camera stops driving the
pad instead of asking for an impossible pulse. That applies in day mode and at
start-up, not only at shutdown. On an active-low lamp the same promise is kept
the other way round, by continuing to hold the pad rather than letting go of
it, because there it is releasing the pad that would light the lamp.

At night the lamp lights at the maximum and then trims itself to the ambient
light every couple of seconds — brighter when the scene is starving, dimmer
when the lamp overshoots — between the two duty bounds. The lamp's own light
can never talk the camera back into day: the trim stops dimming well above the
day threshold, so only real dawn ends the night. The current percentage is the
`night_light_duty` gauge on `/metrics`, and the dashboard's day/night line
shows it as "lamp 43%".

#### When the lamp burns out what you were trying to see

That trim steers by how hard the camera is working to expose the scene, which
is a judgement about the picture's **average**. It is also, exactly, the
quantity auto-exposure spends its time holding constant — so a bright lamp
close to a person or a number plate can wash that subject out while the
average stays where AE wants it and the lamp never notices. Measured on one
camera, scene and lighting fixed, taking the lamp from 1% to 100%: the share
of the subject at the top of the scale went from 34% to 53%, the *background*
got about a third darker as AE compensated, and the average moved four counts
out of 255.

Two settings answer that, both doing nothing until you set them.

```yaml
nightMode:
  backlightHighlightPct: 25   # 0 = off
  backlightPwmGamma: 1.65     # 1.0 = off
```

`backlightHighlightPct` watches the other end of the picture — the share of it
sitting in the top sixteenth of the brightness scale — and holds the lamp to a
lower ceiling while more than that share is there. It only ever lowers: a
genuinely dark, distant scene still reaches full output when nothing is
clipping. Backing off takes a few seconds and recovering takes rather longer,
on purpose, so a passing headlight cannot walk the lamp down and the lamp
cannot hunt against its own reflection. The share you should allow depends on
your scene and your lens, which is why there is no default worth shipping:
watch the `isp_highlight` gauge with the lamp at full and at its dimmest to see
the range your illuminator actually produces, then set the threshold below
where the subject visibly blows out. `night_light_cap` shows the ceiling
currently being held.

`backlightPwmGamma` deals with a different problem: on many illuminators the
light is nowhere near proportional to the current. One measured board gave
about 9% of its useful light at 1% duty and 20% at 10%, which leaves a
controller stepping a few percent at a time with almost no usable travel at the
dim end. Above 1.0 the setting spreads the travel out down there. Both duty
bounds stay exactly where you put them and off stays off, so it cannot push the
lamp under `backlightPwmMin` and reintroduce flicker. There is no correct value
in general — it describes a particular lamp and its driver — and the board
above worked out at about 1.65.

Where the camera's ISP cannot report the brightness distribution, `isp_highlight`
is simply absent and the guard stays inactive rather than guessing; the gamma
setting works regardless.

On Novatek NT9856x in 2-frame HDR, `isp_highlight` is about the long exposure:
the short one may still hold detail where the long one has none.

### Two lamps: infrared and white

Some cameras carry a white lamp beside the infrared one, each on its own PWM
channel:

```yaml
nightMode:
  irLightPwmChannel: pwm8
  whiteLightPwmChannel: pwm9
  colorNight: false           # true = a colour night: the filter stays in
                              # and the white lamp lights it, not the IR one
```

`colorNight: true` keeps the IR-cut filter in at night, keeps the picture in
colour with the daytime image settings, and lights the white lamp instead of the
infrared one. `colorToGray`, on by default, is about the infrared night only: it
makes that picture black and white, and has no say over a night the white lamp
lights.

**The two lamps can be dimmed differently.** They are different emitters behind
different drivers, and one may want a frequency or a ceiling the other does not.
`backlightPwmFreq`, `backlightPwmMin`, `backlightPwmMax` and `backlightPwmGamma`
are the infrared lamp's, and the white lamp's too, unless it has its own:

```yaml
nightMode:
  irLightPwmChannel: pwm1
  whiteLightPwmChannel: pwm0
  backlightPwmFreq: 400       # the infrared lamp
  backlightPwmMax: 100
  whiteLightPwmFreq: 20000    # the white lamp, where it differs
  whiteLightPwmMax: 20
```

Each `whiteLightPwm*` key replaces its `backlightPwm*` counterpart for the white
lamp alone, and an empty one means "the same as the infrared lamp", so a camera
that sets none of them runs both lamps exactly as before. `whiteLightPwmMax` is
also how bright the white lamp is when it lights on its own — by hand, on
movement, on a sighting or by the sun.

**Since October 2026 the white lamp can also be its own actuator**, with
`nightMode.whiteLight`:

| Value | What the white lamp does |
| --- | --- |
| `auto` | Follows day and night: it lights a colour night and is dark otherwise. The default, and the only behaviour before the key existed. |
| `motion` | Lights at night when something moves, and goes out `whiteHoldSec` seconds (default 60, 5-600) after the last movement. Needs `motionDetect.enabled`. |
| `sun` | Lights while the sun is below `sunNightAngle`, whatever the picture says — the "on at dusk, whatever the scene" behaviour some cameras run on a timer. Needs the latitude and longitude; without them it follows day and night. Pair it with `switchBy: sun`: if the picture decides day and night, it is then judging dusk under a lamp already lit for it. |
| `manual` | Moved by hand only: `POST /night/white/on` and `POST /night/white/off` set it, `/night/white` toggles it. It stays as you left it across a settings change. |
| `off` | Never lit. The night is then an infrared one, even with `colorNight` on. |
| `detect` | Lights at night when the camera **sees** someone, not when anything moves, and goes out `whiteHoldSec` seconds after the last sighting. Described below. |

**With `colorNight: true` and any of `motion`, `sun`, `manual` or `detect`, the
night is in colour exactly while the white lamp is lit.** The rest of the night is under
the infrared lamp, and black and white unless you have turned `colorToGray` off. So a camera can watch in infrared all night, and switch to a
colour picture lit by the white lamp when someone walks in. Each change runs in
the same order as a dusk or a dawn, so infrared never reaches a colour picture.
The filter really does move each time, which is worth knowing on a busy scene.

Before it believes a day, the camera puts its own light out for a few seconds to
check the scene. That check now puts the white lamp out too, so a white lamp lit
at night cannot buy a day and then lose it again when it goes out.

#### The white lamp on a sighting

`motion` lights the white lamp for anything that moves: leaves, rain, headlights
on the street, the insects the lamp itself draws in. And it lets the lamp go out
under someone who has stopped moving. `whiteLight: detect` waits for object
detection to see one of the things you choose instead:

```yaml
nightMode:
  whiteLightPwmChannel: pwm9   # your board's white lamp, as in the example above
  colorNight: true
  whiteLight: detect      # "When someone is seen at night" in the WebUI
  whitePeople: true       # the default
  whiteAnimals: false     # cats and dogs
  whiteVehicles: false    # cars, trucks, buses, motorcycles, bicycles
  whiteHoldSec: 60        # after the last sighting, 5-600 s
```

The night stays grey under the infrared lamp, with the filter out, until the
camera sees a person (or whatever you chose). Then the white lamp comes on and
the picture turns colour. Someone who stays in view keeps it lit, standing still
or not, because every frame that sees them counts again. `whiteHoldSec` seconds
after the last sighting the night goes back to infrared. By day both lamps are
dark and the filter is in, as always.

It does not need object detection's alerts: choosing `detect` starts the
detector on its own, even with `objectDetect.enabled: false`, and what it sees
for the lamp raises no alert, event or recording. Choosing it or leaving it
restarts the night and the detector, not the video.

**What it needs.** A white lamp on a PWM channel (`whiteLightPwmChannel`) and a
camera that can run object detection. Where either is missing the WebUI doesn't
offer the mode, and the API refuses it. The classes offered are the ones the
camera can detect. A camera with a neural processor sees people,
cats and dogs, and vehicles, including someone standing still. The XM530V200's
own detector sees people only. On one that detects on its CPU it is people
only, found where something moved. [Object detection](object-detection.md#which-cameras)
lists which camera is which. An older
majestic doesn't know `detect`, warns, and treats it as `auto`, which lights the
white lamp all night.

**The demo camera.** The Zenointel SD-2N-4G's profile ships this as its night,
with `whiteHoldSec: 10`. Its pan/tilt head also follows the person it sees (see
[Follow](ptz-live.md#follow)), so whoever walks in is lit, in colour, and kept in
the middle of the picture.

`night_white_light` on `/metrics` is 1 while the white lamp is lit and 0 while it
is dark. It is absent under `auto`, where the lamp is the night's own and
`night_light` already says what it is doing.

### Iris control, and who owns a PWM channel

A DC iris is a motorised aperture: the camera drives a coil through a PWM
channel and the lens opens and closes to follow the light. Most cameras do not
have one — a fixed lens has nothing to drive — and on those the whole subject
would be uninteresting, except on the oldest HiSilicon parts, where it decides
something that has nothing to do with lenses.

```yaml
isp:
  iris:
    type: DC          # none (default) | DC | P
```

`P` is offered by the settings schema and implemented nowhere; asking for it
is refused with a message in the log rather than silently ignored. The PID
terms and duty limits beside `type` shape how the aperture is driven. They
exist from hi3516cv200 upwards but not on the hi3516cv6xx family, and there is
no reason to touch them on a camera that works.

**On hi3516cv100 and hi3518ev100, `type` also decides who gets a PWM channel.**
The image processor on those chips comes up running its own automatic-aperture
controller, and that controller programs a PWM channel for itself whether or
not a lens is attached to it. On a fixed-lens camera there is nothing for it to
move — but if you have wired an illuminator to a PWM pad, there is now
something for it to interfere with, and the two take turns overwriting each
other. The symptom is a lamp that ignores the camera: the reported duty moves,
`night_light_duty` on `/metrics` says 43% or 0%, and the illuminator stays at
whatever brightness it was.

Majestic settles it by ownership, and the rule is read in this order:

1. **`isp.iris.type: DC` wins.** You have said there is a lens to drive, so the
   aperture controller is left alone whatever else is configured. A lamp then
   needs a channel of its own, or a plain switched lamp on `backlightPin` —
   two things cannot share one PWM channel, and which of them matters is the
   one thing the camera cannot work out for itself.
2. **Otherwise, a dimmable lamp takes the channel.** With
   `nightMode.irLightPwmChannel` or `whiteLightPwmChannel` naming one, the aperture controller is
   switched off at start-up so the lamp has it.
3. **Otherwise nothing is changed.** No `DC`, no dimmable lamp, and the
   controller is left exactly as the chip brought it up — so a camera that
   really does have a motorised lens and never set `isp.iris.type` keeps
   working across an upgrade.

One timing caveat, and it is the exception to this page's general rule that a
setting applies to the running streamer. The lamp itself does start straight
away: save a channel and Night mode restarts with the dimmer in hand. But
switching the aperture controller off is start-up work, so on a camera that
booted *without* a dimmable lamp the two will contend for the channel until
the camera is restarted — the lamp will look erratic rather than dead. Setting
it and rebooting once is the whole of the workaround; a camera that ships with
its lamp configured never sees this.

### Stopping the sensor and ISP when nothing is watching

Turning both video streams off stops the *encoders*, but the sensor and the
image pipeline behind them keep running, and that is where most of the power
goes. On HiSilicon, Goke and Ingenic the camera can stop the sensor and its
image pipeline as well, and not just the encoders:

```yaml
isp:
  suspendWhenIdle: true   # default false
  suspendIdleSeconds: 5   # grace period, 1-300
```

These arrived in the nightly builds of 5 September 2026. A build without them
answers `404` to the API and does not show them in the web interface, so if the
keys are missing the firmware is older than the feature rather than the camera
being unsupported.

Audio, RTSP, the web server and the API keep running throughout, so a camera
stays reachable, keeps answering its API and keeps streaming its microphone
while its sensor is asleep. Enabling a stream brings the picture back.

Measured at the PoE port on a Hi3516EV300 + IMX335, with both streams and audio
configured, averaged over 60 samples per state:

| state | power drawn | die temperature |
| --- | --- | --- |
| both encoders streaming + audio | 2.06 W | 62.1 °C |
| both encoders disabled, sensor and ISP still running | 1.77 W | 56.2 °C |
| **idle-suspended** | **1.01 W** | 49.5 °C |

Suspending halves the draw. Stopping the encoders alone accounts for 0.29 W of
that and stopping the sensor and ISP for a further 0.76 W, which is why the setting
exists at all — the second saving is nearly three times the first, and nothing
before this could reach it. Temperature understates the difference badly, so
judge this by current if you can measure it. The figures are draw at the port,
so they include the losses in the splitter and the cable; the board's own rail
is lower, and the ratio is the part that carries to a battery.

**It is off by default, deliberately.** A camera already in the field should not
begin power-cycling its sensor because somebody switched off a sub-stream.

Four behaviours worth knowing before turning it on:

- **Waking costs about two seconds of picture quality.** The sensor comes back
  with no exposure history, so auto-exposure starts from its default and
  converges. Frames arrive immediately and are correctly formed — they are
  simply overexposed while the loop closes. If you drive the camera from an
  external trigger, enable the stream slightly before the footage matters.
- **A snapshot will not wake it, a viewer will.** `/image.jpg` while suspended
  answers `503` with a message naming the setting, so a monitoring system
  polling for stills cannot keep a battery camera awake for ever. A client that
  stays connected to `/mjpeg`, or to MJPEG over RTSP, *does* wake it, and the
  camera goes back to sleep once that client leaves.
- **The ISP gauges leave `/metrics` while it is asleep.** `isp_again`,
  `isp_exptime` and the rest are readings from a stopped ISP, so they are
  omitted rather than reported stale. `node_hwmon_temp_celsius` and the memory
  gauges stay.
- **It saves power, not memory.** A suspended camera holds the same memory as a
  running one — see [Memory tuning](memory-tuning.md) for what actually frees
  any.

Motion detection counts as wanting frames, so a camera with
`motionDetect.enabled` never suspends.

### On-screen display and privacy masks

Two different things share the `osd` section, and they answer to different
switches.

The **text overlay** is the timestamp, or whatever `osd.template` renders. It is
drawn on each stream separately and sized for that stream's own frame, so the
clock takes up about as much of a 704x576 sub stream as it does of a 2592x1520
main one. Turn it on with `osd.enabled`, then choose which streams carry it:

| Key | Default | Applies to |
| --- | --- | --- |
| `video0.osd` | `true` | the main stream |
| `video1.osd` | `true` | the sub stream |
| `jpeg.osd` | `true` | `/image.jpg` and `/mjpeg` |

All three are on by default, so `osd.enabled: true` alone stamps every stream.
Turning one off leaves the others stamped.

`osd.weight: thin` shaves a pixel off every glyph stroke — with a floor. The
font is sized from the stream it lands on, so on a main stream the strokes
have pixels to spare and Thin visibly thins; on a narrow substream (704 or
800 wide) they are one or two pixels, and shaving there would not thin the
clock but erase it — which is exactly what older builds did. The thinning now
stops where erasure would begin, so **on a narrow stream Thin legitimately
renders at Normal weight**. That is by design, not a broken setting: Thin
means "as thin as this stream can draw without losing letters".

#### What a line can show

`osd.template` is a strftime pattern (`%d.%m.%Y %H:%M:%S`), plus readings
written `%{name}` or `%{name:arg}`. `osd.overlays.<n>.template` takes the same
codes. Up to seven extra lines (six on XM530), each with its own position,
size and font, can sit beside the clock.

```yaml
osd:
  enabled: true
  template: "%d.%m.%Y %H:%M:%S"
  overlays:
    1:
      template: "CPU %{temp}  up %{uptime}"
      anchor: bottom-left
```

| Code | Shows | When there is nothing to show |
| --- | --- | --- |
| `%{temp}`, `%{temp:F}` | the chip's own temperature, in whole degrees: `64°C`, `147°F` (the value `ipcinfo -t` prints) | `--°C` |
| `%{ms}` | the clock's milliseconds, `042`; the line then redraws every frame | — |
| `%{exposure}` | the shutter auto-exposure is holding, `33.3ms` (HiSilicon/Goke, from the Hi3516CV200 generation on) | `--.-ms` |
| `%{zoom}` | the lens magnification, `x3.2` (cameras with a motorised zoom lens) | `x?` |
| `%{plate}`, `%{plate:N}` | the latest licence plate read and its time, `12:31:05 A123BC77`; `N` counts back, 2 is the one before — see [Licence plates](majestic-lpr.md) | `--:--:-- ---------` |
| `%{plates}`, `%{plates:N}` | at the start of a line: the last 8 (or `N`, up to 16) reads drawn as a board | the latest read |
| `%{hostname}` | the camera's host name | — |
| `%{ip}` | the address the camera reaches the internet from | `-.-.-.-` |
| `%{uptime}` | time since boot, `3d 04:12`, or `04:12` under a day | — |
| `%{file:/path}` | the first line of a file — see [Your own values](#your-own-values-on-the-picture) | `--` |
| `%{text:name}` | a value sent over HTTP — see [Your own values](#your-own-values-on-the-picture) | `--` |
| `%{meter:name}`, `%{drums:name}` | a utility meter's reading; `%{drums:name}` draws it digit by digit over the meter's drums on SigmaStar and prints the reading as text elsewhere — see [Utility meters](majestic-meters.md) | a dash per digit |
| `%{power:name}` | the power an electricity meter's pulse LED says, `312 W`, `1.72 kW` — see [Live power from the pulse LED](majestic-meters.md#live-power-from-the-pulse-led) | `--- W` |
| `%{live:name}` | the meter's reading between its drums' steps, from the pulse LED, `29953.8712 kWh` | the drums' reading |

- **`%%` is a literal `%`.** That holds in front of a token too: `%%{temp}`
  prints `%{temp}`.
- **An unknown code prints as written.** A mistyped `%{tmp}` or `%q` appears
  on the picture as typed. Firmware before the `%{...}` codes stopped drawing
  the line at the first unknown code instead.
- **The `°` needs a recent firmware.** The OSD font in firmware from before
  the end of October 2026 has no degree sign, and draws an empty box in its
  place.

Older firmware spelled three of these as single letters. They are gone, and a
saved template that still uses one shows the letter as typed until it is
changed:

| Was | Now |
| --- | --- |
| `%f` (milliseconds) | `%{ms}` |
| `%@` (lens zoom) | `%{zoom}` |
| `%$` (exposure) | `%{exposure}` |

The WebUI's OSD page builds a line from chips — Date, Time, Temperature,
Shutter, Zoom, Hostname, IP address, Uptime, Your value — and names any code
the camera would not understand before it is saved. It asks the camera which
codes it has, so an older camera is only offered what it can print.

#### Your own values on the picture

A sensor wired to the board, a scale, or a number from another system can be
put on the video. The camera does not run anything for you: a script writes a
file, or something sends the value over HTTP. Either way, the line is redrawn
the moment the value changes, not on the next second's tick.

**From a file: `%{file:/path}`.** The token shows the file's first line. It
watches the file, so the picture changes as soon as the file does, with
nothing polling. Write the value aside and rename it over the old one, so the
line never shows half a value. For example, for a DS18B20 sensor read by a
script like the one in
[OpenIPC/sandbox](https://github.com/OpenIPC/sandbox/tree/main/scripts/temperature-sensor-ds18b20):

```sh
mkdir -p /tmp/osd
while true; do
    ev_dallas -u > /tmp/osd/outside.tmp && mv /tmp/osd/outside.tmp /tmp/osd/outside
    sleep 10
done &
```

```yaml
      template: "%H:%M  outside %{file:/tmp/osd/outside}"
```

The file rules:

- **Which files.** A file is shown if it is at most 4 KiB and is either in
  RAM (`/tmp`, `/run`) or readable by anyone, as `/etc/hostname` is. Anything
  else shows `--`, and the log says why. That keeps `/etc/shadow` and the key
  files off a picture a view-only viewer watches. OpenIPC's shell creates
  files that only root can read, so write a script's output under `/tmp`.
- **What is shown.** The first line, with control characters made spaces, up
  to 127 bytes.
- **`/proc` and `/sys` work too.** For example
  `%{file:/sys/class/thermal/thermal_zone0/temp}`. Those are read once a
  second, because the kernel does not report their changes.
- **A missing file** shows `--` until it appears.
- **At most 16 files** across all the lines.

**Pushed over HTTP: `%{text:name}`.**

```sh
curl -u root -X PUT --data-raw '12.40 kg' http://CAMERA/api/v1/osd/text/scale
```

`-u root` without a password makes curl ask for it, so it stays out of the
shell history and the process list. The request is plain HTTP, so send it
over a network you trust. A script on the camera itself needs no password:
the camera accepts requests from its own address without a login.

| Request | Does |
| --- | --- |
| `PUT` or `POST /api/v1/osd/text/<name>`, the value as the body | sets the value; answers `204` |
| `DELETE /api/v1/osd/text/<name>` | clears it, so the token shows `--` |
| `GET /api/v1/osd/text` | every value, as `{"scale": "12.40 kg"}` |

The value rules:

- **Kept in memory only.** A value is never written to the configuration, so
  a sensor can send one every second without wearing out the flash. It is
  gone after a restart, so the sender has to send it again.
- **Names** are `A-Z a-z 0-9 _ -`, up to 32 characters, with 16 at most; a
  17th is refused with `507`.
- **Values** are up to 127 bytes; a longer one is refused with `413`.
- **Who may send.** Sending needs a login. A media-only session, the kind
  another camera uses to show this one's video, cannot send.

A value that is already on an MQTT broker can be relayed with a loop on the
camera:

```sh
mosquitto_sub -h BROKER -t home/scale/weight | while read -r v; do
    curl -s -X PUT --data-raw "$v" http://127.0.0.1/api/v1/osd/text/scale
done
```

**How wide a value can get.** HiSilicon/Goke, Ingenic and Xiongmai resize the
overlay as the line changes. SigmaStar and Rockchip size it once, from what the
line said when it was built, and cut off whatever grows past that:

- **A file** is read as the overlay is built, so make sure it already holds a
  value as long as the longest you expect before the camera starts.
- **A pushed value** is gone after a restart, so the overlay is built around
  `--`. Reserve the room in the template instead, with spaces after the
  token, as many as the value can be longer than two characters:
  `"weight %{text:scale}        "`. On the families that resize, the spaces
  only widen the background plate a little.

A **privacy mask** is not part of that. It is a rectangle of the picture blacked
out, and it covers every stream that is running — both video channels and the
snapshot — because a stream showing the picture has to hide the same part of it.
Turning the text off on a stream does not uncover the mask.

Masks are written against the main stream's frame and scaled into each of the
others, so one rectangle describes the same part of the scene everywhere:

```
curl http://localhost/api/v1/config --data-binary @- <<'EOF'
{
  "osd": {
    "privacyMasks": "200x200x1200x900"
  }
}
EOF
```

Each rectangle is `left x top x width x height` in main-stream pixels — the same
format as `video0.crop`. A rectangle with no width or height covers nothing and
is ignored.

Masks do not need `osd.enabled`, and they do not follow `video0.osd`,
`video1.osd` or `jpeg.osd`. A camera that has never shown a timestamp can still
hide part of the scene, and turning a clock off never uncovers anything.

#### What each SoC family can do

| SoC family | Text lines | Logo (`osd.image`) | Privacy masks | A longer line |
| --- | --- | --- | --- | --- |
| HiSilicon/Goke | 8 | yes | yes | the overlay grows |
| Ingenic | 8 | T31 | yes | the overlay grows |
| SigmaStar, except the chips in the next row | 8 | — | yes | cut off: sized once |
| SigmaStar MSC313E, MSC316DC, MSC316DM | no OSD | — | **no** | — |
| Xiongmai | 7 on XM530, 8 on XM550 | yes | yes | the overlay is rebuilt |
| Rockchip RV1109, RV1126 | 8 | yes | yes | cut off: sized once |
| Rockchip RV1103, RV1106 | 8 | — | — | cut off: sized once |
| Novatek NT9856x | up to 8, see below | yes | yes | the overlay is rebuilt |
| Fullhan, Ambarella, XMedia | yes | — | — | — |
| GrainMedia, Allwinner | no OSD | — | — | — |

"Text lines" counts the clock line and the extra `osd.overlays` lines
together. Where there are masks, they behave the same on every family. Where
there are none, `osd.privacyMasks` does nothing: the area stays visible in the
video and in snapshots.

On Novatek NT9856x two lines cannot overlap: the second one is not drawn, and
the log names both. The streams also share room for eight pictures between
them. If the substream has its own size, as it usually does, four lines or more
do not all fit on it: the main stream keeps its lines, and the substream shows
fewer.

One exception is worth knowing. On SigmaStar, `motionDetect.visualize` and
privacy masks cannot both be drawn — they need the same hardware, and each wants
it configured its own way. Masks win: with both set, the picture stays masked and
the motion boxes are not drawn. With no masks configured, `visualize` behaves as
before.

### Motion detection

Motion detect is supported for HiSilicon/Goke, Ingenic, SigmaStar, Xiongmai,
Fullhan, Ambarella, XMedia, Novatek, Axera and Rockchip RV1109/RV1126.

SigmaStar MSC313E, MSC316DC and MSC316DM cameras need firmware from 2027-01-03
or later. They do not look at the bottom fifteenth of the picture, where the
brightness can change with nothing moving, and they draw no motion boxes.

It reports movement, whatever moved. To hear about people or vehicles only, or
about someone crossing a line, use [object detection](object-detection.md) and
[counting](counting.md); neither needs motion detection switched on.

When movement starts, `majestic` runs `/usr/sbin/motion.sh` with the bounding
box of everything that moved, in main-stream pixels, as four arguments:

```
/usr/sbin/motion.sh [x] [y] [width] [height]
```

The last two are the box's **size**, not its far corner.

Cameras built before September 2026 sent the far corner there instead —
every make except SigmaStar — and the two readings cannot be told apart from
the numbers alone, since `100 200 500 700` is a plausible box under either. So
if your camera predates that, settle it once rather than guessing: put a
one-line script at that path which logs what it was given, wave at the camera,
and look at the numbers.

```sh
printf '%s\n' "$*" >> /tmp/motion-args.log
```

Small third and fourth numbers, roughly the size of the thing you waved, are a
size. Numbers nearly as large as the frame, and always larger than the first
two, are a far corner — subtract the first two from them and the rest of this
page applies.

The script is run on the transition, not per frame, and no more than once every
five seconds.

**The camera's own light is not movement.** A lamp switching, the IR-cut filter
moving, or the picture changing between colour and grey alters every pixel, for
as long as the exposure takes to settle. Measured on an IMX415 camera, each
day/night switch produced seven to ten motion starts by itself. So for eight
seconds after any such change, a new movement is not reported — not to
`motion.sh`, not to recordings, not over ONVIF. Movement already under way when
the light changes goes on being reported, so a subject being recorded is not
lost to the camera's own lamp. The cost is a subject that starts moving again
inside those eight seconds: it is reported when they end, so a motion clip whose
post-roll ran out in the meantime closes and a new one opens. The camera cannot
tell that start from its own lamp's. `md_onsets_blanked_total` on `/metrics`
counts the changes of light that held a start back, once each. For the detections themselves — every box rather than one box
round all of them, live over a websocket, inside recordings, over ONVIF, and as
a per-day index — see [What the camera detects](analytics-metadata.md).

Enable motion detection in `majestic` configuration:

```
curl http://localhost/api/v1/config --data-binary @- <<'EOF'
{
  "motionDetect": {
    "enabled": true,
    "debug": true
  }
}
EOF
```

Motion detection is set up when the media pipeline is built, so unlike most
settings this one needs a reload to take effect:

```
killall -HUP majestic
```

To watch it work, ask the camera what it is seeing:

```console
$ curl -s -u root:PASSWORD http://CAMERA/api/v1/analytics
{"sources":[{"src":"motion","active":true,"w":3840,"h":2160,"n":3,"total":3,
 "pts":5773196434,"t":1789396178290757,"q":"k",
 "r":[[1200,300,240,180,0,0],[980,520,120,90,0,0],[2360,442,40,56,0,0]]}]}
```

`active` is whether it sees something now, and `r` is one `[x, y, w, h, class,
score]` per detection. Poll that while you wave at the camera, or open
**Settings → Events → Motion detection** in the web interface, which draws the
same boxes over the live picture. `/ws/analytics` streams them instead of
making you poll — see [What the camera detects](analytics-metadata.md).

`roi` says where motion counts. There is no setting for where it does **not** —
an `exclude:` line in the config is accepted by the parser and read by nothing.

`sensitivity` runs 0–8, and higher is more sensitive. Every value on that scale
is usable: the top of it used to ask the detector to treat any difference at
all as movement, which reported the whole frame as moving continuously whatever
was in front of the camera. If you are running firmware from before September
2026 and a camera at sensitivity 7 or 8 never stops reporting motion, that is
what you are seeing — drop it to 6 or update.

### Recording on motion

The script above used to be the only thing a motion event could drive. Since
September 2026 majestic can record a clip per event itself, and start it a few
seconds **before** the detector fires:

```yaml
records:
  enabled: true
  mode: motion            # "continuous" is the default and stays the default
  path: /mnt/mmcblk0p1/%F
  preRollSec: 5           # seconds kept from before the trigger
  postRollSec: 10         # seconds kept after movement stops
motionDetect:
  enabled: true
```

With nothing moving the camera writes no bytes at all. When the detector fires
it opens a clip, writes the seconds it was holding in RAM, and keeps recording
until movement has stopped for `postRollSec`. Two events a minute apart get two
files; two events in the same minute get `14-30.mp4` and `14-30-1.mp4`.

The detector waits two seconds of stillness before it calls movement over, so
something shifting in frame does not chop one event into several clips. A long
event still rotates on `records.split`, so an afternoon of movement does not
become one enormous file.

To have the camera run a script of yours when each clip is finished — or to get
a clip at all on a camera with no card — see
[When something moves](motion-events.md).

#### Don't raise `gopSize` above `preRollSec`

A recording can only begin at a keyframe, and `gopSize` is how many seconds
apart those are. The camera holds the last `preRollSec` of finished video in
RAM — but if there is no keyframe among those seconds, the run-up cannot be
written and the clip starts at the trigger after all.

Out of the box this is not a problem. `gopSize` is `1`, so every second held is
a possible starting point and the whole run-up survives; you do not have to set
anything. It becomes a problem on cameras where `gopSize` has been raised,
which people do to save bitrate — keyframes are the expensive frames.

Measured with someone walking into shot, `preRollSec: 5` throughout: at
`gopSize: 5` the clip opens on four seconds of empty room and the movement
starts at second five. At `gopSize: 30`, three consecutive events kept three
seconds, one second, and nothing at all — a keyframe lands inside the window
only when it happens to, and getting the run-up sometimes is more confusing
than never getting it.

So if you have lengthened `gopSize` for bandwidth and want the run-up back,
bring it back to `preRollSec` or below. Raising `preRollSec` past `gopSize`
works too, but it is the expensive direction: the run-up is held in RAM, and
the limit below applies.

With `video0.storageSaver` on, the keyframes are 10 s apart however short
`gopSize` is (or `gopSize` apart, if that is longer), so compare `preRollSec`
with that interval instead — see
[Storage saver](majestic-encoder-tuning.md#storage-saver--videonstoragesaver).

The camera says so when it happens:

```
Motion: no run-up — none of the 5s held opens at a keyframe.
Set video0.gopSize at or below records.preRollSec (5s) to keep it.
```

The run-up is also limited by RAM. It gets the seconds you asked for at the
stream's own bitrate, capped at an eighth of the board's memory and never more
than 8 MB — so five seconds at 4 Mbit, about 2.4 MB, fits comfortably on a
32 MB camera and is trimmed on a 16 MB one, which logs what it could actually
keep. `records_preroll_bytes` reports what it is holding at any moment, and `0`
while nothing is armed: the run-up is kept only while motion recording wants
it, not at all times.

#### Checking it

```
curl -s http://<camera>/metrics | grep records_
```

`records_motion_clips_total` counts clips closed by an event. If that and
`records_fragments_written_total` are both zero, nothing is triggering — start
with `motionDetect.enabled` and `sensitivity`. `records_fragments_skipped_total`
climbing by several per event is the `gopSize` problem above, and
`records_preroll_bytes` says what the run-up is holding right now.

Majestic warns once, when recording is switched on, if `records.mode` is
`motion` while `motionDetect.enabled` is off — a camera that has quietly
stopped recording looks exactly like one where nothing has moved.

### Recordings, and what survives a power cut

Recording writes fragmented MP4 to the card. A few things are worth knowing.

**The card is committed on a timer, not per frame.** `records.syncSeconds`
(default 30) is how often the open clip is flushed, and it bounds what a power
cut costs: the fragment being accumulated, whatever is queued, and whatever the
card had not yet committed. In practice a cut leaves the clip playable to its
last whole second — five sysrq-b cuts on a test camera produced five clips that
played end to end.

**A clip may need trimming.** vfat has no journal, so past the last committed
byte a file can hold whatever a deleted file left in the clusters it grew into.
Majestic checks the most recently written clip when it starts, and there is a
tool for the rest:

```
/etc/init.d/S95majestic stop
majestic --repair /mnt/mmcblk0p1 --dry-run   # report only
majestic --repair /mnt/mmcblk0p1             # trim
/etc/init.d/S95majestic start
```

It refuses to run while majestic is running, because the clip being written has
a "tail" that is simply the recording in progress. It **never** empties a file:
a clip with no header cannot be played, but it is still footage, and it is
reported and left alone rather than deleted.

**Watching the recorder.** `/metrics/records` is majestic's own verdict on the
card, which the filesystem cannot give you — a card can be mounted read-write
with room on it and still be taking nothing:

```
records_state 0                     # 0 ok, 1 degraded, 2 failed, 3 offline
records_stood_down 0                # 1 while recording is deliberately paused
records_fragments_dropped_total 0   # the card could not keep up
records_write_errors_total 0
records_fsync_us_max 18825          # a stalling card shows here first
records_bytes_written_total 471334912       # since this camera last started
records_card_bytes_written_total 3743551254528   # ...and to this card, ever
records_card_start_time_seconds 1762041600  # when that count began; 0 = the
                                    # camera has never had a clock it believed
```

`records_state` is a verdict on the storage, so it cannot tell you the
difference between a card that has gone and a recorder somebody paused on
purpose. `records_stood_down` is what says the pause was deliberate — worth
checking before treating a quiet recorder as a fault.

The two `records_card_` figures are kept in a small file on the card rather than
in the camera, so they survive a restart and travel with the card: move it to
another camera and the count carries on, put a different card in and it starts
again. They are committed on the same `records.syncSeconds` timer as the clip,
so a power cut costs at most one interval of counting, and setting that key to 0
leaves them to be written when the clip is closed. Read
`records_card_bytes_written_total` as **a lower bound on the card's wear from
this camera only**, never as a remaining-life figure — no SD card states its
rated endurance anywhere a host can read it. [Is the SD card actually storing
your footage?](sd-card-diagnostics.md#written-by-this-camera) is the longer
version.

The Recordings page in the web interface reads the same numbers and says so in
words.

**Pausing the recorder.** Recording can be stopped and started at runtime
without touching `majestic.yaml` and without rebuilding the video pipeline, so
RTSP and WebRTC viewers are not disturbed:

```
curl -X POST http://localhost/api/v1/records/standdown
{"stoodDown":true,"resumesInSec":600}

curl -X POST http://localhost/api/v1/records/resume
```

The pause closes the open clip properly and lets go of it, which is what makes
the card **possible to unmount** — it does not unmount anything itself, and a
paused camera still has the card mounted. Nothing is safe to pull until an
`umount` has actually succeeded. It expires on its own after ten minutes,
because a pause that outlives its reason is a camera quietly not recording.

`stoodDown` in the reply is what actually happened rather than what was asked
for, and it is also how you tell whether this camera has the feature at all: a
build without it answers **200 with an empty body** rather than an error, so
the status code will not tell you and a script that trusts one will think it
paused a camera it did not.

This is what [changing the SD card on a running
camera](sd-card-swap.md) is built on, and that page is the guided version.

### A second camera

Most cameras have one. Some have two, and where they do, everything below
addresses them the same way.

> This section is about a second *source* inside one camera. A second
> **device** that looks at the same scene — a narrow camera beside a wide one —
> is a different thing, watched from the first camera's live view once the two
> are calibrated against each other: see
> [Two cameras, one scene](two-cameras-one-scene.md).

There are two ways a camera comes to have a second source. A few boards carry a
**second sensor** of their own — see
[Cameras with more than one sensor](#cameras-with-more-than-one-sensor). And on
builds with the USB dual-role package, a **USB (UVC) webcam** plugged into the
camera's USB port is published as another camera beside the built-in one.

> The USB webcam path is new: the **Goke gk7205v200/v500** OTG builds and the
> **Hi3516EV200** family builds carry it. It is deliberately being rolled out one
> platform at a time, after testing on real hardware, so other SoCs will follow
> rather than having it already. If your camera's web interface has no **USB** page and no `usbcam`
> keys in its configuration, its build does not have the feature.

#### Which sources a camera has

Ask it:

```
curl -u root:PASSWORD http://<camera-address>/api/v1/sources
```

```json
{"sources":[
  {"camera":0,"kind":"sensor","streams":[
    {"id":0,"subtype":"main","codec":"h264","fps":20,"width":1920,"height":1080,
     "flowing":true,"configured":true,"present":true,"rtsp":true},
    {"id":2,"subtype":"mjpeg","codec":"mjpeg","fps":5,
     "configured":true,"present":true,"rtsp":false}]},
  {"camera":1,"kind":"external","streams":[
    {"id":5,"subtype":"mjpeg","codec":"mjpeg","fps":30,"width":640,"height":480,
     "configured":true,"present":true,"rtsp":false}]}]}
```

A camera with one source answers with one entry, which is how a page can tell
whether to offer a choice at all.

| field | meaning |
|---|---|
| `camera` | 0 is the camera's own picture. On a board with more than one sensor, 1 and up are the sensors one by one; a USB webcam comes after them. |
| `kind` | `sensor` for a built-in one, `external` for a USB webcam. The camera does not name it in words — the web interface does that, so it can be translated. |
| `id` | The stream's number on this camera, `3 * camera + subtype`. URLs do not take it; they take the camera and the subtype, below. |
| `subtype` | `main`, `sub` or `mjpeg`. |
| `codec` | What this stream carries. Absent when nothing is behind the id. |
| `configured` | The configuration asks for this stream. |
| `present` | The machinery behind it is up right now. |
| `flowing` | A picture has actually been seen. **Absent on an MJPEG stream**, which has no keyframes to report — absent means "cannot say", not "no". |
| `rtsp` | The RTSP server will serve this stream. The sub track needs `video1.enabled` and the JPEG track needs `jpeg.rtsp`. |

`configured` and `present` are separate on purpose: a stream you switched on
that did not come up reads `configured: true, present: false`, which is the
answer that tells you something is wrong rather than that nothing was asked for.

#### Addressing a camera

Every URL names the camera with `camera=N` and, where there is a choice, the
stream with `stream=K`: 0 for the main stream, 1 for the sub stream, 2 for
JPEG. Without `camera=` it is camera 0, the built-in one.

```
rtsp://<camera-address>/stream=0?camera=1          camera 1, main stream
rtsp://<camera-address>/stream=0/camera=1          the same, as a path
ws://<camera-address>/ws/video?camera=1&stream=0   the same, low latency (fMP4/MSE)
http://<camera-address>/mjpeg?camera=1             camera 1, MJPEG
http://<camera-address>/image.jpg?camera=1         camera 1, snapshot
```

`stream=` takes 0, 1 or 2 and nothing else: the older form that put the camera
into the stream number (`stream=3` for the second camera's main stream) is
refused. So is a camera the device does not have — RTSP answers 404 and HTTP
400 — rather than being answered with camera 0's picture. Older firmware took
`?channel=N` on the image endpoints; current firmware does not read it, and a
URL that still says `channel` gets camera 0.

A camera does not have every stream just because it has a number. Which ones
exist is what `/api/v1/sources` answers, and it is worth asking rather than
assuming: a **USB webcam publishes exactly one stream** — MJPEG (`stream=2`)
by default, or H.264 as its main stream (`stream=0`) when `usbcam.codec` is
`h264` or `transcode` — and never a sub stream. Asking for one it does not
publish gets you nothing, which looks like a broken camera and is not.

RTSP and `/ws/video` want a stream they can carry, so they are the H.264 and
H.265 case — a webcam left on MJPEG is reached through the image endpoints
instead. `/ws/video` refuses an MJPEG stream outright rather than holding a
socket open that will never carry a frame.

#### Watching it in the web interface

With more than one source, the **Live** page grows a chooser beside the
Main/Sub buttons — *Sensor* and *USB camera*. Picking one switches the picture
and remembers the choice for next time.

Two things follow from the source you pick, and they are not faults:

- **The Main/Sub/Auto buttons may go unavailable.** They pick between encoder
  channels, and a webcam in its usual MJPEG mode publishes one stream. There is
  nothing to choose between.
- **The WebRTC/MSE buttons may go unavailable too.** Neither transport can carry
  an MJPEG stream, so such a source plays over plain HTTP instead. Set
  `usbcam.codec` to `h264` or `transcode` and the same webcam moves to stream 3
  as H.264, at which point both transports work on it.

WebRTC and MSE (`/ws/video`) both take `camera=N` and play any camera with an
H.264 or H.265 stream; one with only MJPEG plays over plain HTTP.

#### Recordings

Recording takes camera 0 only, unless `records.allCameras` is `true` (off by
default). With it on, each camera records to its own files, and a camera's clips carry a
`-camN` suffix before the extension, so one directory holds them all:

```
12-04.mp4
12-04-cam1.mp4
```

The Recordings page shows one camera's timeline at a time, with a picker when
more than one has written that day. That is not just filtering: gaps, joins and
durations only mean anything within a single camera's footage.

#### Switching the port between the two roles

A camera can consume a webcam or *be* one, and not both at once — there is one
USB controller. The **USB** page in the web interface switches between them and
saves the settings that go with the choice. Doing it by hand means changing the
port's role and the `usbcam`/`uvcgadget` keys together, in that order; the page
exists so that ordering is not yours to get right.

#### Cameras with more than one sensor

A board with two lenses shows them as cameras of their own, and every way of
watching it — RTSP, the image endpoints, `/ws/video`, WebRTC, NETIP, ONVIF and
recording — counts them the same way:

- **Camera 0** is the board's own picture. Where the board makes one of both
  lenses together (the two-lens Xiongmai V200 boards below: a split, one
  lens above the other), it is that. Where it does not, it is the first sensor.
- **Camera 1, 2, …** are the sensors one by one. On a board that makes no
  combined picture, camera 1 is camera 0 again — the same stream, not encoded
  twice.
- A USB webcam, if there is one, takes the number after the sensors.

**Settings are shared.** `video0`, `video1` and `jpeg` are per kind of stream,
not per camera: every camera's main stream follows `video0`. An NVR that
changes the encoder settings of one lens's channel changes them for all of
them.

**On an NVR.**
- **NETIP** (XMeye-compatible recorders): one login on the usual port, and the
  device reports as many channels as it has cameras. Channel 0 is camera 0,
  channel 1 the first lens, and so on; main and sub are chosen as on any
  channel. NETIP is off by default and needs `netip.user` and `netip.password`
  set first; see the `netip` keys in [Majestic configuration](majestic-config.md).
- **ONVIF**: each camera is a video source of its own, with its two profiles —
  camera N's are `PROFILE_<2N>` and `PROFILE_<2N+1>` on source `V_SRC_<N>`, all
  on the same port. A recorder that logs in with a digest needs
  `onvif.password`; see [ONVIF](#onvif).
- Whether a recorder adds all the channels at once or needs each one added in
  turn depends on the recorder.

**Motion is reported for the device, not per camera.** Movement seen by either
lens is one event: over ONVIF it names no video source, so a recorder that
added three channels shows it on all three; over NETIP it is reported on
channel 0.

##### Two-lens Xiongmai V200 boards

`isp.layout` says how the board's sensors are wired and what streams are made
of them. `auto` (the default) works it out from the sensors it finds, and a
board's name picks its layout outright where `auto` gets it wrong:

| Board | `isp.layout` | Cameras |
|---|---|---|
| X2-WQ2 (XM550V200, two SC2336, one on MIPI and one on DVP) | `auto`, `x2-wq2-pair`, `x2-wq2-dual` | three |
| X6C-WEQ (XM530V200, two SC2336 on MIPI) | `auto`, `x6c-weq` | three |
| IPG-X6C-WEQ (XM530V200, SC2336P on MIPI, SC2336P on DVP, mounted turned) | `auto`, `x6c-weq-dvp` | three; both lenses upright with `image.mirror` and `image.flip` off |

Three cameras, all encoded at once, at the 12.5 fps the two sensors run at
together:

| Camera | Main stream | Sub stream |
|---|---|---|
| 0, the split (wide lens above, zoom below) | 960x1072 | the same stream as its main |
| 1, the first lens | 1920x1080 | 640x360 |
| 2, the second lens | 1920x1080 | 640x360 |

Why these sizes:
- **The encoder's budget.** With several streams at once the chip's H.265
  encoder holds about 72 million pixels a second in total. The table above is
  about 71. Past the budget the streams do not all slow down together: one of
  them falls to 2–4 fps. So the lenses' main streams are made smaller, in their
  own proportions, until everything fits — the X6C-WEQ's 2304x1296 lenses come
  out at 1920x1080.
- **Three outputs per lens.** The chip's scaler makes three pictures of each
  lens: its main stream, its sub stream and its half of the split. There is no
  fourth, so the split has no sub stream of its own, and asking for camera 0's
  sub stream gets the split's main.

A layout written out in full, rather than as a board's name, is taken exactly
as written — for example one full-size split as the only camera, if that is
what you want. Older firmware gave the X6C-WEQ and `x2-wq2-dual` layouts that
single split and no lens cameras.

### How many people can watch at once

A viewer whose connection is slower than the stream makes the camera hold the
video it has not managed to send. That is normal, and brief, on a link that
recovers. It stops being brief when the viewer goes away without closing the
connection — a laptop that sleeps, a browser tab a phone has frozen, a recorder
on a link that has dropped — because then nothing is ever read and the camera
goes on holding frames for someone who will never take them.

Each way of watching has always had a ceiling on what the camera will hold for
one viewer. Since the 2026-09-18 build there is also a ceiling on the **total**
across all of them, worked out from the board's memory when the camera starts.

It matters most on a small board. With no total ceiling, enough stalled viewers
exhaust the camera's memory, Linux kills the streamer, and a few minutes later
the watchdog resets the board. From outside that looks like a camera rebooting
on its own every minute or two, with nothing in the logs you can collect over
the network — the explanation is in the kernel's own log, which the reset
destroys.

#### What it works out to

The allowance follows the memory a board still has free once video is running,
and not the memory it reports in total — on some parts most of that total is
reserved for video before Linux ever sees a request for it. What it comes to is
worth reading off the table rather than predicting: `live_backlog_budget_bytes`
on `/metrics` is what your own camera settled on.

Measured at boot on cameras of each class, at the default `system.buffer`:

| board | RAM Linux reports | free with video running | viewers |
|---|---|---|---|
| Hi3518EV200, Hi3516EV200, GK7205V200 | 27 MB | 10–13 MB | 3–4 |
| Hi3516EV300 booting `mem=128M` with a 96 MB video reservation | 121 MB | 16 MB | 5 |
| Hi3516CV300 | 59 MB | 43 MB | 13 |
| GK7205V300, Hi3516AV300 | 121 MB and up | 100 MB and up | 16, and the allowance is not what limits it — see below |

On a board with room to spare, memory stops being the constraint and a ceiling
of **16 simultaneous connections per protocol** applies instead: the web
interface's live preview refuses a seventeenth, and so does RTSP. `/mjpeg` and
`/video.mp4` have no count of their own and are held to the memory allowance
alone. On such a board `live_backlog_sessions` reads higher than the number of
connections you can actually make, because it answers what the memory would
allow rather than what the protocols will accept.

The third column is the one to read, and the second is a trap. The Hi3516EV300
row has twice the total memory of the Hi3516CV300 row and less than half the
room, because most of its RAM is reserved for video before Linux ever sees a
request for it.

#### The lever is `system.buffer`

`system.buffer` is how much the camera will hold for one viewer, in KiB.
Default 1024; anything outside 64–8192 is brought into that range. It is also
what decides how many viewers fit: a smaller figure per viewer buys more of
them.

So lowering it admits more viewers, each with less tolerance for a stuttering
link. On a 27 MB board, `system.buffer: 256` takes a camera from three or four
simultaneous viewers to nine or ten. `live_backlog_sessions` reports what any
particular setting has bought, so you can check rather than estimate.

#### What you see when it is full

The camera trims before it refuses, and refuses before it disconnects anybody.

- A viewer who falls behind is sent keyframes only until they catch up, so a
  short hiccup costs smoothness rather than the session.
- A connection that will not fit is refused when it is made: **503** from the
  web interface's live preview, from `/mjpeg` and from `/video.mp4`, and **453
  Not Enough Bandwidth** from an RTSP `SETUP` that asks for interleaved TCP.
  The refusal is immediate and explicit — a client that gets one has been told,
  not silently dropped.
- Only if the camera is still over its allowance does it disconnect the single
  viewer holding the most unsent video, one per second, until it is back inside
  it.

RTSP over UDP does not count against the allowance: its video does not pass
through the camera's send buffer, so a UDP client that stops listening costs
the camera nothing to hold.

#### Checking it

`/metrics` publishes the whole picture:

| metric | what it says |
|---|---|
| `live_backlog_budget_bytes` | the allowance this board worked out for itself |
| `live_backlog_used_bytes` | how much of it is being held right now |
| `live_backlog_reserved_bytes` | how much is spoken for by viewers already connected |
| `live_backlog_sessions` | how many viewers the allowance can hold |
| `live_backlog_pressure` | 0 while there is room, rising to 4 when the camera is trimming hard |
| `live_backlog_refused_total` | connections refused since boot |
| `live_backlog_shed_total` | viewers disconnected to stay inside the allowance |

If people are being refused, compare `live_backlog_reserved_bytes` with
`live_backlog_budget_bytes` and lower `system.buffer`. If
`live_backlog_shed_total` is climbing, someone is connecting and not reading —
and an idle browser tab left on a preview counts as a viewer just as much as
somebody actually watching.

### When the camera exceeds the bitrate you set

The Dashboard's **Encoder out** tile shows what the encoder is really producing,
and underneath it the rate you asked for — *of 1.0 set*. Most of the time the
two agree within a few per cent. When the top number sits at several times the
bottom one for a minute or more, the camera cannot keep the promise
`video0.bitrate` makes.

That used to be something you had to notice. Since the 2026-09-19 build the
camera works it out for itself and says so, on the tile and again beside the
settings that cause it.

It is worth catching, because a stream running at four times its configured
rate is not only a bigger stream. It is one the network was never sized for,
and on a small board it is the usual way into
[running out of memory for viewers](#how-many-people-can-watch-at-once).

#### What the rate control modes actually promise

`video<N>.rcMode` decides what the number in `video<N>.bitrate` means:

| mode | what the bitrate means |
|---|---|
| `cbr` | a target the encoder holds to continuously, spending more compression on a busy scene to stay there |
| `vbr` | a ceiling. The stream is free to use less on an easy scene, which most of the time it does |
| `avbr` | a ceiling, as in `vbr`. It uses less on a still scene and rises towards the number when something moves |

The camera reports any of the three that stays far over its number. Builds
before `nightly-20261225` did not report `avbr`. A peak of a few seconds is
normal in every mode.

From `nightly-20261226` on, the camera also tries to bring such a stream back,
as long as that does not ruin the picture for nothing:

1. A stream that stays more than about 20% over for 24 seconds is asked for
   less than you set.
2. If the encoder does not follow, it has no compression left to give. The
   whole rate goes back at once, and the stream is left to run over.
3. If the stream is more than 50% over and asking for less does not help, the
   camera repeats every second picture, so motion looks less smooth. It stops
   if that saves less than a quarter of the rate, and otherwise when the scene
   quiets down. Repeating pictures works on HiSilicon (except the Hi3516CV100
   family), Goke GK7205/GK7605, SigmaStar (except infinity3), Rockchip and
   XMedia. On HiSilicon and Goke it needs `isp.lowDelay` off.

So a noisy scene can stay over its bitrate, by up to about half without any
pictures being repeated. If you need the number held whatever the picture looks
like, set `maxQp` to 51, as described below.

It does not act in the first 48 seconds after a stream starts or its bitrate
changes: the encoder gets 24 to settle, and is then watched for 24 more.

Two things it cannot fix: a `maxQp` you have set too low for the bitrate, and a
limit that the keyframes fill by themselves.

#### The compression ceiling

`video<N>.maxQp` is the hardest the encoder may compress — a quantiser limit,
where a higher number means more compression and a coarser picture. Rate control
works by compressing harder when the scene gets busy, so this setting is the
room it has to work in.

Set it too low and the encoder runs out of that room. It cannot compress any
harder, so it exceeds the bitrate instead. **This is the single commonest
reason a camera goes over its configured rate**, and it is measurable: on a
hi3516ev300 with an imx335 watching the same outdoor scene at 1920x1080, H.264,
12 fps, `rcMode: cbr`, `bitrate: 1024`, with only this setting changed:

| `video0.maxQp` | what the camera produced |
|---|---|
| 42 | 758 kbit/s — inside its target |
| 30 | 4237 kbit/s — **four times** its target |

A healthy constant-bitrate channel stays at or under about 118% of its target;
that was measured across three very different scenes, from a smooth out-of-focus
gradient to foliage moving in wind.

42, the default on HiSilicon and Goke GK7205/GK7605, is not always enough
either. A large picture of a dark, noisy scene can need more compression than
that. Measured at night with `rcMode: vbr`, over 20 seconds each, once the
encoder had settled on the new setting:

| stream | `bitrate` | `maxQp: 42` | `maxQp: 51` |
|---|---|---|---|
| hi3516av300 with an imx415, 3840x2160 H.264, 8 fps | 1024 | 2092 kbit/s | 919 kbit/s |
| the same | 4096 | 3730 kbit/s | 3795 kbit/s |
| hi3516ev300 with an imx335, 2592x1944 H.265, about 9 fps | 1024 | 1893 kbit/s | 1187 kbit/s |
| the same | 512 | 862 kbit/s | 593 kbit/s |

Where the bitrate is enough for the scene, as at 4096 here, the ceiling is never
reached and raising it changes nothing.

The default depends on the chip:

| chip | default `maxQp` | highest |
|---|---|---|
| HiSilicon, Goke GK7205/GK7605, Fullhan | 42 | 51 |
| Ingenic | 45 | 51 |
| Xiongmai | 45, or 51 with `rcMode: cbr` | 51 |
| SigmaStar | 48, or 45 on infinity3 | 48 |

> **A camera that has been updated may still carry another ceiling.** A default
> only applies to a setting you have not set. A `majestic.yaml` that names
> `maxQp`, or one saved by an older web interface, which writes the whole form
> back, keeps whatever it holds, and updating the firmware will not change it.
> That can be a ceiling of 30 from before September 2026, which is too low, or
> a 51 that makes noisy scenes blocky. `nightly-20261225` alone had 51 as
> the default on every chip that takes it. Read it back rather than assuming:
>
> ```
> curl -s -u root:PASSWORD 'http://192.168.1.10/api/v1/config.json' | grep -A1 maxQp
> ```
>
> If it is below the default in the table and the stream is over its rate,
> setting the default is the fix.
>
> If it is already the default and you would rather keep the bitrate than the
> picture, raise it to the highest value the chip takes:
>
> ```
> curl -s -u root:PASSWORD 'http://192.168.1.10/api/v1/set?video0.maxQp=51'
> ```
>
> A `404` means the chip has no such setting:
> [Platform support](majestic-encoder-tuning.md#platform-support) lists which do.

Raising the ceiling costs picture quality on the scenes that need it: at 51 a
dark, noisy picture can break up into squares. The alternative is a stream that
runs over the rate you set, or a higher `bitrate`. If the
ceiling is already at its highest there is nothing left to give it, and the
bitrate, the frame size, the frame rate or the keyframe interval has to move
instead. On a large picture at a very low bitrate the keyframes alone can fill
the limit, and a longer `gopSize` is what helps.

#### The other direction: fewer frames than you asked for

The same watch covers the opposite failure, which has nothing to do with the
encoder. In low light the sensor holds its shutter open longer than one frame
period and slows down to suit — so a camera set to 12 fps can be delivering
three, or fewer, with its bitrate comfortably inside budget the whole time.

On the same hi3516ev300 after dark, with `video0.fps` set to 4, the camera was
producing 1.6 frames a second — counted off `venc0_encoded_frames_total` over
twenty seconds — while its bitrate stayed comfortably under target throughout.

This is normal after dusk and fixes itself at dawn. It is worth knowing about
because nothing else on the page shows it: the picture still moves, the bitrate
looks fine, and only the frame rate has gone. If it happens in daylight, the
exposure limit is what to look at — see
[Exposure and gain](#exposure-and-gain).

#### What you see

The camera waits until the condition has held for half a minute before saying
anything, so a passing keyframe or a busy few seconds does not raise it, and it
withdraws the moment the stream comes back inside its rate.

- On the **Dashboard**, a line under the Encoder output chart, and the region
  above the configured rate shaded on the chart itself so an overshoot reads as
  history rather than as one large number.
- On **Settings**, beside the Video section for the channel concerned, naming
  the setting to change.
- In the camera log, once when it starts and once when it clears — not
  repeatedly while it lasts.

A camera running a build older than this publishes none of it and shows
nothing, which is different from showing that everything is fine.

#### Checking it

`/metrics` carries the same picture, per channel:

| metric | what it says |
|---|---|
| `venc0_rc_state` | `0` while the channel is meeting what was asked of it, non-zero while it is not. The Dashboard and the camera log say which finding it is |
| `venc0_encoded_frames_total` | complete pictures encoded — the delta over time is the frame rate the camera is really achieving |
| `venc0_keyframes_total` | how many of those were keyframes |
| `venc0_rcvd_bytes` | bytes produced; the delta over time is the rate the Encoder out tile shows |
| `venc0_asked_kbps` | the rate the encoder is asked for now. Below `venc0_bitrate_kbps` while the camera is bringing a stream back, or a WebRTC viewer's link is slower. From `nightly-20261225` |
| `venc0_skipping_frames` | `1` while pictures are repeated to hold the bitrate. From `nightly-20261225` |
| `venc0_mean_qp`, `venc0_max_qp` | where compression is sitting against its ceiling, on the parts that can report it |

`venc1_*` says the same about the sub stream.

`venc0_rc_state` is **absent** rather than zero whenever the camera has no
opinion to offer — it has not been watching long enough yet, or this is a
channel it does not hold to a rate at all. A zero there would read as a
measurement that was taken and passed. So alert on the value being present and
non-zero, rather than on any particular number.

Comparing `venc0_mean_qp` against `venc0_max_qp` is the early warning: a
channel sitting a step or two under its ceiling is one busy scene away from
exceeding its rate, and no amount of watching the bitrate says so until it
already has.

### Live HLS

`hls.enabled` turns on an HLS stream at `/master.m3u8`. The camera serves the
playlists and segments only, no player page of its own: open the playlist in
Safari, VLC or any HLS.js player. It applies immediately — no restart, and recording is not interrupted
while you switch it on or off.

```yaml
hls:
  enabled: true
records:
  enabled: true       # optional, and worth having: see below
```

**HLS and recording used to be mutually exclusive.** They are not any more, and
running both is the better configuration rather than merely a permitted one.

#### Why recording makes HLS cheaper and faster

A recording on the card is already the format HLS serves. When the camera is
recording, the playlist describes byte ranges of the clip it is writing instead
of holding a second copy of every segment in RAM, so:

- **it costs no memory.** `malloc_hls_alloc_bytes` in `/metrics` reads 0 while
  HLS is served this way. With recording off it reads the size of the window
  instead — `hls.segments` multiplied by however much video a GOP is, which at
  a long `gopSize` and a high bitrate is tens of megabytes;
- **the live edge is about a second behind**, not a whole GOP. The playlist
  carries `EXT-X-PART` entries for the part of the stream still being written,
  so a player does not have to wait for the next keyframe before it has
  something to fetch.

HLS falls back to keeping segments in memory whenever there is no clip to
describe, or none a player could use: with recording off, with `records.key`
set — which scrambles the clips, so their bytes are not what a player needs —
and with `records.metadata` on, which adds a track to the clip that some
browsers refuse and that nothing on the HLS path would remove. It still works;
it is just the expensive way round, and `malloc_hls_alloc_bytes` in `/metrics`
goes from 0 to the size of the window when it happens. Size the camera's memory
for that before turning either key on.

`records.mode: motion` is refused rather than served badly. Between detections
nothing is written, so there would be no new byte ranges to describe and the
live edge would simply stop until something moved — which looks like a broken
stream, not like a setting anyone chose. Turning motion recording on therefore
turns `hls.enabled` off, and says so in the log; the settings page explains it
under the HLS switch while the recorder is in motion mode, rather than letting
the two be set against each other and leaving the result to be discovered. A
camera that has to do both is a camera that wants `records.mode: continuous`.

#### Low latency

The stream advertises `CAN-BLOCK-RELOAD=YES`, so a player that supports
Low-Latency HLS can ask for a playlist that does not exist yet and have the
request held until it does, rather than polling for it:

```
GET /video.m3u8?_HLS_msn=<segment>&_HLS_part=<part>
```

The camera answers the moment that part is written, so the wait is one part —
about a second, since a part is `records.fragmentMs` long and that defaults to
1000. A request for something more than one segment ahead is refused with 400
rather than held, and one that waits more than six seconds is answered with
504, which means the stream has stalled rather than that the player asked for
the wrong thing.

Players that do not implement blocking reload simply poll, and still get the
`EXT-X-PART` entries.

#### Segment length follows gopSize

A segment runs from one keyframe to the next, so the recorded stream's
`gopSize` sets it — `video0.gopSize` normally, and `video1.gopSize` when
`records.substream: true`, because HLS describes whichever channel is being
written. At `gopSize: 30` the segments are thirty seconds long, which makes a
player slow to start and each segment large; at `gopSize: 1` they are a second.
Parts make the *live edge* independent of that, but segment size is not, so a
camera serving HLS to players without low-latency support wants a shorter GOP
than one that is only recording. With `storageSaver` on for that stream, the
segments last 10 s, or `gopSize` if longer.

`hls.segments` sets how many finished segments the playlist offers, 2 to 8. It
is only a memory cost in the fall-back cases above.

#### Offering both streams

`hls.adaptive` puts both encoder channels in the master playlist, as two
variants with their own resolutions and bitrates, and the player picks whichever
its connection can carry and switches between them as that changes. Without it
the playlist has one variant: whichever channel is being recorded.

The second variant is not free, and the price is the memory the recorded one
stopped costing. Only the recorded channel can be described out of the clip on
the card; the other is held in RAM the older way, so `malloc_hls_alloc_bytes`
goes from 0 to roughly `hls.segments` multiplied by a GOP of that channel. On a
camera whose second channel runs a thirty-second GOP that is megabytes, and a
shorter `gopSize` on that channel is what brings it down.

It is also video only. The recorded variant carries the audio; duplicating it in
both would be work for something a player takes from whichever variant it is
playing.

Both settings apply without a restart, `hls.enabled` included.

### Broadcasts using RTMP

To instantly launch a YouTube broadcast, run these commands in the console:
```
curl http://localhost/api/v1/config --data-binary @- <<'EOF'
{
  "video0": {
    "codec": "h264"
  },
  "audio": {
    "enabled": true
  },
  "outgoing": {
    "servers": [
      { "url": "rtmp://a.rtmp.youtube.com/live2/you-key-here" }
    ]
  }
}
EOF
```

The API applies this live and saves it; no reboot is needed. RTMP is in Lite
and Ultimate builds, not FPV.

`servers` is a list because a camera can publish to several places at once, and
each entry carries its own settings. Older guides set `outgoing.enabled` and
`outgoing.server` here instead; those are deprecated and the API refuses them,
so a copy of the old command fails with 404 and changes nothing. A camera whose
config still has them keeps working — it converts them into the list on its
next start.

Examples of other addresses for different services:
- YouTube
    - rtmp://a.rtmp.youtube.com/live2/---KEY---
- Telegram
    - rtmps://dc4-1.rtmp.t.me/s/---KEY---
- RuTube
    - rtmp://upload.rutube.ru/live_push/---KEY---
- OK and VK
    - rtmp://ovsu.mycdn.me/input/---KEY---

Important ! Many RTMP services will only work if audio streaming is enabled, so be careful.

The outgoing stream sends an audio codec the RTMP container supports, converting
from `audio.codec` when needed, so `audio.codec` can stay on Opus for RTSP while
the broadcast still carries audio a service accepts. To pin a specific codec set
`audioCodec` on that destination (`aac`, `alaw`, `ulaw`, `pcm`); leave it empty
to follow `audio.codec`. A-law and mu-law are 8 kHz by definition and the encoder
resamples to it from whatever the microphone is capturing, so `audio.srate` can
stay wherever the rest of the camera wants it. Builds before 2026-09 did not
resample and needed `audio.srate: 8000` here, or the audio played back at the
wrong speed.

If the camera has no microphone, a destination's `audioSource` supplies a track
anyway:

```
outgoing:
  servers:
    - url: rtmp://a.rtmp.youtube.com/live2/---KEY---
      audioSource: auto     # auto | mic | silence | file | none
      audioFile: ""         # path to an ADTS .aac file to loop
```

These belong to the destination rather than to the section, so one camera can
send its microphone to one service and a looped file to another. Setting them
once for everything was the older shape; a config still written that way has
them moved onto its destinations on the next start.

`auto` (the default) uses the microphone when there is one and otherwise sends a
built-in silent track to services that require audio — including YouTube — so a
mic-less camera streams there without enabling audio at all, and nothing changes
for other destinations. `silence` forces the silent track everywhere; `file`
loops audio you supply instead (create one with
`ffmpeg -i music.mp3 -c:a aac -f adts loop.aac`; keep it under a megabyte, it is
held in RAM); `none` sends no audio.

We ask that you add information about other popular services here, thank you.

RTMP reconnection and timeout logic works as follows:

```
    0-200 tries = 10 seconds timeout
  200-500 tries = 60 seconds timeout
 500-1000 tries = 300 seconds timeout
    1000+ tries = 600 seconds timeout
```

### Other outgoing options

Every place the camera publishes to is an entry under `servers`. It is editable
in the WebUI under **Settings → Network & Integrations → Outgoing**, which also
shows what each destination is doing.

The address picks the protocol: `udp://` and `unix:` are sent as RTP, `rtmp://`
and `rtmps://` as RTMP, and `http(s)://` is WHIP. An entry is a bare address, or
a mapping carrying that address plus what belongs to that destination alone.

```
outgoing:
  servers:
    - udp://IP-1:port
    - udp://IP-2:port
    - unix:/tmp/rtpstream.sock
    - rtmps://dc4-1.rtmp.t.me/s/mykey
    - url: https://mediamtx.lan:8889/cam/whip
      token: s3cret        # bearer credential, if the endpoint asks for one
    - url: rtmp://a.example/live/key
      enabled: false       # keep the destination without dialling it
      channel: sub         # main | sub; absent means main
      naluSize: 4000       # RTP packet size for this destination alone
```

Each destination switches on and off by itself, so the one that has started
refusing connections can be parked without touching the two that have not.

> **A WHIP endpoint may keep the camera waiting before it answers.** Some
> servers will not reply to the offer until they have finished gathering their
> own ICE candidates, and one pointed at a public STUN server spends seconds
> doing that even when the camera is on the same LAN. The camera waits up to
> twenty seconds, and distinguishes the two cases in the log and in what
> **Outgoing** shows for that destination: an endpoint it never reached is
> reported as a network fault, one that was reached and stayed silent is
> reported against the far end. go2rtc is the common case and has a one-line
> cure; see
> [Letting the camera publish, instead of being polled](howto-frigate-integration.md#letting-the-camera-publish-instead-of-being-polled).

`thinEnhance` is the one setting that still belongs to the section rather than
to an entry: it drops the SVC-T enhancement layer for everything the camera
sends, so it sits beside `servers`, not inside it.

#### Settings that used to apply to the whole section

`enabled`, `server`, `substream`, `audioSource`, `audioCodec` and `audioFile`
each held **one** value for every destination at once, which stopped making
sense once there was a list of them. Each has the per-destination member that
replaced it — `server` became an entry's address, `substream` became `channel`,
and the three audio settings kept their names on the entry.

They are deprecated, not silently dropped. A camera whose `/etc/majestic.yaml`
still carries any of them reads them once and writes them onto its destinations
on the next start, so nothing has to be entered again and the file settles on
one spelling. Writing one through the API answers 404 instead.

`outgoing.naluSize` moved elsewhere rather than onto the entries: it is
`rtsp.naluSize` now, because the same setting sizes the packets RTSP clients
get. An entry can still override it for itself with the `naluSize` above.

### ONVIF

ONVIF is on by default (`onvif.enabled: true`). It authenticates against the
system accounts, so the account an NVR logs in with has to exist:

```
adduser viewer -s /bin/false -D -H
echo viewer:123456 | chpasswd
```

Some clients cannot work that way. WSSE `PasswordDigest` and HTTP Digest both
require the camera to *know* the password rather than just verify it, and a
hash in `/etc/shadow` cannot be used for that — so a client that speaks only
those, such as tinyCam Monitor or ONVIF Device Manager 2.2.x, is refused. For
those, set an ONVIF-only credential pair:

```
curl http://localhost/api/v1/config --data-binary @- <<'EOF'
{
  "onvif": {
    "username": "viewer",
    "password": "123456"
  }
}
EOF
```

It is opt-in and empty by default, and it is stored **in cleartext** in
`/etc/majestic.yaml` — that is the trade being made, so only set it if a client
needs it. When set, it is checked first and the `/etc/shadow` lookup is the
fallback.

Majestic also answers mDNS (`mdns.enabled`, on by default) alongside ONVIF's own
WS-Discovery: `openipc.local` always, and `<hostname>.local` as well, so a
renamed camera stays reachable under both.

### JPEG and MJPEG

`jpeg.size` and `jpeg.qfactor` apply to the MJPEG stream on `/mjpeg` **and** to
still snapshots on `/image.jpg` alike; `jpeg.fps` is the MJPEG stream only,
since a snapshot is taken when it is asked for. Leaving `jpeg.size` unset
follows the `video0` resolution, except on a camera in the
[memory-saving mode](memory-tuning.md#memory-saving-main-stream), where
snapshots and MJPEG come at the sub stream's size whatever `jpeg.size` asks.

`jpeg.enabled` governs JPEG service as a whole, not just the stream. Where a
frame is reserved for the snapshot channel, turning it off frees it — the single
biggest memory saving on a small board. Current HiSilicon and Goke builds,
other than hi3516cv100 and the hi3516cv6xx family, reserve none, so there it
saves nothing. Either way `/image.jpg` then answers **503**, `/mjpeg`
answers "MJPEG is unavailable", and the JPEG track is dropped from the RTSP
description. ONVIF snapshot URIs and the web interface preview both fetch
`/image.jpg`, so they stop working too. See
[Memory tuning](memory-tuning.md#jpegenabled--snapshots-and-the-mjpeg-stream)
for what it frees.

`jpeg.enabled` is not the only reason for that `503`. A camera running with
`isp.suspendWhenIdle` answers the same status while its sensor is asleep, with
a different message and a different remedy — enable a video stream. See
[Stopping the sensor and ISP when nothing is watching](#stopping-the-sensor-and-isp-when-nothing-is-watching).

Turning on `jpeg.rtsp` publishes the same MJPEG as an RTSP stream. RFC 2435
caps that at 2040 px per axis, so a larger `jpeg.size` is reduced to 1280x720
with a warning in the log.

On **Ultimate**, `jpeg.toProgressive` changes how `/image.jpg` is written. A
normal JPEG arrives one sharp band at a time, so on a slow link you watch it
fill in from the top; a progressive one arrives as the whole picture, coarse at
first and sharpening as the rest turns up. It is the same image either way — the
same pixels, about 5% fewer bytes.

It is off by default because the camera pays for it in CPU on every snapshot,
and that only buys anything on a link slow enough for the wait to be noticeable
— which is the case it was added for. Asking for a `crop` at the same time costs
far less than converting the whole frame, and sends far less over the link.

###  ROI

Motion detection can be restricted to one or more regions of interest:

`motionDetect.roi: 1854x1304x216x606,1586x1540x482x622`

Only movement inside a listed region raises an event. With no `roi` set the
whole frame is watched.

Coordinate format is the same as in `osd.privacyMasks` and `video0.crop`: x,y
of the top left point, then width and height in pixels.

### How to convert YUV image to a more common image format

Use `convert` command from ImageMagick software. Run it like this:
```
convert -verbose -sampling-factor 4:2:0 -size 1920x1080 -depth 8 image.yuv image.png
```
where `1920x1080` is the picture resolution of video0, and `.png` is the target
image format. On a camera in the
[memory-saving mode](memory-tuning.md#memory-saving-main-stream),
`/image.yuv420` returns the sub stream's frame, so use `video1`'s size there.

### Raw sensor data, as Adobe DNG

`/image.dng` hands over what the sensor actually measured, before any of the
processing that turns it into a picture — no white balance, no demosaicing, no
noise reduction, no sharpening. It is a [raw image][raw] in [Adobe DNG][dng]
format, so ordinary raw software opens it: RawTherapee, darktable, `dcraw`,
Adobe's own tools, or `rawpy` if you would rather script it.

```
curl -u viewer:PASSWORD -o shot.dng http://192.168.1.10/image.dng
```

`/image*` is one of the paths a media-only account may use, so give this a
`viewer` rather than `root` — see [User levels in the
system](#user-levels-in-the-system). Over plain `http` the password crosses the
network in the clear either way, and a media account is the one you can afford
to spend that way.

This is a **HiSilicon, Goke, SigmaStar and Ingenic T31/T23** feature —
SigmaStar and the two Ingenic chips on builds from **2026-09-26**. Cameras on
other SoC families do not serve it, and neither do the oldest HiSilicon parts or
the other Ingenic chips (T20, T21, T30, T40, T41). It is not tied to a build
flavour — Lite, Ultimate and FPV all serve it wherever the hardware does.
SigmaStar and Ingenic differ from the other two in ways worth knowing before you
rely on them — SigmaStar and the T23 start out switched off; see
[On SigmaStar](#on-sigmastar) and [On Ingenic T31 and T23](#on-ingenic-t31-and-t23).

Rather than match your camera against a model list, ask it. A build that does
not have the endpoint answers **404**, the same as any path it does not serve:

```
curl -u viewer:PASSWORD -o /dev/null -w '%{http_code}\n' http://192.168.1.10/image.dng
```

`404` means this firmware has no raw endpoint at all — on a SigmaStar, T31 or
T23 camera that can simply mean firmware older than 2026-09-26, which an upgrade
fixes. `501` means it has one and
`isp.rawMode` is `none` — which on a SigmaStar camera is simply how it ships. `503` means a capture is already running and this one
was refused — wait for the first to finish and ask again. `400` means the query
was rejected, which on this endpoint means a malformed or empty
[`crop`, or `frames` above 1 without one](#asking-for-less-than-the-whole-frame); the
body says which. `200` means you already have the file.

**On HiSilicon, Goke and the T31 it is on by default.** On SigmaStar and the
T23 it is off. `isp.rawMode` is `slow`
unless you changed it, so a camera that has never been configured for this still
answers. There the default is `none`, and the endpoint answers **501**
until you set `slow`; the change takes effect on the next request, with no
restart. `/image.yuv420`
is the other endpoint people find while looking for raw data, and it is a
different thing: that one is the processed picture, after the pipeline has
finished with it, just not yet compressed.

| `isp.rawMode` | what it does |
|---|---|
| `slow` | Default on HiSilicon, Goke and the T31. The raw path is set up when a snapshot is asked for, so switching to it from `none` takes effect on the very next request, with no restart. On HiSilicon and Goke the frame of video memory a snapshot lands in is still set aside when the streamer starts. |
| `fast` | The raw path is kept ready rather than set up for each snapshot. The memory that reserves is claimed when the streamer starts, so switching to `fast` on a running camera does not reserve it until the next restart. On SigmaStar and Ingenic it behaves exactly as `slow`. |
| `none` | Off, and the default on SigmaStar and the T23. `/image.dng` answers **501**. On HiSilicon and Goke the frame of video memory `slow` set aside goes back to the rest of the pipeline at the next restart of the streamer, not at once. |

That reserved frame is real and it is large: on a Hi3516AV300 with a 4K IMX415,
the video memory pools show one 12.4 MB block held for raw under `slow`, and
after switching to `none` and restarting, the same 12.4 MB is back in the
general pool as one more buffer. On a camera that never takes raw frames,
`none` is memory handed back.

On a 5 MP IMX335 attached to a Goke GK7205V300, three snapshots per mode over
the loopback interface on a 2026-09-17 build: `slow` took 0.241 to 0.264 s,
`fast` 0.228 to 0.241 s, for a 7.2 MB file. That difference is inside the noise
of moving it, so on this hardware `fast` bought nothing worth the permanently
reserved frame. Measure before assuming otherwise on yours — [Memory
tuning](memory-tuning.md) explains what that frame competes with.

#### Asking for less than the whole frame

Two query parameters, on builds from **2026-09-17**, and between them they are
the answer to most of the memory and speed trouble below. An older build ignores
them and sends the whole frame, so check what arrived rather than assuming.

```
curl -u viewer:PASSWORD -o roi.dng "http://192.168.1.10/image.dng?crop=0x0x640x480"
curl -u viewer:PASSWORD -o avg.dng "http://192.168.1.10/image.dng?crop=800x600x1024x768&frames=4"
```

- **`crop=LEFTxTOPxWIDTHxHEIGHT`** cuts a rectangle out of the sensor frame.
  The camera snaps it outward to keep the colour filter in phase — cutting at an
  odd column would silently change every pixel's colour — so you may get back a
  slightly larger rectangle, at a slightly different origin, than you asked for.
  The rule is below.
- **`frames=N`**, 1 to 16, averages that many consecutive sensor frames into one
  file, on HiSilicon and Goke. SigmaStar and Ingenic cannot capture consecutive
  raw frames, so there it sends one frame and says `X-Frames-Averaged: 1`. Noise falls as the square root of the count, which is worth having when you
  are measuring a dark scene. It **needs a crop** once N is above 1: averaging
  whole frames does not fit in memory, and the camera refuses with **400** and
  says so rather than failing in some more interesting way.

**`X-Frames-Averaged` can come back lower than you asked for**, and it is not an
error: a frame whose geometry does not match the first is left out rather than
averaged into it — a reload can move it — so a burst of sixteen may honestly
report fourteen. The result is a smaller stack, not a broken one. A build too
old for the parameter reports **1**, because it sent one ordinary frame and
ignored the rest of the request. Read the header rather than assuming the count:
both cases answer 200 with a perfectly good file.

The reply gives the size you actually got, the count it averaged, and — on
builds from **2026-09-22** — where the rectangle actually landed, spelled the
same way as the `crop` you sent:

```
X-Frame-Width: 640
X-Frame-Height: 480
X-Frames-Averaged: 1
X-Crop-Applied: 0x0x640x480
```

Read `X-Crop-Applied` rather than assuming the rectangle is where you put it. An
older build does not send it; there, work out where the crop landed from the
rule, which is fixed and depends only on the bit depth:

| `BitsPerSample` | rectangle snaps to a multiple of |
|---|---|
| 10 | 4 |
| 12 | 2 |
| 14 | 4 |

The near edges round **down** to that multiple and the far edges round **up**,
so the rectangle only ever grows, and it is then clipped to the picture. The
origin you get is therefore `left - (left % N)`, and likewise for `top`.

Verified on a 12-bit camera, where N is 2: asking for `crop=101x101x641x481`
returned `642x482`, and locating that image inside a full frame of the same
scene put it at 100,100 — both edges moved outward by one, exactly as the rule
says. Ask for an already-aligned rectangle and nothing moves at all, which is
the simplest way to avoid the arithmetic.

Measured on the 5 MP camera above, a 2026-09-17 build:

| request | file | on the camera | over a LAN |
| --- | ---: | ---: | ---: |
| whole frame | 7 558 767 B | 0.25 s | 1.11 s |
| `crop=0x0x640x480` | 461 295 B | **0.03 s** | **0.37 s** |
| `crop=800x600x1024x768&frames=4` | 1 180 143 B | 0.37 s | 0.73 s |

If you are sampling a fixed region on a timer — a sky patch, a test target, one
corner of a scene — the crop is the difference between an endpoint you have to
be careful with and one you can simply use.

#### On a board with little RAM, read this before you ask for one

A raw frame is not a thumbnail. The uncompressed file is the whole sensor
readout, and the camera needs that much memory *while it is serving the
request*. Ask for two at the same time and it needs it twice over.

How much depends on the frame and on the build. The rise tracks the size of the
frame being served, so a camera in a larger sensor mode costs more than the
figures below: the same 5 MP camera in a 2592x1944 12-bit mode, whose frame is
7.2 MB rather than 4.9 MB, was measured at 7 388 kB. Watching the streamer's
resident memory across one capture:

| build date from `majestic -v` | peak memory rise |
|---|---|
| 2026-09-15 and earlier | about 9 MB |
| after 2026-09-15 | about 4.8 MB |

Check yours with `majestic -v` — the date is the third field. If you are unsure,
budget the larger figure.

That is fine on a 128 MB board and fatal on a small one. Measured on a
Hi3518EV200 with 27 MB of RAM and roughly 10 MB free: several overlapping
requests for `/image.dng` and the kernel killed the streamer outright —

```
Out of memory: Kill process 987 (majestic) score 202
```

The camera then stayed down. The restart got as far as loading the sensor
driver and stopped there, because the process the kernel killed never released
the video hardware, and it took a reboot to clear. Nothing in the request
looked unusual; there were simply more of them in flight than the board had
memory for.

So on anything memory-constrained:

- **Take one at a time.** Wait for each capture to finish before asking for the
  next. Builds after 2026-09-15 refuse an overlapping request with **503** when
  `isp.rawMode` is `slow`, rather than attempting it. Earlier ones attempt it,
  which is where the kill above came from.
- **Do not point a monitoring script at the whole frame.** It is a diagnostic
  endpoint, not a stream, and anything that polls it on a timer will eventually
  overlap with itself. If you do need it on a timer, ask for a
  [crop](#asking-for-less-than-the-whole-frame): a 640x480 region is a
  sixteenth of the memory. Measured on the camera below, peak resident memory
  across a capture rose 7 388 kB for the whole frame and 456 kB for that crop.
- **Set `isp.rawMode` to `none`** when you are not using it, and turn it back
  on for the session you need it in. With `slow` the working memory is only
  paid per request, but the frame of video memory it lands in is set aside from
  the moment the streamer starts, on HiSilicon and Goke — `none` hands that back
  at the next restart.
- **Do not race the transfer.** What is left of the time is now almost all
  network: a 7.2 MB frame that takes 0.25 s on the camera itself takes about
  1.1 s over a LAN, and browsers have been measured at 4.5 to 5.7 s and once,
  on a loaded camera, 142 s. A client that gives up and retries while the first
  request is still running is how you arrive at the paragraph above. (Builds
  before 2026-09-17 spent about a second longer per capture inside the camera,
  before a single byte left it.)
- **A download that stalls will be cut off.** On builds after 2026-09-15, a raw
  transfer that makes no progress for 15 seconds is closed; the camera will not
  hold a frame's worth of memory indefinitely for a reader that has stopped. A
  transfer that is slow but still moving is not cut. A short `.dng` on a
  congested link is that, not corruption — check the size against
  `Content-Length`, then retry on a better connection, or fetch it on the
  camera itself over the loopback interface, where the same frame takes about a
  quarter of a second.

If the streamer disappears while you are working with raw frames, this is the
first thing to check: `logread | grep -i 'out of memory'`.

#### What you get

The file is uncompressed, so its size is a straight function of the frame: the
same camera produced 2592x1520 at 10 bits per pixel, which is 4 924 800 bytes of
sensor data plus a small header.

Those dimensions are the frame **the sensor is configured to deliver**. They are
not `video0.size`, and not the sensor's full array either — the camera above was
streaming 1920x1080 from a sensor whose full frame is 2592x1944, and the DNG came
out 2592x1520, the mode actually in use. Bit depth follows the sensor in the same
way, commonly 10 or 12.

#### How good the colour is depends on your firmware

This part of the page used to say the colour data were placeholders. On current
firmware they are not, and it is worth checking what your camera actually
writes before you assume either way.

A recent build fills in what it genuinely knows: the black level the sensor is
running at, the white balance the camera's own AWB had settled on, and a model
field naming the sensor rather than just the chip vendor. A 5 MP IMX335 on a
Goke GK7205V300 produced a black level of 50, a white balance of
0.898 : 1.000 : 0.286 and `HiSilicon imx335` — all real values, none of them
placeholders.

Older builds wrote one colour matrix regardless of which sensor was fitted, a
white balance of 1:1:1 and a black level of zero. If that is what you have, a
raw converter has nothing real to work from and the first render will show a
colour cast and milky blacks.

The geometry and the [CFA][cfa] pattern have always been right, and the file
loads without complaint on any firmware. If the colour looks wrong, shoot a grey
card and set the white balance from it, or build a camera profile for your
sensor.

#### 12-bit sensors: check your build date before you trust the numbers

This one is easy to miss because the file opens perfectly and the picture looks
normal. On builds **before 2026-09-17**, a camera whose sensor delivers **12-bit**
raw wrote every second pixel four bits short: the even-numbered pixel of each
pair came back rounded down to a multiple of 16, while the odd one was intact.

It shows up as a faint one-column-in-two pattern worth about a quarter of a
percent — small enough to pass for sensor noise, large enough to matter if you
are measuring. Anything derived from those files carries it: means, noise
figures, flat fields, defective-pixel counts, stacked frames.

Check which kind of camera you have:

```
exiftool -BitsPerSample shot.dng
```

**10-bit sensors were never affected**, so if that says 10 there is nothing to
redo. If it says 12 and the file came off a build older than 2026-09-17, take it
again on current firmware before drawing conclusions from it. On a fixed build
both column parities agree; you can confirm it on your own file by comparing the
mean of the even columns against the odd ones within one colour of the mosaic.

One thing no firmware can give you: a raw frame carries the scene as the sensor
saw it, so if the camera's own white balance was wrong when you took it, the
`AsShotNeutral` it records will be wrong in the same way. That is not a defect
in the file — it is what a raw frame is for.

So this is the endpoint for measurement, sensor evaluation, calibration work and
astrophotography-style stacking — anywhere you want the numbers rather than a
pretty picture. For a picture, `/image.jpg` has had the camera's own tuning
applied and will look far better with no work at all.

To look at one without leaving the browser, the web interface has a
[raw editor](raw-editor.md) under **Camera → Raw**: it develops the frame on
your own machine, measures the sensor, calibrates the camera's colour from a
chart, and — on a camera whose owner has
[opted in](raw-editor.md#plates) — reads number plates out of the frame and
says what is stopping the ones it cannot.

#### On SigmaStar

Builds from **2026-09-26** serve `/image.dng` on SigmaStar as well, and the file
is the same kind of DNG. It was checked on five cameras — an SSC30KQ and an
SSC377D with an IMX335, an SSC337 with an SC2336P, and an SSC325 and an SSC325DE
with an SC2239 — by developing each frame next to the camera's own JPEG of the
same scene. The differences from HiSilicon and Goke:

**It ships switched off.** `isp.rawMode` defaults to `none`, so the endpoint
answers **501** until you set it to `slow` (`fast` means the same thing here).
The reason is what a capture can do to the video. Measured by recording the
RTSP stream's timestamps while taking raw frames:

| camera | raw frames taken | the video meanwhile | the same video, no raw frames |
|---|---|---|---|
| SSC30KQ, freshly booted | 600, one a second | three gaps of 100 ms | no gap |
| SSC377D | 600, one a second | four stalls of 0.24–0.6 s in ten minutes | no stall in ten minutes |
| SSC325, SSC325DE, SSC337 | 150 each | no gap | — |
| SSC30KQ, after 18 hours of uptime or with its memory filling up | a few, or hundreds back to back | the whole video stopped for about 10 s, several times | no gap |

The last row is the reason. The video came back by itself each time, and
nothing was written to any log. On a freshly booted camera it was never seen
in more than three thousand captures, so an occasional frame is unlikely to meet it,
but a camera whose owner never asked for raw frames should not carry the risk.
Turn it on for the session you need it in.

**The frame is the size the camera's image processor receives**: 2560x1920 on
the SSC30KQ, 2592x1944 on the SSC377D, 1920x1080 on the others. Bit depth follows the sensor — 10 bits on
four of the five, 12 on the SSC325DE.

**Memory is taken per request and given back.** Nothing is set aside while the
streamer runs; a capture borrows two bytes a pixel of video memory for as long
as it takes — 4 MB for 1080p, 10 MB for 5 MP — and returns it. The same
one-at-a-time rule and the same **503** apply.

**`frames=N` is not averaged.** Each raw frame is a separate capture, about
three sensor frames after the one before, and averaging those would smear
anything that moved while calling it a quieter picture. The reply carries one
frame and `X-Frames-Averaged: 1`; to average, take several and align them
yourself.

**Black level is written where it could be verified.** On the SSC30KQ,
SSC377D and SSC337 the file carries the sensor's real black level, 48, 50 and 60
at 10 bits, each matching the darkest pixels of a frame. On the SSC325 and
SSC325DE the camera's own tuning states a black level well above the darkest
pixels the sensor actually delivers, so the file carries none rather than a
wrong one. A converter then leaves the shadows slightly lifted; set the black
point by hand, or with **Black** in the [raw editor](raw-editor.md), if it
matters.

**The colour matrix is always the generic one**, unless you supply your own in
`isp.dngColorMatrix` — nine numbers, row by row, as DNG defines ColorMatrix1.
Some HiSilicon parts write the sensor's own calibration instead. White balance,
exposure time and ISO are the camera's real values at the moment of capture,
and ISO includes the camera's digital gain as it does elsewhere. With the
white balance applied, the colour channels of the IMX335 frames came out
neutral to within 6%.

**Mirror and flip keep the colours right.** On the SSC325DE, frames taken with
`image.mirror` and then `image.flip` switched on matched the original
mirrored and turned over, and every colour of the mosaic kept its place.

#### On Ingenic T31 and T23

Builds from **2026-09-26** serve `/image.dng` on the Ingenic T31 and T23. It was
checked on a T31 with an SC2332 sensor at 1920x1080, 15 frames a second, and on
two T23s, one with an SC1346 at 1280x720 and 7.5 frames a second and one with an
SC1A4T at 1280x720 and 15 — developing the frames next to each camera's own JPEG
of the same scene. The other Ingenic chips answer **404**: the T21 has the same
raw capture in its hardware but refuses it unless its main stream is given an
extra frame of memory, which the camera does not spend on it; T20, T30, T40 and
T41 have not been measured.

**On the T31 it is on by default**, as on HiSilicon, because taking a frame leaves
the video alone. Recording the RTSP stream's timestamps showed no gap longer than
one frame through 200 raw frames taken back to back (twice), 60 taken a second
apart, and 100 through the endpoint itself — the same as with none taken. Each
frame takes about a tenth of a second and each is a new one.

**On the T23 it is off by default.** On the SC1A4T camera, the first raw frame
taken after the streamer started froze the video for 2.6 s, both times it was
tried; later frames cost at most a single dropped frame, and the SC1346 camera
showed no gap at all through 100 back to back. Set `isp.rawMode` to `slow` if
you want raw frames and can accept that. The change takes effect on the next
request, without restarting anything.

**The frame is the sensor's own**: 1920x1080 at 10 bits on the SC2332, 1280x720
at 10 bits on both T23 sensors. While a request is served, the camera holds two
bytes a pixel of it in memory — 4 MB for 1080p, 1.8 MB for 720p — and lets it go
when the request ends.

**The metadata is the camera's real state**: the colour mosaic, the white balance
in force, the exposure time and the gain as ISO. On the T31 the black level is
written too (65 at 10 bits, against a darkest pixel of 67), and with it the
colour planes of a frame came out neutral to within 1.5%. The T23 does not
report its black level, so its files carry none, and a converter leaves the
shadows slightly lifted.

**`frames=N` is not averaged**, for the same reason as on SigmaStar: each raw
frame is a separate capture, so consecutive frames cannot be promised. The reply
carries one frame and `X-Frames-Averaged: 1`.

**Mirror and flip are written into the file.** These cameras turn their picture
after the raw frame is taken, so the pixels always keep the sensor's own
orientation and the DNG's Orientation tag says how to turn them: 1 with neither
`image.mirror` nor `image.flip` on, 2 with mirror only, 4 with flip only, and 3
with both. A raw converter applies the tag, so the developed frame matches the
camera's picture; software that reads the pixels itself has to apply it too.
Checked on the T31 with flip on (4) and off (1); mirror follows the same rule.
Without the tag, a camera with `image.flip` on gave a raw frame that developed
upside down.

From the same builds, the newer HiSilicon and Goke chips (Hi3516EV200/EV300,
Hi3516CV500/AV300 and the GK7205 family onwards) write the tag too, for a sensor
that cannot mirror itself and leaves the turning to the camera's image
processing. That case follows from how those cameras turn the picture; it has
not been checked on such a sensor. A sensor that does mirror itself delivers the
raw frame the right way round and the tag stays 1 — checked on a Hi3516AV300
with an IMX415 and `image.flip` on, where the developed frame matched the
camera's picture. SigmaStar mirrors in the sensor too (checked on an SSC325DE),
so its tag is always 1. Older HiSilicon chips keep writing 1 as before.

### How to play audio stream

Use [ffplay][ffplay] utility from [ffmpeg][ffmpeg] package.
```
ffplay -ar 48000 -ac 1 -f s16le http://192.168.1.10/audio.pcm
ffplay -ar 8000 -ac 1 -f alaw http://192.168.1.10/audio.alaw
ffplay -ar 8000 -ac 1 -f mulaw http://192.168.1.10/audio.ulaw
ffplay -ar 8000 -ac 1 -f alaw http://192.168.1.10/audio.g711a
```

`-ar` has to match what the endpoint emits. `/audio.pcm` follows
`audio.srate` — 48000 above is only an example, use whatever the camera is set
to. The G.711 endpoints are always 8 kHz: that is the rate the codec is defined
at, and the encoder resamples to it from whatever the microphone captures.
Builds before 2026-09 passed the capture rate through unchanged, so on those
`-ar` had to match `audio.srate` here too.

There are also `/audio.opus` and `/audio.m4a` (AAC), which ffplay reads without
being told the rate, and `/audio.mp3` in Ultimate builds. `/audio.html` is a
small player page for them. All of them answer `501` while `audio.enabled` is
off.

Which codec, sampling rate and bitrate to choose, and what each costs, is in
[Audio encoding in Majestic](majestic-audio.md).

### Enabling the speaker

Audio output needs both switches, not just the second one — the speaker is
brought up as part of the audio block, so `enabled: false` leaves it off no
matter what `outputEnabled` says:

```
audio:
  enabled: true
  outputEnabled: true
  outputVolume: 80
  srate: 8000
```

Many boards gate the amplifier behind a GPIO. Set `audio.speakerPin` (and
`audio.speakerPinInvert` if it is active-low), otherwise the logs look clean and
nothing comes out.

Where that pin is set, the amplifier is powered only while there is something to
play, and drops again `audio.speakerPinHoldMs` after the last sound (default
2000). An amplifier left powered draws current and passes its own hiss to the
speaker continuously, which is audible in a quiet room. Set it to `0` to keep
the amplifier powered for as long as audio output is enabled, which is what
cameras did before this setting existed — worth doing if your hardware pops on
the transition, or if something other than Majestic drives the speaker.

Expect roughly the first tenth of a second of sound after a silence to be lost
while the amplifier comes up; the exact figure is a property of the board.

Speaker output is available on HiSilicon/Goke, Ingenic, SigmaStar, Allwinner,
Rockchip, Xiongmai, Novatek, Fullhan V200, GrainMedia, Anyka and XMedia.
`audio.srate` is shared by input and output; there is no separate output rate.

On HiSilicon/Goke, Ingenic, Anyka, Fullhan, GrainMedia, Novatek and XMedia,
`audio.volume` and `audio.outputVolume` take effect as soon as they are saved,
without restarting the video pipeline — so you can find a level by ear without
interrupting anyone watching the stream. Axera applies `audio.volume` live, and
Xiongmai `audio.outputVolume`. On the other SoCs a volume change still rebuilds
the pipeline, which drops every stream for a moment.

To find one without walking over to the camera, the web interface has a
[soundcheck](audio-soundcheck.md) under **Camera → Settings**, in the **Audio**
section: it plays a test sound through the speaker, measures what the microphone
sends back, and settles on a level from the difference. It needs a camera that
applies a level live, which is the same list.

### How to create an audio file to play on camera's speaker over network

Using [sox][sox] program convert any source audio file to raw [PCM][pcm]:
```
sox speech.mp3 -t raw -r 8000 -e signed -b 16 -c 1 test.pcm
```

Or with [ffmpeg][ffmpeg]:
```
ffmpeg -i speech.mp3 -ac 1 -ar 8000 -f s16le -acodec pcm_s16le test.pcm
```

The camera decides what you sent from the `Content-Type` header, so the
conversion above is only one of the options:

| `Content-Type` | what the camera does |
| --- | --- |
| absent, or `application/octet-stream` | raw s16le mono at `audio.srate` |
| `application/octet-stream;rate=44100` | raw s16le, resampled for you |
| `audio/L16;rate=44100;channels=2` | the same, and stereo is mixed down |
| `audio/ogg` | an Opus file, decoded on the camera |

The type chooses the container; `rate` and `channels` are read from the
parameters whatever the type is. Sending no header means exactly what it always
did, so existing scripts keep working untouched.

Two consequences worth knowing. **The rate no longer has to match
`audio.srate`** — declare what you are sending and the camera resamples it. If
you declare nothing and the rates differ, playback still comes out at the wrong
pitch and speed, so declare it. And **an audio type the camera cannot decode is
refused** with `501` rather than played as noise: MP3, AAC, FLAC and `audio/wav`
all land there, as does `audio/basic`, which is mu-law rather than PCM. A `.wav`
sent as raw bytes still clicks at the start, because its header is played as
samples.

`audio.codec` applies only to the audio the camera sends out and has no effect
here.

### How to play audio file on camera's speaker over network

```
curl -u root:YOUR_PASSWORD --data-binary @test.pcm http://192.168.1.10/play_audio
```

An Opus file needs no conversion at all — the camera has the decoder:

```
curl -u root:YOUR_PASSWORD -H 'Content-Type: audio/ogg' \
     --data-binary @music.opus http://192.168.1.10/play_audio
```

Either way this is a one-shot clip player: a new upload cancels the clip
currently playing. For a live conversation use two-way audio below.

The clip is played as it arrives rather than held in memory, so its length is
not limited by the camera's RAM — the upload simply takes about as long as the
audio does, because the camera accepts it no faster than the speaker can play
it. That also means a stalled upload holds the speaker until it finishes or the
camera gives up on it.

Streaming a source that is not a file works the same way, with `-T -`:

```
ffmpeg -i https://example.org/stream.mp3 -f s16le -ac 1 -ar 44100 - | \
  curl -u root:YOUR_PASSWORD -X POST -T - \
       -H 'Content-Type: application/octet-stream;rate=44100' \
       http://192.168.1.10/play_audio
```

### Microphone processing (VQE)

*Only on some SoCs.* HiSilicon and Goke parts carry a voice quality
enhancement block on the audio input channel — noise reduction (ANR),
automatic gain control (AGC) and a high-pass filter — and Majestic can switch
it on in Ultimate builds. Anyka AK3918EV200/EV300 and Ingenic cameras have no
such block, and there Majestic does the same three stages itself, in every build,
Lite included. Novatek NT9856x has its own set of keys,
[described below](#novatek-nt9856x). On the others the switch is the same:

```
audio:
  enabled: true
  vqe: true
```

It sits on the **capture** channel, upstream of every encoder, so one setting
reaches RTSP, SIP calls, WebRTC, the `/audio.*` endpoints and MP4 recordings
alike. There is nothing per-protocol to configure and nothing that can
disagree.

Off by default: it changes how every stream from the camera sounds, and an
upgrade should not move that under a camera someone has already tuned by ear.
On HiSilicon and Goke the shipped values are the ones a vendor firmware uses on
this class of SoC, so turning it on lands somewhere known to work.

On HiSilicon and Goke, which stages you get depends on `audio.srate`, because
the SoC has two engines and they are not interchangeable:

| `audio.srate` | engine | ANR | AGC | high-pass |
|---|---|:---:|:---:|:---:|
| 8000, 16000 | talk | ✅ | ✅ | 80 / 120 / 150 Hz |
| 48000 | record | — | ✅ | 80 Hz only |
| 32000 | *neither* | — | — | — |

At 32 kHz there is no engine at all; majestic logs that and carries on rather
than pretending. The tuning keys are listed in
[Majestic example config](majestic-config.md).

On Anyka the stages are Majestic's own and work at any sample rate: a
high-pass that also removes the microphone's DC offset, a noise reduction that
lowers the hiss between words rather than the noise under them, and an AGC.
There is no echo cancellation.

#### Ingenic

*Needs a build newer than 28 December 2026.* The work is done by
[OpenVQE](https://github.com/OpenIPC/openvqe), at every `audio.srate`:

| Key | Default | What it does |
|---|---|---|
| `audio.hpf` | on | Cuts rumble below `audio.hpfFreq`, 80 Hz |
| `audio.anr` | on | Lowers steady noise by up to `audio.anrIntensity` dB, 20 by default, and takes out clicks that keep coming back |
| `audio.agc` | **off** | Brings speech to `audio.agcTargetLevel`, by up to `audio.agcMaxGain` dB |

**Clicks.** On some boards the camera's own video leaks into the microphone and is
heard as a rattle, about twice for every frame. `anr` finds such clicks by
themselves, at any frame rate. Measured on two T31 cameras in quiet rooms:

| | `audio.vqe` off | on |
|---|---|---|
| 16000 Hz, clicks | 30 a second | 3 a second |
| 48000 Hz, clicks | 40 a second | none in 28 seconds |

Next to a running 3D printer about 10 a second were left on the first camera,
because loud noise hides the smaller ones. Clicks that ring for long are only
partly removed.

**Automatic gain is off** because it takes a machine that runs all the time for
speech: the same printer was turned up by the full 20 dB in about three minutes.
Turn it on where people talk. A quiet room is not turned up.

Sound arrives about 20 ms later, and picture and sound stay in step. On the first
camera, at 16000, all of Majestic went from 13% to 17% of the CPU; 48000 costs
more. There is no echo cancellation, and `anrNoiseThreshold` and `agcNoiseFloor` do not apply.

#### Novatek NT9856x

There is no `audio.vqe` here. Each stage has its own switch and works on its own:

| Key | Default | What it does |
|---|---|---|
| `audio.hpf` | on | Cuts rumble and wind below `audio.hpfFreq`, 80 Hz |
| `audio.alc` | on | Raises the microphone when it is quiet, and its hiss with it |
| `audio.anr` | off | Lowers steady noise and hiss by `audio.anrLevel` dB |
| `audio.aec` | off | Removes the speaker's own sound from the microphone, for two-way talk |

`audio.aec` needs the speaker on (`audio.outputEnabled`) and turns `audio.alc`
off. If noise reduction or echo cancellation does nothing, the firmware image may
lack its kernel module; the log says so, and sound goes on without it. The rest
of the keys are in [Majestic example config](majestic-config.md).

#### Which cameras actually have it

| chip | build | VQE |
|---|---|:---:|
| Hi3516EV200 | Ultimate | ✅ |
| GK7205V200 | Ultimate | ✅ |
| Hi3516CV500 / AV300 / DV300 | Ultimate (the only build) | ✅ |
| Anyka AK3918EV200 / EV300 | Lite and Ultimate | ✅ (Majestic's own stages) |
| Ingenic | Lite | ✅ ([OpenVQE](#ingenic)) |
| Novatek NT9856x | Lite and Ultimate | ✅ ([its own keys](#novatek-nt9856x), no `audio.vqe`) |
| GK7205V500 | Ultimate | — |
| Hi3516CV200 | Ultimate | — |
| Hi3516CV300 | Ultimate | — |

The older HiSilicon parts drive their engine differently and are not wired up.
If your camera is not on the ✅ list the keys simply will not exist, and
`curl http://localhost/api/v1/config.json` will not list them.

#### If the keys are there but nothing changes

On HiSilicon and Goke the processing stages are separate libraries that ship
with the firmware image, and images built before this feature existed do not
carry them. Then the log says the VQE engine could not be started and that
audio continues unprocessed. Audio keeps flowing normally; only the processing
is missing. The fix is a firmware image that installs those libraries —
update the firmware, don't change majestic.

### Who may call the camera

The SIP client answers calls as well as placing them, which makes the camera
reachable from anywhere that can send it a UDP packet. Since the 2026-09
builds it decides who is allowed to do that.

**A camera that registers needs no configuration for this.** It trusts the
registrar it was pointed at — the PBX in `sip.server` — and refuses everyone
else. That is the setup the [doorbell guide](howto-doorbell-from-camera.md)
describes, and nothing in it changes.

Deployments with no registrar to trust say who may call, in one of two ways:

```
sip:
  # either: name the addresses, and they call without a password
  allowedPeers: "192.168.1.50, 192.168.9.0/24"

  # or: ask everyone for one
  authInbound: true
  inboundPassword: "something-long"     # falls back to sip.password
```

`allowedPeers` takes dotted-quad addresses and CIDR ranges, separated by
commas or spaces. `authInbound` challenges with SIP Digest, which every
softphone and PBX can answer; `inboundUser` and `inboundPassword` fall back to
`sip.username` and `sip.password`, so a doorbell that already has a PBX login
does not need a second one invented for it.

The two combine: an address in `allowedPeers` is never asked for a password,
everybody else is asked if `authInbound` is on and refused with `403` if not.
Liveness probes (`OPTIONS`) are always answered, because a PBX that cannot
qualify the camera marks it unreachable and quietly stops routing calls to it.

`system.unsafe` switches this off along with everything else.

#### If the camera stops answering after an upgrade

One deployment changes behaviour: `doRegister: false` with callers that used
to be accepted because nothing was checking. Those need one of the two keys
above. The camera says so at start-up, and this is the line to grep for:

```
sip uac: nothing may call this camera — it does not register, sip.allowedPeers
is empty and sip.authInbound is off, so every inbound call will be refused. Set
sip.allowedPeers to the caller's address, or sip.authInbound to ask it for a
password
```

Refusals name the caller too, so `sip uac: refused a call from` tells you which
address to add. Both keys are picked up by `killall -HUP majestic`.

To go back to answering anyone — knowing what that means — set
`allowedPeers: "0.0.0.0/0"`.

#### What this does not protect

SIP Digest is MD5 over UDP with no integrity protection, so it stops somebody
who can reach the port, not somebody who can already read your traffic. Its
real job is making an inbound call from an unknown address *possible at all*
without leaving the camera open to everyone.

Two things do not depend on it, and are worth knowing about because they used
to be missing: a `BYE` must carry the dialog's tags before it ends a call, and
a `CANCEL` must name the transaction it cancels. Previously a Call-ID copied
off the wire was enough to do either.

### Two-way audio (talkback)

#### RTSP back-channel, ONVIF Profile T

The interoperable option, understood by ONVIF NVRs, Blue Iris, go2rtc and
Frigate. Enable the speaker as above, then:

```
rtsp:
  backchannel: true
audio:
  jitterBufferMs: 80     # 0 = passthrough, fine on LAN; 80 helps over Wi-Fi/WAN
```

Restart Majestic. To confirm the camera advertises it:

```
printf 'DESCRIBE rtsp://CAM/stream=0 RTSP/1.0\r\nCSeq: 1\r\nAccept: application/sdp\r\nRequire: www.onvif.org/ver20/backchannel\r\n\r\n' | nc CAM 554
```

The SDP gains a second media section:

```
m=audio 0 RTP/AVP 0
a=rtpmap:0 PCMU/8000
a=sendonly
a=control:audio-backchannel
```

The codec is [G.711][g711] mu-law at 8 kHz, as Profile T requires — the client
transcodes. Transport is RTSP-interleaved over TCP only; a UDP `SETUP` is
answered with 461.

#### WebRTC in the browser

Lite and Ultimate builds both carry WebRTC ([see above](#what-the-flavours-change)).
It used to be Ultimate only, because the implementation was a vendored AWS SDK
too large for the smaller boards; Majestic has its own since, and the SDK is
gone.

For **watching**, there is nothing to set up: the WebUI's `Preview` page uses
WebRTC by default, and so does the live preview beside the image controls in
`Settings`. Both fall back to the older MSE path on a browser or camera where
WebRTC cannot be negotiated, so the picture arrives either way. The `WebRTC`
button on `Preview` shows which one is in use and switches between them.

Watching over WebRTC also lets the camera fit the stream to your connection —
useful on a thin link, and worth knowing about, because the encoder is shared
with everything else reading that channel. The preview watches the substream for
that reason. `videoN.adjustBitrate` turns the adaptation off per channel if the
rate is committed to something else, such as a recorder.

For **talking back**, `Preview` has a **Talk** toggle. Switch it on and the
browser asks for your microphone, then re-offers the session with that audio
added; the toggle reads `Talking` once the camera has taken it. There is no
separate page for this any more — the standalone `/webrtc` diagnostic the
earlier firmware carried is gone, and a camera answers 404 for it.

Talk appears only while `Preview` is actually using WebRTC. On the MSE fallback
there is no peer connection to add a microphone to, so the control reports that
it is unavailable rather than pretending.

Two things have to be true or nothing is heard:

- `audio.outputEnabled` must be on. Without it the camera answers with audio in
  one direction only and says so in its log, and the toggle switches itself
  back off with "the camera is not accepting audio" — it releases the
  microphone rather than sitting there transmitting into nothing.
- Browsers only grant microphone access in a secure context, so over plain HTTP
  the toggle refuses with "a browser only grants microphone access over HTTPS".
  Put the camera behind TLS or a TLS-terminating reverse proxy. This applies to
  the page you have open and to nothing else: it is a rule the browser enforces
  about its own origin, and it has no bearing on the camera's other audio
  paths.

#### SIP

Lite and Ultimate builds include a SIP client. Point the `sip.*` settings at a
PBX and the camera can place a call carrying H.264 video and G.711 audio in both
directions, optionally triggered by a GPIO button (`doorbell.buttonPin`) — the
usual doorbell setup. The same button is reported over ONVIF as
`tns1:Device/Trigger/DigitalInput` (press and release, `LogicalState`), with or
without SIP, so Home Assistant and Scrypted can ring on it.

A call can also be started and ended from a script, without a button:

```
killall -USR2 majestic
```

The first signal originates the call, the next one hangs it up.

#### Caveat

There is no acoustic echo cancellation. Unless speaker and microphone are
physically isolated, the far end hears itself on a full-duplex call. Half-duplex
push-to-talk is unaffected.

[aac]: https://en.wikipedia.org/wiki/Advanced_Audio_Coding
[alaw]: https://en.wikipedia.org/wiki/A-law_algorithm
[cfa]: https://en.wikipedia.org/wiki/Color_filter_array
[dng]: https://en.wikipedia.org/wiki/Digital_Negative
[g711]: https://en.wikipedia.org/wiki/G.711
[heif]: https://en.wikipedia.org/wiki/High_Efficiency_Image_File_Format
[hls]: https://en.wikipedia.org/wiki/HTTP_Live_Streaming
[jpeg]: https://en.wikipedia.org/wiki/JPEG
[mjpeg]: https://en.wikipedia.org/wiki/Motion_JPEG
[mp3]: https://en.wikipedia.org/wiki/MP3
[mp4]: https://en.wikipedia.org/wiki/MPEG-4_Part_14
[opus]: https://en.wikipedia.org/wiki/Opus_(audio_format)
[pcm]: https://en.wikipedia.org/wiki/Pulse-code_modulation
[prog]: https://en.wikipedia.org/wiki/JPEG#JPEG_compression
[raw]: https://en.wikipedia.org/wiki/Raw_image_format
[rtsp]: https://en.wikipedia.org/wiki/RTSP
[ulaw]: https://en.wikipedia.org/wiki/%CE%9C-law_algorithm
[webp]: https://en.wikipedia.org/wiki/WebP
[yuv]: https://en.wikipedia.org/wiki/YUV
[ffplay]: https://ffmpeg.org/ffplay.html
[ffmpeg]: https://ffmpeg.org/
[sox]: https://en.wikipedia.org/wiki/SoX
