# OpenIPC Wiki
[Table of Content](../README.md)

Object detection: people, vehicles and animals
----------------------------------------------

Majestic can tell a person from a moving branch. It reports what it finds as
boxes: live in the browser, over ONVIF, to an API and inside recordings (see
[What the camera detects](analytics-metadata.md)). Everything runs on the
camera. This page says how to turn it on, which cameras can do it, and
[why Ingenic cameras differ](#why-ingenic-is-different).

### Turning it on

In the web interface: **Settings → Events → Object detection**. Or in
`/etc/majestic.yaml`:

```yaml
objectDetect:
  enabled: true
  people: true             # what to report
  vehicles: false          # cars, trucks, buses, motorcycles, bicycles
  animals: false           # cats and dogs
  sensitivity: balanced    # fewerFalseAlarms | balanced | catchEverything
```

It is off by default. The page offers only what the camera can find, so on a
camera that detects people only, vehicles and animals are not there.

Turning it on sends no messages yet: see [Getting a message](#getting-a-message).

To see whether it runs:

```console
$ curl -s -u root:PASSWORD http://CAMERA/api/v1/analytics
```

| `detection` → `state` | meaning |
|---|---|
| `started` | it runs |
| `off` | it is switched off |
| `failed` | it is switched on and cannot run; `reason` says why |
| `unsupported` | this build of Majestic has no object detection |

### Three ways to do it

The settings are the same everywhere. What does the work is not, and it decides
what can be found:

| | neural processor (NPU) | CPU | ARC co-processor |
|---|---|---|---|
| finds | people, vehicles, animals (XM530V200 and XM535D1: people; the XM530V200 more, if you add a model) | people | people |
| looks at | the whole picture | only where something moved | the whole picture |
| someone standing still | found | not found until they move | found |
| costs | little CPU | CPU time while something moves | little CPU |

### Which cameras

The table lists the images that come with a model. "On the CPU" means the
person detector from
[OpenIPC/cpu-models](https://github.com/OpenIPC/cpu-models).

| chip | how | image |
|---|---|---|
| Goke GK7205V500, V510, V530 | NPU | ultimate |
| HiSilicon Hi3516CV610, CV613 | NPU | ultimate |
| SigmaStar SSC338Q, SSC30KD, SSC30KQ, SSC373, SSC375, SSC377D, SSC378DE | NPU | ultimate |
| Rockchip RV1109, RV1126 | NPU | ultimate |
| Novatek NT98566 | NPU | ultimate |
| Axera AX620Q, AX630C | NPU | lite |
| Xiongmai XM530V200, XM535D1 | NPU, people | lite |
| Goke GK7202V300, GK7205V200, GK7205V300 | CPU | ultimate |
| HiSilicon Hi3516AV300, CV300, CV500, DV300, EV200, EV300; Hi3518EV200, EV300 | CPU | ultimate |
| Xiongmai XM530, XM550 | CPU | lite |
| **Ingenic T31N** | CPU | lite and ultimate, from the nightly of 29 December 2026 |
| **Ingenic T31L** | CPU | lite and ultimate, from the first nightly with [OpenIPC/linux#988](https://github.com/OpenIPC/linux/pull/988) |
| Fullhan FH8852V200, FH8856V200, FH8858V200 | ARC, with [the model from your stock firmware](analytics-metadata.md#people-on-fullhan-fh885xv200) | lite |

A model needs memory as well. Hi3516CV610/CV613 boards detect only with more
than 64 MB of RAM. A GK7205V5x0, XM530V200 or XM535D1 can do it with 64 MB, but
not with every video setting; if yours are in the way, `reason` in the API says
so.

### Why Ingenic is different

**On most chips, the chip's name tells you whether the camera can detect
people. On Ingenic it depends on a part of the CPU that not every chip has, and
that older firmware keeps switched off on some.** A T31N and a T31L can both do
it, with the same firmware image; the T31L is slower and needs newer firmware.

There are two reasons.

**1. The T31 has no NPU.** It is often sold as an "AI" chip, and
[Ingenic's page](http://en.ingenic.com.cn/products-detail/id-21.html) speaks of
a "Vector Deep Learning accelerator base on SIMD128". That is not a separate
processor. It is a set of instructions of the CPU itself, which works on 16
bytes at once. Whatever detects people on a T31 takes time from the same single
core that runs the video.

**2. Not every Ingenic chip has those instructions, or may use them.** An ARM
chip such as the Hi3516EV300 or XM550 has a unit of this kind too, called NEON,
and there every program can simply use it. On Ingenic it depends on the chip. The T21 and the
T23N do not have the unit at all. A T31L has it, but Ingenic's own code in the
kernel refuses it to ordinary programs there. OpenIPC has replaced that code
([OpenIPC/linux#988](https://github.com/OpenIPC/linux/pull/988)), so a T31L with
newer firmware can use it like a T31N.
[OpenIMP](https://github.com/opensensor/openimp), an open replacement for
Ingenic's video library, [met the same refusal](https://github.com/opensensor/openimp/blob/1c8d531c35d7130b248bde07a8baa4d562e75da8/src/core/openimp_mxu2.h)
on its own T31L. Without the unit the CPU does the same sums one number at a
time, which is too slow to be useful:

| camera | one look at a piece of the picture |
|---|---|
| T31N, with SIMD128 | 25 ms |
| Hi3516EV300, with NEON | 37 ms |
| T31L, with SIMD128 | 40 ms |
| XM550, with NEON | 84 ms |
| T31N, without SIMD128 | 177 ms |
| T31L, without SIMD128 | 280 ms |

(The XM550 and T31L were streaming at the time; the T31N was measured on its
own.)

Majestic checks for the unit when it starts. If it cannot use it, it does not
start detection, and `detection` in the API says `failed`. On a T31L that means
the firmware is too old: update it. On a chip without the unit nothing helps,
neither an `ultimate` image nor another model file.

#### Which Ingenic chips

"SIMD128" here means that a program on a real camera could use it, on a T31L
with the new kernel. OpenIMP
[checked](https://github.com/opensensor/openimp/blob/1c8d531c35d7130b248bde07a8baa4d562e75da8/src/core/openimp_mxu2.h)
the T10L, T20X, T21, T23, T31L and T31X, and the
[T30X](https://github.com/opensensor/openimp/blob/1c8d531c35d7130b248bde07a8baa4d562e75da8/docs/FEATURE_MATRIX.md);
we checked the T23N, T31L and T31N.

| chip | NPU | SIMD128 | object detection in OpenIPC |
|---|---|---|---|
| T31N | none | yes | people, on the CPU |
| T31X | none | yes | should work like the T31N; nobody has tried it yet |
| other T31 grades (A, AL, LC, ZL, ZC, ZX) | none | not checked | Majestic checks at start and detects people if it may use the unit |
| T31L | none | yes, with newer firmware (see above) | people, on the CPU |
| T10, T20, T30 | none that we know of | yes (T10L, T20X, T30X) | no: Majestic does not offer it on these chips |
| T21 | none that we know of | no | no |
| T23 | [none](https://en.ingenic.com.cn/news-detail/nid-1080.html) | no | no |
| T40 | [yes](https://en.ingenic.com.cn/products-detail/id-20.html), 1 TOPS at int8 | no, a different 512-bit unit | not yet: Majestic does not use this NPU |
| T41 | [yes](http://en.ingenic.com.cn/products-detail/id-19.html), 1.2 TOPS at int8 | no, a different 512-bit unit | not yet: Majestic does not use this NPU |
| T32Pro, T33 | [yes](https://en.ingenic.com.cn/news-detail/nid-1080.html), 1 and 0.5 TOPS at int8 | not checked | no OpenIPC image for these chips |

The camera tells you which one you have:

```console
# ipcinfo -c
t31n
```

#### What to expect on a T31N or T31L

- **People only**, and only where something moves. Someone who stands still is
  not found again until they move. That is a limit of the small model, chosen
  for speed, not of the chip: [Thingino](https://github.com/themactep/thingino-firmware)
  can run Ingenic's own library with a larger model on a T31, which also finds
  bicycles, cars and motorcycles, at
  [about 270 ms for each look at the whole picture](https://github.com/gtxaspec/raptor-docs/blob/f17d486a7cd23db5e7288836f798d503069296ad/28-ivs-detection.md).
- **CPU time while there is movement.** On an owner's T31N with a JXQ03 sensor
  and 64 MB of RAM, Majestic took 43% of the CPU over a minute of somebody
  walking 3 to 5 metres away, and the live video stayed smooth. On our T31L
  with an SC2335 at 1280x720, watching a quiet yard, Majestic took 10% of the
  CPU, against 5.5% with detection off. With the whole picture made to change
  every two seconds the video still kept its 20 frames a second.
- **Turn it off again if you need the memory** for more viewers or a bigger
  stream: these chips have 64 MB for everything. See
  [Memory tuning](memory-tuning.md).

**If you have a T31L**, please tell us how well it finds people, in
[OpenIPC/majestic#540](https://github.com/OpenIPC/majestic/issues/540): nobody
has walked past ours yet. If your T31 is neither an N nor an L, please try it
and tell us what `ipcinfo -c` and `detection` say in
[OpenIPC/majestic#520](https://github.com/OpenIPC/majestic/issues/520).

### Getting a message

**Services → Telegram** and **Services → Ntfy** can send a picture or a clip
when a person or a vehicle is seen, or when someone crosses a line you drew.
This does not need motion detection, so leaves and shadows send nothing.
[Counting people and vehicles](counting.md#a-message-for-every-crossing) has the
switches, and the daily report.

To run something of your own instead, see
[When someone arrives or crosses a line](motion-events.md#when-someone-arrives-or-crosses-a-line).

Recording on motion (`records.mode: motion`) follows motion detection only. A
detected person does not start a recording.

### When it finds too much or too little

- **False alarms:** `sensitivity: fewerFalseAlarms`, or limit it to part of the
  picture with `objectDetect.roi`, which is written like `motionDetect.roi`.
- **People are missed:** `sensitivity: catchEverything`, and expect more false
  alarms. On a camera that detects on its CPU, first check that motion is seen
  there at all.
- **Try the CPU model on your own pictures:** `person-try` in
  [OpenIPC/cpu-models](https://github.com/OpenIPC/cpu-models#trying-it-on-your-own-pictures)
  runs it on a PC.
- **A box is not an alarm.** Things that stand still are shown but send no
  message; see [the format](analytics-metadata.md#the-format).

### See also

- [Counting people and vehicles, and messages about them](counting.md)
- [What the camera detects, and how to read it](analytics-metadata.md)
- [Follow: the head turns after a person](ptz-live.md)
- [The white lamp on a sighting](majestic-streamer.md#the-white-lamp-on-a-sighting)
- [Licence plate reading](majestic-lpr.md)
- [Detection on a server: Frigate](howto-frigate-integration.md), for cameras
  that cannot do it themselves
