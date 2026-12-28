# OpenIPC Wiki
[Table of Content](../README.md)

Home Assistant over MQTT
------------------------

Majestic can announce the camera to Home Assistant by itself: its lights, motion,
day or night, how bright the scene is, its microphone and speaker volume, and its
firmware appear as entities of one device, with nothing to write in
`configuration.yaml`.
It needs a Lite or Ultimate build of Majestic from 25 November 2026 or later; the
firmware entities need one from 9 December 2026 or later. No extra package is needed
on the camera.

It does not carry video. Add the stream separately, through
[Frigate](howto-frigate-integration.md) or as a
[generic camera](home-assitantant-view.md).

### Setting it up

1. In Home Assistant, install the **Mosquitto broker** add-on and the **MQTT**
   integration, and make a user for the camera to log in as. Any other MQTT broker
   on your network works too, with or without a login.
2. On the camera, fill in the MQTT section under **Settings → Network &
   Integrations**, or write it into `/etc/majestic.yaml`:

```yaml
mqtt:
  enabled: true
  server: 192.168.1.20        # the broker: an address or a name
  port: 1883
  username: USER              # leave both out for a broker with no login
  password: PASSWORD
  #discoveryPrefix: homeassistant   # only if you changed it in Home Assistant
  #upgrade: true              # let Home Assistant install firmware, see below
```

Saving applies it at once, and the video is not interrupted. The camera then shows
up under **Settings → Devices & services → MQTT**, named after its hostname.

The password is kept in the clear in `/etc/majestic.yaml`.

### What you get

Each entity is there only on a camera that has it.

| Entity | What it is |
| --- | --- |
| White light | A light you can switch, with `nightMode.whiteLight: manual`, or on a colour night with `auto`. Under the other modes it is a read-only sensor. See [Two lamps](majestic-streamer.md#two-lamps-infrared-and-white) |
| Infrared light | A light you can switch. Dusk and dawn still move it unless `nightMode.backlight` is `manual`. Absent with `backlight: off`, and on a colour night where the white light is the night's own |
| Night mode | Whether the camera is in night mode |
| Motion | While something moves. Needs `motionDetect.enabled`, and goes with it: if Frigate does your detection, leave it off |
| Scene brightness | What the exposure meter sees, 0-255. It is not lux, and it changes with the exposure |
| Microphone volume, Speaker volume | 0-100. Only where the camera applies the level without restarting the video |
| Uptime | Seconds since the camera booted, once a minute. All entities become unavailable when the camera drops off the broker |
| Firmware | The firmware build the camera runs and the newest one published for it, as an update entity. See [Firmware updates](#firmware-updates) |
| Firmware update status | What the last or current upgrade said, in words |

States are sent as they change, up to a second late. One light is moved a second at
most, and the last request wins. A volume is saved once it has been left alone for two
seconds, at most 30 times an hour; a change past that waits.

### Who can control the camera

Whoever can publish on the broker can switch the lights and set the volume. With
`mqtt.upgrade: true` they can also install firmware: any build still listed for this
camera by `sysupgrade --list-builds`, older ones included. Nothing else can be changed over MQTT. The
connection is not encrypted, so keep the broker on your own network. TLS is not
supported.

### Topics

`ID` is the camera's MAC address without colons.

| Topic | Payload |
| --- | --- |
| `openipc/ID/status` | `online` or `offline` |
| `openipc/ID/white/state`, `.../ir/state`, `.../night/state`, `.../motion/state` | `ON` or `OFF` |
| `openipc/ID/white_state/state` | the white light where it cannot be switched |
| `openipc/ID/brightness/state`, `.../mic_volume/state`, `.../speaker_volume/state`, `.../uptime/state` | a number |
| `openipc/ID/white/set`, `openipc/ID/ir/set` | `ON` or `OFF`, to switch it |
| `openipc/ID/mic_volume/set`, `openipc/ID/speaker_volume/set` | `0` to `100` |
| `openipc/ID/firmware/state` | JSON: `installed_version`, `latest_version`, `in_progress`, `update_percentage` |
| `openipc/ID/firmware_status/state` | text, see [Firmware updates](#firmware-updates) |
| `openipc/ID/firmware/set` | `install`, or `{"build":"BUILD"}`. Only with `mqtt.upgrade: true` |

A retained command is ignored, so an old one cannot switch a light, or start an
upgrade, when the camera reconnects.

### Firmware updates

The **Firmware** entity is Home Assistant's ordinary update entity, so cameras with a
newer build show up in **Settings → Updates** like any other device. It needs a
Majestic build that has it, from 9 December 2026 on. Home Assistant keeps an entity
once it has seen it, so its presence alone does not prove that: a camera rolled back
to an older build still shows the entity, frozen at what it said before the flash.
Compare its installed version with `BUILD_ID` in the camera's `/etc/os-release`.

- The installed version is the camera's build, `BUILD_ID` in `/etc/os-release`, for
  example `nightly-20261208-75fa278`.
- The latest version is the newest build published for this camera: the first build
  in the list `sysupgrade --list-builds` prints, below its header (see
  [Nightly builds](nightly-builds-and-bisect.md#--list-buildsn)). The camera asks once
  a day, at a random minute, so a dozen cameras do not all ask at once. The first
  check comes 2-12 minutes after Majestic starts; until then the latest version is
  unknown. Builds made outside OpenIPC's nightly releases, such as fpv, are not in
  that list, so on those cameras it stays unknown.

#### Installing from Home Assistant

Installing is off by default. Turn it on per camera:

```yaml
mqtt:
  upgrade: true
```

The **Install** button then appears on the Firmware entity. It installs the build
shown as latest, the same as running `sysupgrade --build=BUILD` on the camera. While
it runs, the entity shows the upgrade in progress and the download's percentage, and
**Firmware update status** follows what sysupgrade is doing. The camera goes
unavailable while it writes the flash and reboots, then comes back on the new build
a few minutes later.

![The Firmware entity's dialog in Home Assistant while an update downloads: Installing (29%), with the installed and the latest build](../images/majestic-mqtt-firmware-dialog.png)

The same update on the camera's device page: the Firmware entity under
Configuration, and **Firmware update status** under Diagnostic, whose changes
make up the Activity list on the right.

![A camera's device page in Home Assistant during an update: Firmware shows Installing (87%), Firmware update status 87.1%, and Activity lists its earlier steps](../images/majestic-mqtt-firmware-device.png)

*Screenshots: [darrylb123](https://github.com/darrylb123).*

To install one particular build instead, a rollback for example, publish its id
on the camera's command topic:

```yaml
action: mqtt.publish
data:
  topic: openipc/ID/firmware/set
  payload: '{"build":"nightly-20261211-0c0b7d1"}'
```

Only a build id is accepted. The camera cannot be pointed at a URL or a file over
MQTT, and sysupgrade refuses a build that is not in its list for this camera, so the
broker can only choose among OpenIPC's own builds. The list keeps the recent builds
only: an old build that has dropped off it cannot be installed this way. Your settings are kept, as with
`sysupgrade -k -r`. A build from before 9 December 2026 installs, but the camera
then stops reporting its firmware, as [below](#updating-many-cameras-one-at-a-time-the-same-build)
explains.

**Firmware update status** reads:

| It says | Meaning |
| --- | --- |
| `nightly-A -> nightly-B, <time> (web)` | After a reboot: the upgrade that installed the build running now, from `sysupgrade --history` |
| sysupgrade's own words, such as `Received and unpacked` | An upgrade is running |
| `failed: ...` | sysupgrade gave up before writing anything, for the reason given. The camera stays on its build, and its video comes back by itself |
| `refused: ...` | The request was not started: another upgrade was running, the build id was not one, or the latest build is not known yet |
| `idle` | Nothing to report |

Turning `mqtt.upgrade` off again takes the Install button away. It is the same
entity either way, so automations that name it keep working.

#### Updating many cameras: one at a time, the same build

A nightly that breaks something breaks it on every camera that installs it. So do
not let every camera install the latest build on its own, from a schedule or from
Home Assistant's auto-update. Install one build on one camera first, and give that
same build to the rest only after the first one is back and working.

The cameras do not coordinate with each other, on purpose. A camera that does not
boot after a flash cannot tell anyone. Only something outside the fleet can see
that it went offline and did not come back, and Home Assistant is that observer.
So the one-at-a-time order exists only in the script below: the Install button,
Home Assistant's auto-update and the cron line further down each act on one camera
with no regard for the others, and several cameras can be updating at once. Use
one of them, not a mix.

This script does the rollout. Add it to `scripts.yaml` in Home Assistant's
configuration folder (with the File editor or Studio Code Server add-on, for
example), then reload scripts under **Developer tools → YAML**. To use the
script editor instead (**Settings → Automations & scenes → Scripts → Add script →
Edit in YAML**), paste everything below the `openipc_rollout:` line, one level
less indented, and save it with the id `openipc_rollout`.

```yaml
openipc_rollout:
  alias: OpenIPC firmware rollout
  description: >-
    Installs one build on the cameras one at a time, in the order given (the
    first is the canary), and stops at the first that does not come back on it.
  # One rollout at a time; one asked for meanwhile waits its turn instead of
  # being dropped (a long fleet run past the canary's start, say).
  mode: queued
  fields:
    build:
      description: >-
        latest for the newest build the canary sees, or a build id such as
        nightly-20261213-a124104
      required: true
      selector:
        text:
    cameras:
      description: The cameras' Firmware update entities, canary first
      required: true
      selector:
        entity:
          domain: update
          multiple: true
    minutes:
      description: How long a camera gets to come back on the build
      default: 15
      selector:
        number:
          min: 5
          max: 60
  sequence:
    # "latest" is read once, from the canary, and that one build goes to every
    # camera: a nightly published halfway through cannot reach the rest untried.
    - variables:
        target: >-
          {{ (state_attr(cameras[0], 'latest_version') or '')
             if build == 'latest' else build }}
    - if: "{{ target == '' }}"
      then:
        - action: persistent_notification.create
          data:
            title: OpenIPC rollout not started
            message: >-
              {{ cameras[0] }} does not know its latest build yet. Nothing
              was touched.
        - stop: "the latest build is not known"
          error: true
    # A build from before 9 December 2026 has no Firmware entity: a camera
    # put on one never reports back, and Home Assistant keeps showing what it
    # said before the flash. Such a rollback is sysupgrade's, camera by camera.
    - if: >-
        {{ (target | regex_findall('^nightly-(\\d{8})-') | first
            | default('99999999')) < '20261209' }}
      then:
        - action: persistent_notification.create
          data:
            title: OpenIPC rollout not started
            message: >-
              {{ target }} is older than the Firmware entity (9 December 2026):
              a camera on it could not report back. Nothing was touched. See
              the wiki page for rolling back to such a build by hand.
        - stop: "{{ target }} predates the Firmware entity"
          error: true
    - repeat:
        for_each: "{{ cameras }}"
        sequence:
          - variables:
              cam: "{{ repeat.item }}"
          - variables:
              id: >-
                {{ (device_attr(device_id(cam), 'identifiers') | list
                    | selectattr(0, 'eq', 'mqtt') | first)[1] }}
              status: >-
                {{ device_entities(device_id(cam))
                   | select('match', 'sensor\..*firmware_update_status$')
                   | first | default('') }}
          - if: "{{ state_attr(cam, 'installed_version') != target }}"
            then:
              - variables:
                  asked: "{{ now().timestamp() }}"
              - action: mqtt.publish
                data:
                  topic: "{{ id | replace('openipc_', 'openipc/', 1) }}/firmware/set"
                  payload: '{"build":"{{ target }}"}'
              - wait_template: >-
                  {{ (state_attr(cam, 'installed_version') == target
                      and not is_state(cam, 'unavailable'))
                     or (status != '' and states(status) is match('(failed|refused):')
                         and as_timestamp(states[status].last_changed) > asked) }}
                timeout:
                  # A field's default fills the form only: called as an action
                  # without minutes, the variable is not there at all.
                  minutes: "{{ minutes | default(15) | int(15) }}"
                continue_on_timeout: true
              - if: >-
                  {{ state_attr(cam, 'installed_version') != target
                     or is_state(cam, 'unavailable') }}
                then:
                  - action: persistent_notification.create
                    data:
                      title: OpenIPC rollout stopped
                      message: >-
                        {{ cam }} did not come back on {{ target }}
                        ({{ states(status) if status else 'no status' }},
                        {{ states(cam) }}). The remaining cameras were not
                        touched.
                  - stop: "{{ cam }} did not come back on {{ target }}"
                    error: true
    - action: persistent_notification.create
      data:
        title: OpenIPC rollout done
        message: "{{ cameras | length }} camera(s) on {{ target }}."
```

Run it from **Developer tools → Actions** (or from a dashboard button) with the
build and the cameras' Firmware entities, canary first:

```yaml
action: script.openipc_rollout
data:
  build: latest                  # or a build id, from the canary's notification
  cameras:
    - update.porch_firmware      # the canary
    - update.garage_firmware
    - update.yard_firmware
  minutes: 15
```

`build: latest` takes the newest build the first camera (the canary) knows of when
the script starts, and gives that same build to every camera, so a nightly that
appears halfway through the run does not reach the rest. It is read again on every
run: when you run the canary alone first, run the others with the build id from the
"rollout done" notification, not with `latest`, which may by then be a build the
canary never ran. Every camera needs
`mqtt.upgrade: true`. A camera already on the build is skipped.
At the first camera that reports `failed`/`refused`, or is not back on the build
within `minutes`, the script stops, leaves the rest alone, and posts a notification
saying why.

The script knows only that a camera came back reporting the build. It cannot tell
whether the picture, recording or anything else you rely on still works. So run it
with just the canary first, check that camera the way you use it, and only then
run it again for the others.

To return a fleet to a known good build, run the same script with the older build.
A build older than 9 December 2026 has no Firmware entity, so a camera put on one
never reports back: Home Assistant goes on showing what it said just before the
flash ("Preparing", the old versions) for as long as it runs that build. The script
refuses such a build and touches nothing. To roll back to one anyway, check that
`sysupgrade --list-builds` on the camera still lists it (old builds drop off the
list), then run `sysupgrade --build=BUILD` on each camera. Bring a camera that is on
one back with `sysupgrade -k -r`; it reports again from its first start on a newer
build.

#### On a schedule

Without a person checking the canary, let time do it. Each night, first give the
other cameras the build the canary has been running since the night before, then
move the canary on to the latest one. A bad nightly then stops at the canary, which
has a day to show it, and the rest only ever get a build that has run on it for a
day. The fleet's turn is skipped unless the canary's status shows that the build it
runs came from an upgrade that worked, at least 20 hours ago, and the canary is
online and not upgrading. On the first night the canary has nothing to show yet, so
the fleet waits a night.

This checks only that the canary came back on the build and stayed up. If you rely
on something else -- its picture in Frigate, a motion sensor that should fire, a
recording -- add a check for it to the same condition.

The automations below find the cameras by themselves, so a camera you add later
joins on its own:

- **The canary** is the camera whose Firmware entity carries the label
  **OpenIPC canary**. Create the label under **Settings → Areas, labels & zones →
  Labels**, then open the canary's Firmware entity, **Settings**, and add it under
  **Labels**. Give it to one camera only. With no camera labelled, neither
  automation does anything.
- **The fleet** is every other OpenIPC camera Home Assistant knows over MQTT that
  takes an install, that is with `mqtt.upgrade: true`. It is found by the device the
  camera announces itself as, so other integrations' update entities never join. A
  camera with installs off stays out of the rollout rather than holding it up.

```yaml
- alias: OpenIPC fleet, the canary's build
  triggers:
    - trigger: time
      at: "02:00:00"
  variables:
    canary: "{{ label_entities('openipc_canary') | select('match', 'update\\.') | first | default('') }}"
    status: >-
      {{ device_entities(device_id(canary)) | select('match', 'sensor\..*firmware_update_status$')
         | first | default('') if canary else '' }}
    fleet: >-
      {% set ns = namespace(c=[]) %}
      {% for e in integration_entities('mqtt') | select('match', 'update\.') %}
        {% if e != canary
              and (state_attr(e, 'supported_features') | int(0)) | bitwise_and(1)
              and (device_attr(device_id(e), 'identifiers') or [])
                 | selectattr(1, 'match', 'openipc_') | list %}
          {% set ns.c = ns.c + [e] %}
        {% endif %}
      {% endfor %}
      {{ ns.c }}
  conditions:
    - condition: template
      value_template: >-
        {% set m = states(status) | regex_findall('-> (\\S+), (\\S+) \\(') if status else [] %}
        {{ canary != '' and fleet | count > 0
           and not is_state(canary, 'unavailable')
           and not state_attr(canary, 'in_progress')
           and m | count == 1
           and m[0][0] == state_attr(canary, 'installed_version')
           and as_timestamp(now()) - as_timestamp(m[0][1], 0) > 20 * 3600 }}
  actions:
    - action: script.openipc_rollout
      data:
        build: "{{ state_attr(canary, 'installed_version') }}"
        cameras: "{{ fleet }}"
        minutes: 20
- alias: OpenIPC canary, latest
  triggers:
    - trigger: time
      at: "04:00:00"
  variables:
    canary: "{{ label_entities('openipc_canary') | select('match', 'update\\.') | first | default('') }}"
  conditions:
    - condition: template
      value_template: "{{ canary != '' }}"
  actions:
    - action: script.openipc_rollout
      data:
        build: latest
        cameras: "{{ [canary] }}"
        minutes: 20
```

Add both to `automations.yaml` (or each through **Settings → Automations & scenes →
Create automation → Edit in YAML**, without the leading `- `). The script runs one
rollout at a time and queues the next: when the fleet's run is still going at
04:00, the canary's starts once it is done.

#### Quiet while the schedule keeps up

With a nightly published every day and the fleet a day behind the canary, every
camera always has a newer build than the one it runs, and **Settings → Updates**
always lists them all. This automation clears that up: whenever a camera is at most
two days behind the latest build, it skips that build (Home Assistant's own **Skip**),
so the camera shows as up to date. A camera that falls further behind, because its
update failed or it missed a night, is not skipped and shows up again. A failed
rollout is reported by the script's notification as well.

It looks at every OpenIPC camera, the canary included, every ten minutes and when
Home Assistant starts, so a new camera needs nothing added here either.

```yaml
- alias: OpenIPC firmware, quiet while within two days
  mode: single
  triggers:
    - trigger: time_pattern
      minutes: "/10"
    - trigger: homeassistant
      event: start
  actions:
    - repeat:
        for_each: >-
          {% set ns = namespace(c=[]) %}
          {% for e in integration_entities('mqtt') | select('match', 'update\.') %}
            {% if (device_attr(device_id(e), 'identifiers') or [])
                     | selectattr(1, 'match', 'openipc_') | list %}
              {% set ns.c = ns.c + [e] %}
            {% endif %}
          {% endfor %}
          {{ ns.c }}
        sequence:
          - variables:
              i: >-
                {{ state_attr(repeat.item, 'installed_version') | string
                   | regex_findall('^nightly-(\\d{8})-') }}
              l: >-
                {{ state_attr(repeat.item, 'latest_version') | string
                   | regex_findall('^nightly-(\\d{8})-') }}
          - if: >-
              {{ is_state(repeat.item, 'on') and i | count == 1 and l | count == 1
                 and (strptime(l[0], '%Y%m%d') - strptime(i[0], '%Y%m%d')).days <= 2 }}
            then:
              - action: update.skip
                target:
                  entity_id: "{{ repeat.item }}"
```

The days are read from the build names (`nightly-YYYYMMDD-...`), so a build of your
own is never skipped. To see the skipped ones, choose **Show skipped updates** from
the menu of **Settings → Updates**. To change the margin, change the `2`.

The script finds each camera's status sensor by its entity id ending in
`firmware_update_status`. If you rename that entity, keep the ending, or the script
sees a refusal or a failure only as a camera that did not come back in time.

#### Without Home Assistant

- **Scheduled updates, spread out.** A cron line on each camera (`crontab -e`) with a
  random delay, so cameras on the same schedule do not all update together:

  ```
  0 3 * * * sleep $((RANDOM % 3600)); sysupgrade -k -r
  ```

  Every camera then installs whatever is newest that night, good or bad. Pinning
  one build, as the script above does, is what keeps a bad nightly off the fleet.

- **Your own mirror.** To serve images from your own server rather than GitHub,
  set it on the camera itself: `sysupgrade --url=http://server/FILE.tgz`, where
  `FILE.tgz` is the same archive the camera would download from the release (for
  most NOR cameras now `openipc.<soc>-nor-<variant>-split.tgz`, see
  [sysupgrade](sysupgrade.md)), or a manifest of your own with `MANIFEST_URL=http://server/manifest.flat sysupgrade
  --build=BUILD` (see [the manifest](nightly-builds-and-bisect.md#the-manifest)). This
  cannot be set over MQTT, on purpose: whoever chooses the image chooses what runs on
  the camera.

### When it does not work

The camera keeps trying, and its log (`logread`) says once per outage why it is not
connected.

| What the log says | What to check |
| --- | --- |
| The login was refused | `mqtt.username` and `mqtt.password` |
| It cannot connect | The address and port, and that the broker is running |
| Nothing answers | A firewall, or an address on another network |
| The login may not receive commands | The broker's access rules: states arrive, commands do not |
| An install was refused | **Firmware update status** gives the reason |
| The build list could not be fetched in time | The camera cannot reach the list of builds; `sysupgrade --list-builds` on the camera shows why. It tries again about an hour later |

Turning `mqtt.enabled` off, or moving to another broker, removes the device from Home
Assistant. If the camera is not connected at that moment, remove the device there by
hand.
