# OpenIPC Wiki
[Table of Content](../README.md)

Counting people and vehicles
----------------------------

The camera can count who crosses a line, in each direction, and who is in an
area. It can send a message for every crossing and a report once a day. All of
it runs on the camera.

It works on every camera with
[object detection](object-detection.md#which-cameras). Vehicles are counted only
where the camera can detect them.

### Turning it on

1. Open **Settings → Events → Counting** and switch it on.
2. Draw a line across the place where people walk, on the floor. An arrow shows
   which way is "in". Or draw a zone around an area.
3. Give each line a name, such as `door`. Messages use it.
4. A line counts both ways. Choose **In only** or **Out only** beside it to
   count and report one direction: a crossing the other way is ignored.

You don't have to switch on object detection for this. Counting starts the
detector by itself.

The same in `/etc/majestic.yaml`:

```yaml
counting:
  enabled: true
  people: true
  vehicles: false
  lines: "door:860,620,1260,620"
  zones:
    - 400x300x600x500
  dwellSec: 0
```

| key | meaning |
|---|---|
| `people`, `vehicles` | what is counted |
| `lines` | `name:x1,y1,x2,y2` in main-stream pixels, several separated by `;`. Add `,in` or `,out` at the end of a line to count that direction only. A name has up to 31 characters, without spaces; a line without one is `line1`, `line2` and so on |
| `zones` | areas as `XxYxWxH` in main-stream pixels, named `zone1`, `zone2` and so on |
| `dwellSec` | report anyone who stays in a zone longer than this many seconds; `0` is off |

There can be up to 8 lines and 8 zones. "In" is to the left as you walk along
the line from its first point to its second.

Changing any of these keys starts the current totals again from zero.

### Reading the counts

**Camera → Counting** shows them by the hour and by the day. For scripts:

```console
$ curl -s -u root:PASSWORD http://CAMERA/api/v1/counting
$ curl -s -u root:PASSWORD "http://CAMERA/api/v1/counting/history?step=day"
```

The first has the totals since detection started and the latest 64 events. The
second has the history, by hour (`step=hour`, the default) or by day. The
totals are also on `/metrics/counting`, for Prometheus.

**The history needs a memory card.** With one it goes back 90 days. Without
one the camera keeps the last 48 hours in RAM, and a restart loses them.

### A message for every crossing

Open **Services → Telegram** or **Services → Ntfy**, and switch on what you want
under **When it sends**:

| switch | what you get |
|---|---|
| When a person is seen | a picture or clip, "Person seen" |
| When a vehicle is seen | the same for a vehicle, where the camera can detect them |
| When someone crosses a line | a picture or clip with the line and the direction, such as "door: in" |
| A daily count | text with the last 24 hours for each line and zone, at the hour you choose |

- **None of these needs motion detection.** With **When something moves** off,
  leaves and shadows send nothing.
  On a Fullhan FH885xV200, leave motion detection itself on: there it
  [filters out false alarms](analytics-metadata.md#people-on-fullhan-fh885xv200).
- **When a person is seen** and **When a vehicle is seen** need
  **Object detection** switched on. The crossings and the daily count need
  counting only.
- What happens while a picture or clip is being sent follows as text, so
  crossings are not lost.
- A message about a person comes when they arrive. Someone who stays, or a
  parked car, brings no more of them.
- With both movement and people switched on, one person can bring two messages.
- Without a memory card, the daily count says since when it has counted if the
  camera restarted that day.

If a switch cannot work with the camera's current settings, the page says why.
If the page doesn't have these switches at all, either the camera cannot detect
objects or its firmware is older than this feature:
[update it](sysupgrade.md).

To do something else with a crossing, such as opening a gate, use
[your own script](motion-events.md#when-someone-arrives-or-crosses-a-line).

### What to expect

- **Draw lines and zones on the floor**, not at head height. People are counted
  by where their feet are.
- **The camera has to stay still.** Lines are places in the picture. While the
  head [follows](ptz-live.md) somebody, they cross nothing.
- **It can miss.** Two people side by side can be seen as one. Someone hidden
  for more than two seconds may be counted again. Compare with your own count
  before relying on the numbers.
- **On a camera that detects on its CPU**, detection only runs where something
  moves. Crossings are counted, but someone who stands still long enough can
  drop out of a zone.

### In a VMS

While anyone is in any zone, the camera reports the ONVIF event
`tns1:RuleEngine/FieldDetector/ObjectsInside`. Line crossings are not ONVIF
events. Read them from the API, `/metrics` or a script.

### See also

- [Object detection: which cameras can do it](object-detection.md)
- [When something moves: clips, hooks and your own scripts](motion-events.md)
- [What the camera detects, and how to read it](analytics-metadata.md)
