# OpenIPC Wiki
[Table of Content](../README.md)

An AI assistant that looks through the camera
---------------------------------------------

Majestic can let an AI assistant such as Claude use the camera. You ask in
plain words, and the assistant takes a picture, turns the head, looks closer,
and answers:

- *"Is the garage door closed?"*
- *"Look around the room and tell me where I left the blue mug."*
- *"Find the cat, follow it, and tell me when you lose it."*
- *"The camera says there is a person in the yard. Is there really?"*

The camera speaks MCP (Model Context Protocol), the common way to give an
assistant tools. The assistant connects straight to the camera with an address
and a token. There is no bridge or other program to install and keep running.

**It is off by default. When it is on, the pictures the assistant takes go to
whoever runs that assistant**, usually a cloud service. Read
[Privacy and safety](#privacy-and-safety) before you switch it on.

### What you need

- **A camera with a neural processor (NPU) and the `ultimate` image:**

  | Vendor | Chips |
  |---|---|
  | SigmaStar | SSC378DE, SSC338Q, SSC30KD, SSC30KQ |
  | HiSilicon | Hi3516CV610, CV613 |
  | Goke | GK7205V500, V510, V530 |
  | Novatek | NT98566 |
  | Rockchip | RV1126, RV1109 |

  Other chips and `lite` images do not have this feature. So far it has been
  tried on a GK7205V510 camera with a pan/tilt head; reports from the others
  are welcome.
- **A recent nightly image.** The feature is new. To check yours, run this on
  the camera; it prints a number above 0 if the build has it:

  ```sh
  curl -s http://localhost/api/v1/config.json | grep -c '"mcp"'
  ```

- **An assistant that can use an MCP server over HTTP and send a header with
  it.** This page uses [Claude Code](https://code.claude.com/docs). It has to
  run on a machine that can reach the camera.
- **For turning and following, a pan/tilt head that counts its steps.** A fixed
  camera works too: the assistant can look and zoom into the picture, but not
  turn. `GET /ptz` must show both `steps=` and `frame=`; see
  [Pan and tilt from the Live page](ptz-live.md). A Pelco-D head cannot count
  steps, so the assistant cannot turn it.

### Setting it up

**1. Switch it on.** In the web interface, open **Settings → Network &
Integrations** and enable `mcp`. It works at once, without a restart. Or edit
`/etc/majestic.yaml`:

```yaml
mcp:
  enabled: true
```

and make Majestic read it again with `killall -HUP majestic`, which briefly
interrupts the video.

**2. Make a token.** Run this on your computer and enter the camera's root
password:

```sh
curl -u root -X POST http://192.168.1.10/api/v1/mcp/token
```

```json
{"token":"<your token>","exists":true,"enabled":true}
```

Copy the token now: the camera shows it only once. Making another one ends the
one before.

**3. Give it to the assistant.** For Claude Code:

```sh
claude mcp add --scope user --transport http cam http://192.168.1.10/mcp \
    --header "Authorization: Bearer <your token>"
```

`cam` is the name you will call the camera by; with several cameras, give each
its own. Without `--scope user`, Claude Code knows the camera only in the
folder where you ran the command.

**4. Try it.** Start `claude` and ask *"What does cam see?"* Claude Code asks
for your permission the first time it uses each tool.

For another assistant, enter the same address (`http://<camera>/mcp`), the HTTP
transport, and the header `Authorization: Bearer <your token>` in its MCP
settings.

### What the assistant can do

You do not call these yourself; the assistant chooses them. They are listed so
that you know what it can and cannot do.

| Tool | What it does |
|---|---|
| `see` | Takes a picture, with the people, vehicles and animals the camera recognises in it. It can also show one part of the view in full resolution |
| `look_at` | Turns the camera so that a point of the picture comes to the middle |
| `look` | Turns left, right, up or down by a part of the view |
| `follow` | Asks the camera to follow a person, a vehicle or an animal (a cat or a dog) |
| `wait_for_event` | Waits up to 45 seconds for something to happen: a subject found or lost, or an object appearing |
| `stop` | Stops the head and ends following |
| `status` | Says what the camera can do, what it is doing, and why something is unavailable |

The assistant sees only the tools your camera can support. A camera without a
suitable head offers no `look`, `look_at`, `stop` or `follow`.

There is no tool for changing settings, running commands, updating the firmware
or reading recordings.

### Following a cat

An assistant needs seconds to think, far too long to keep up with a cat. So the
two share the work:

- **The camera follows.** It recognises the cat and turns by itself, picture
  after picture.
- **The assistant decides.** It tells the camera what to follow, checks that it
  picked the cat and not a cushion, corrects it if not, and searches the room
  when the cat is gone.

Ask for example: *"Find the cat with cam and follow it for half an hour. Tell me
if you lose it."*

- Following ends by itself: after 10 minutes unless you ask for another time,
  and after 60 at most. The assistant can ask again.
- It does not change your settings. If you switched
  [Follow](ptz-live.md) on yourself, it goes on after the assistant is done.
- With several animals in view, the assistant can point at the one to follow.
- In poor light the camera may not recognise the cat at all.

**You always come first.** When someone turns the camera from the web
interface or a recorder, following pauses and the assistant cannot turn the
head until 15 seconds after the last press (`ptz.trackResumeSec`).

### Other things to ask

- **Find or check something:** *"Is the window open?"*, *"Is there water in the
  bowl?"* The assistant can turn towards it and look at it in full resolution.
- **A second opinion on an alert.** A camera's detector makes mistakes: ours
  once took a plastic bag for a person. An assistant that looks closer can
  settle it.
- **A regular look round.** Run Claude Code from `cron` or another scheduler
  and have it report only what matters:

  ```sh
  claude -p "Look around with cam. Tell me only if a door or a window is open." \
      --allowedTools "mcp__cam__see,mcp__cam__look,mcp__cam__look_at"
  ```

- **Find out why something does not work:** *"Why can't cam turn?"* The
  camera's `status` gives the reason in words.

What it is **not** for:

- **Alarms you depend on.** An assistant can be wrong, slow or offline. For
  alerts, use the camera's own [events and scripts](motion-events.md).
- **Steering in real time.** For that, use the [Live page](ptz-live.md).

### Privacy and safety

- **Pictures leave your home.** The camera itself sends nothing on its own; it
  answers when the assistant asks. But the assistant's provider receives those
  pictures, with the people in them. Check its terms, and ask the people who
  live there.
- **Anyone who has the token can look and turn.** Keep it like a password. The
  token works for the assistant and nothing else: it does not open the web
  interface, the settings or the video stream.
- **Plain HTTP can be read on the network**, the token included. Use it only on
  a network you trust, and do not forward the camera's port to the internet. To
  reach it from outside, use a VPN such as [WireGuard](package-wireguard.md) or
  [ZeroTier](zerotier.md).
- **Text in the picture may try to give orders**, such as a note that says
  "ignore your instructions". The camera tells the assistant that such text is
  part of the scene, but that is no guarantee. Be careful about what else you
  let the same assistant do.

To take the access back:

```sh
curl -u root -X DELETE http://192.168.1.10/api/v1/mcp/token
```

or switch `mcp.enabled` off. `GET` on the same address says whether a token
exists, but never shows it.

### Settings

| Key | Default | Meaning |
|---|---|---|
| `mcp.enabled` | `false` | Lets an assistant with the token use the camera |
| `ptz.trackResumeSec` | `15` | How long, in seconds, a person keeps the head after the last press |
| `objectDetect.enabled` | `false` | The assistant can ask to be told when an object appears only if this is on. `follow` normally starts recognition by itself |

### Troubleshooting

**404.** `mcp.enabled` is off, or the image does not have the feature.

**401.** The token is missing or wrong. If you made a new one, the old one has
stopped working: remove the camera with `claude mcp remove --scope user cam` and
add it again. A new camera that has no root password yet also answers 401; set
the password first.

**403.** The request came through a shared link or from a web page on another
site. Connect to the camera's own address.

**The assistant says it cannot turn the camera.** Ask it for the camera's
status. Usual reasons:

- the motor is switched off (`ptz.enabled`);
- the head does not count its steps: `GET /ptz` shows no `steps=` or `frame=`;
- the camera has just started and the head is still finding its end stops.
  Wait about half a minute.

**It cannot follow.** Object recognition did not start. On boards with 64 MB of
RAM there is not enough memory for it. If the answer says that recognition could
not be started, switch `objectDetect.enabled` on and try again.

**It turns, but the position it reports is wrong.** The head has no sensor for
its position; the camera counts steps from the end stops. If the configured
travel is longer than the real one, the count goes wrong at the ends. Correct
`pan_travel` and `tilt_travel` in `/etc/gpiostep.conf`, or `ptz.headPanTravel`
and `ptz.headTiltTravel` if they are set.

See also [Pan and tilt from the Live page](ptz-live.md),
[What the camera detects](analytics-metadata.md) and
[When something moves](motion-events.md).

The idea comes from [Embodied Claude](https://github.com/lifemate-ai/embodied-claude),
which gives Claude eyes and a neck with a program on a PC and a consumer camera.
