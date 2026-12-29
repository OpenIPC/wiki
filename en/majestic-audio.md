# OpenIPC Wiki
[Table of Content](../README.md)

Audio encoding in Majestic: codec, sampling rate and bitrate
------------------------------------------------------------

This page helps you choose how the camera compresses sound, and shows what each
choice costs in bitrate and CPU. For microphone and speaker levels see
[Soundcheck](audio-soundcheck.md).

`audio.aacBitrate`, `audio.aacBandwidth`, `audio.opusBitrate` and
`audio.opusLowDelay` need a Majestic build newer than 27 December 2026. FPV
builds have no audio.

### What to choose

| You want | Set |
|---|---|
| Speech at the lowest bitrate | `codec: opus`, `srate: 8000`. The default on most cameras |
| Clearer speech | `codec: opus`, `srate: 16000` |
| Music, or the sound of the place | `srate: 48000`, with `opus` or `aac` |
| The least CPU of the two | `codec: aac` |
| A recorder or player without Opus | `codec: aac`; if that fails too, `alaw` |

```yaml
audio:
  enabled: true
  codec: opus
  srate: 16000
```

The sampling rate matters more than the bitrate. At 8000 nothing above 4 kHz is
recorded, as on a telephone line, and no bitrate brings it back. At 16000 the
limit is 8 kHz, which makes speech easier to follow.

**Do not pair 32000 with Opus.** Opus has no such rate, so the camera converts the
sound to 16000 first and you get exactly what `srate: 16000` gives. Use 16000 or
48000 with Opus; 32000 is only of use to AAC, MP3 and `pcm`.

On HiSilicon and Goke the rate also decides which
[microphone processing](majestic-streamer.md#microphone-processing-vqe) you get.

### One stream in another codec

An RTSP client can ask for its own codec, whatever `audio.codec` says:

```sh
ffplay 'rtsp://root:YOUR_PASSWORD@192.168.1.10/stream=0?audio=aac'
```

A codec name the camera does not know gives a stream with no audio track. The
`?audio=` form needs a build newer than 26 December 2026; before that, write
`stream=0&audio=aac`.

`rtsp.audioCodec` changes the codec for every RTSP client and leaves the rest of
the camera on `audio.codec`.

### The settings

| Key | Default | What it does |
|---|---|---|
| `audio.opusBitrate` | `0`, automatic | Opus bitrate in kbit/s, up to 256 |
| `audio.opusLowDelay` | `false` | Saves about 4 ms of delay and gives up Opus's speech mode |
| `audio.aacBitrate` | `0`, automatic | A constant AAC bitrate in kbit/s, up to 320 |
| `audio.aacBandwidth` | `0`, automatic | The highest frequency AAC keeps, in Hz |

#### Opus

Automatic means, for a mono microphone:

| `audio.srate` | Bitrate |
|---|---|
| 8000 | 16 kbit/s |
| 16000 | 24 kbit/s |
| 32000 | 24 kbit/s, encoded at 16000 |
| 48000 | about 50 kbit/s |

These are targets. Quiet moments take less.

**At 8000, more is not always better.** 20 and 24 kbit/s scored below 16,
because Opus leaves its speech mode there. Stay at 16, or go to 32.

**Leave `opusLowDelay` off unless 4 ms matters.** At 8000 it lowered the speech
score from 4.28 to 3.71 at the bitrates used before these builds. SigmaStar
cameras always ran this way in earlier builds and no longer do. The change has
not been tested on a SigmaStar camera, so if Opus misbehaves on one, try `true`.

#### AAC

Automatic lets the bitrate follow the sound: silence is cheap and speech costs
more. Set `aacBitrate` when you need a figure you can plan for.

A value the sampling rate cannot carry is moved to the nearest one it can. For
one channel the range is:

| `audio.srate` | Lowest | Highest |
|---|---|---|
| 8000 | 12 kbit/s | 48 kbit/s |
| 16000 | 12 kbit/s | 96 kbit/s |
| 32000 | 12 kbit/s | 192 kbit/s |
| 48000 | 12 kbit/s | 288 kbit/s |

ONVIF reports the bitrate in use when you set one, and 64 when it is automatic.

`aacBandwidth` matters at 48000, where automatic keeps sound up to 20 kHz.
Earlier builds stopped at 15.75 kHz. `aacBandwidth: 15750` brings that back and
takes 10-15% off the bitrate.

### How it sounds, by measurement

*Nobody has done a listening test; these are computed scores.* PESQ rates speech
from about 1 to 4.6. ViSQOL runs to about 5 and favours wide bandwidth. Compare
scores within one table only, not between sampling rates. All figures are for
mono speech from 14 speakers, except AAC at 48000, which used 8 speech clips.

**8000 Hz**

| Codec | Speech bitrate | PESQ |
|---|---|---|
| Opus, earlier builds | 9 kbit/s | 4.28 |
| **Opus, automatic** | 14 kbit/s | **4.40** |
| Opus, `opusBitrate: 24` | 24 kbit/s | 4.38 |
| Opus, `opusBitrate: 32` | 32 kbit/s | 4.48 |
| AAC, `aacBitrate: 16` | 16 kbit/s | 3.53 |
| AAC, `aacBitrate: 24` | 24 kbit/s | 3.96 |
| **AAC, automatic** | 41 kbit/s | **4.32** |

**16000 Hz**

| Codec | Speech bitrate | PESQ |
|---|---|---|
| Opus, earlier builds | 19 kbit/s | 3.70 |
| **Opus, automatic** | 24 kbit/s | **3.97** |
| AAC, `aacBitrate: 24` | 24 kbit/s | 3.48 |
| AAC, `aacBitrate: 32` | 32 kbit/s | 3.75 |
| **AAC, automatic** | 45 kbit/s | **4.06** |

**48000 Hz**

| Codec | Speech bitrate | ViSQOL |
|---|---|---|
| **Opus, automatic** | 51 kbit/s | **4.12** |
| AAC, `aacBitrate: 32` | 32 kbit/s | 3.93 |
| AAC, `aacBitrate: 48` | 48 kbit/s | 4.13 |
| AAC, `aacBitrate: 64` | 64 kbit/s | 4.15 |
| AAC, automatic, earlier builds | 93 kbit/s | 3.89 |
| **AAC, automatic** | 109 kbit/s | **4.26** |

For speech at 8000 and 16000, Opus needs about half of AAC's bitrate for a
similar score. At 48000 the two are close, and `aacBitrate: 48` takes less than
half of what automatic does.

### What it costs in CPU

CPU used by all of Majestic with one client playing audio, as a share of one
core. The difference between two rows is what a change of codec or rate costs.

| `audio.srate` | Codec | Ingenic T31 | hi3516ev300 |
|---|---|---|---|
| 8000 | AAC | 6% | 8% |
| 8000 | Opus | 10% | 10% |
| 8000 | Opus, earlier builds | 18% | 14% |
| 16000 | AAC | 8% | 8% |
| 16000 | Opus | 14% | 13% |
| 48000 | AAC | 12% | 13% |
| 48000 | Opus | 15% | 17% |

Changing the bitrate moves this by about 3 points at most.

### What it costs on the network and the card

Each kbit/s of audio is about 11 MB a day for one continuous stream or recording:

| Audio | Bitrate | A day |
|---|---|---|
| Opus at 8000 | 16 kbit/s | 170 MB |
| Opus at 16000 | 24 kbit/s | 260 MB |
| Opus at 48000 | 50 kbit/s | 540 MB |
| AAC at 8000, automatic, speech | 41 kbit/s | 440 MB |
| AAC at 16000, automatic, speech | 45 kbit/s | 490 MB |
| AAC at 48000, automatic, speech | 109 kbit/s | 1.2 GB |
| G.711 (`alaw`, `ulaw`) | 64 kbit/s | 690 MB |
| Uncompressed (`pcm`) at 48000 | 768 kbit/s | 8.3 GB |

The AAC rows are for speech without pauses; a quiet place takes less.

Next to a video stream of several Mbit/s, compressed audio is small. It matters
most on a mobile link.

### If it sounds bad

Listen to `/audio.pcm` first: it is the microphone before any codec.

```sh
ffplay -f s16le -ar 8000 'http://root:YOUR_PASSWORD@192.168.1.10/audio.pcm'
```

Put your `audio.srate` after `-ar`. If the fault is there too, no codec or bitrate
will remove it:

- **Too quiet, or distorted when loud:** set the level with
  [Soundcheck](audio-soundcheck.md).
- **Hiss, rumble, or clicks that never stop:** try
  [microphone processing](majestic-streamer.md#microphone-processing-vqe), where
  the camera has it.

If `/audio.pcm` is clean and the stream is not, try another codec or a higher
bitrate.

### After an upgrade

Without any change to your settings, a camera on a new build sends a little more
audio than before: Opus speech goes from 9 to about 14 kbit/s at 8000 and from 19
to 24 at 16000, and AAC speech at 48000 grows by about 17%. To go back, set
`opusBitrate` or `aacBandwidth: 15750`.
