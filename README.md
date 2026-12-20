# readerboard

[![CI](https://github.com/mjaksn/readerboard/actions/workflows/ci.yml/badge.svg)](https://github.com/mjaksn/readerboard/actions/workflows/ci.yml)
[![Release](https://github.com/mjaksn/readerboard/actions/workflows/release.yml/badge.svg)](https://github.com/mjaksn/readerboard/actions/workflows/release.yml)
[![PyPI](https://img.shields.io/pypi/v/readerboard)](https://pypi.org/project/readerboard/)
[![GHCR](https://img.shields.io/badge/ghcr.io-readerboard-blue)](https://github.com/mjaksn/readerboard/pkgs/container/readerboard)
[![Docker Hub](https://img.shields.io/docker/v/mjaksn/readerboard?label=docker%20hub&sort=semver)](https://hub.docker.com/r/mjaksn/readerboard)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/mjaksn/readerboard/blob/main/LICENSE)

An HTTP service that drives a BetaBrite Classic sign, either through a serial cable or
through an Ethernet to RS-232 adapter.

Several sources can share the sign at once. Each registers a named **slot**, and the sign
rotates through the slots that are showing by itself. A slot can be hidden without being
given up, so a message can be taken off the display and put back without being sent again,
unless it was the last one showing. A **variable** is a value that messages call by name,
such as a temperature, and changing it does not blank the sign or restart the message
showing it. An **alert** takes the whole display over until it is released, after which
the rotation resumes, and one that is not urgent can wait for the alert already up to
end rather than replace it.

## What it does

- **Many messages, one sign.** Home Assistant can own `temperature` while a doorbell
  automation owns `doorbell`, without either knowing about the other.
- **The sign does the rotating.** Each message lives in its own sign file and the sign
  cycles them on its own, so rotation costs no serial traffic at all.
- **Live values without a blink.** A message such as `Outside <var:temp><degree>F` calls
  the variable `temp`, and a new value is one small write that the sign shows the next
  time it draws the message, with no blank and no restart. One variable can appear in
  any number of messages, and a value that stops arriving can be made to go stale.
- **Alerts.** Take the display over, optionally with a deadline, then hand it back.
  When one is already up, a new alert can replace it, be refused, or queue behind it,
  and a queued alert is the service's to show when its turn comes, so the caller can
  send it and forget it.
- **It keeps the sign's clock right**, at startup, hourly, and whenever the link comes
  back. That last trigger is the one that matters: a sign returning from a power cut
  does so at no particular minute. The sign is set one minute fast on purpose: the
  protocol has no seconds field, so a sign told the current minute reads behind for the
  rest of it and never ahead, and a minute of lead puts the error on the side that reads
  as a clock being a touch fast rather than most of a minute slow.
- **It does not redraw the sign for nothing.** A write of bytes the sign already holds is
  suppressed, so a source re-sending an unchanged temperature does not make the display
  flicker.
- **It survives restarts and outages.** The registered messages are persisted and pushed
  to the sign again whenever the link returns, so a restart or a power cut leaves the
  rotation intact. A clean stop leaves the sign blank, or showing a message of your
  choosing, so that a sign nothing is driving does not look as though something is; the
  next start puts everything back. A message or a variable write that arrives while the
  sign is unreachable is refused with a 503 rather than silently held, so the caller
  learns it did not land. Deleting or hiding a message, or deleting a variable, is
  accepted and carried out when the link returns. The one exception is a start that had
  to write a new file pool and could not reach the sign: until the sign comes back and
  the pool is written, every change to messages and variables is a 503, since the files
  they would use may not exist yet.
- **Errors are errors.** A dead serial link is a 503 and a message the sign cannot
  render is a 400, each with the reason in the body. Nothing here reports a failure
  under a 200.

## Requirements

- Python 3.11 or newer.
- A BetaBrite Classic, reachable either at a serial device such as `/dev/ttyUSB0` or over
  the network through an Ethernet to RS-232 adapter at `socket://host:port`.
- Either a machine running systemd, for `scripts/install.sh`, or a container runtime, for
  the published image. The service itself runs anywhere Python does; only the installer
  is Linux specific.

## Try it without a sign

`loop://` is pyserial's loopback, so the service will start and serve its API with
nothing attached. From a checkout:

```
pip install -e ".[dev]"
READERBOARD_SERIAL_URL=loop:// READERBOARD_API_KEY=dev-key \
    READERBOARD_STATE_PATH=./state.json \
    python -m readerboard
```

Or without one:

```
docker run --rm -p 5001:5001 \
    -e READERBOARD_SERIAL_URL=loop:// -e READERBOARD_API_KEY=dev-key \
    ghcr.io/mjaksn/readerboard:latest
```

Then open <http://127.0.0.1:5001/docs>.

`loop://` swallows everything written to it, so the service runs but there is
nothing to see. To watch what it would have sent, run it against the sign
simulator in `tools/signsim/` instead:

```
pip install --require-hashes -r tools/signsim/requirements.lock
python scripts/run_with_simulator.py
```

That starts the simulator and the service together, already pointed at each
other, and stops both on Ctrl+C. The simulator decodes each transmission, says
what every byte of it means, and shows what the sign would be holding as a
result. `tools/signsim/README.md` has the details.

## Running it against a real sign

From a checkout, with the sign on a cable or on an Ethernet to RS-232 adapter:

```
pip install -e ".[dev]"
pip install --require-hashes -r tools/apiclient/requirements.lock
python scripts/run_against_a_sign.py --serial-url socket://192.168.2.51:4001
```

That starts the service and the client together, with no simulator. The service
comes up on <http://127.0.0.1:5001> with `/docs` beside it, the client comes up
pointed at that address with the API key already in its box, and the key is
printed in the same window for anything else that needs it. `--no-client` leaves
the client out. Ctrl+C stops everything, and closing the client leaves the
service running.

Both editors carry it as a launch configuration named "readerboard against the
real sign and the client". **The sign's address is an argument in those, not a
setting in a file**, so changing which sign is driven means editing the
Parameters field in PyCharm's run configuration dialog, or `args` in
`.vscode/launch.json`. They also pass `--api-port 5002`, so a second checkout of
this repository on the same machine can run beside them; the launcher checks
that port before it starts anything rather than letting the service bind, fail
and stop after the client has been pointed at whatever else answered.

### Writing the address

It is a pyserial URL, and **there is no slash between the host and the port**.
`socket://192.168.2.51/:4001` looks close enough to right and is not: pyserial
answers it with a bare `TypeError` from deep inside a connection attempt, naming
neither the setting nor the value. The launcher checks the address before it
opens anything and says which part is wrong. The four forms are:

```
socket://192.168.2.51:4001   an Ethernet to RS-232 adapter passing raw TCP
rfc2217://192.168.2.51:23    an adapter speaking the telnet serial protocol
COM3                         a cable on Windows
/dev/ttyUSB0                 a cable on Linux
```

Most adapters pass raw TCP, so try `socket://` first. If the link opens but the
sign shows nothing or shows rubbish, and the adapter answers on port 23, it is
probably negotiating telnet rather than passing bytes through, and `rfc2217://`
is the form that speaks that.

An adapter that drops off the network says nothing as it goes. The service asks
the operating system to give a network link up a minute after the adapter stops
acknowledging what it is sent: on Linux, a minute after the first write it did
not acknowledge. A platform that does not take that option keeps its own default
for it, which can be much longer. An idle link is not probed, because some
adapters answer no TCP keepalive probe, and probing one drops a healthy
connection after every minute of quiet. A write that finds its connection gone
opens a new one and is sent again, so a connection that dropped while the
adapter stayed put costs that request a moment rather than an error, and
everything is then pushed to the sign again, as after any reconnect, in case an
earlier write went down the connection that had died. The service itself only
finds out at its first read or write after the link has gone, and `GET /health`
shows `"connected": false` from then on. A sign with a variable updated every
minute is written to that often. One left alone is written to at the refresh,
every `check_interval_seconds`, which is 15 minutes by default, and a refresh
that lands before the link has gone is buffered like any other write, so on a
quiet sign `link.connected` can stay true for a check interval and a minute
after the adapter has gone. It is still worth a monitor watching, and needs no
key, but a ping of the adapter answers within a minute however quiet the sign
is, and is the better alarm.

### The API key, and config.local.toml

The key is not an argument. A launch configuration is a tracked file and a
command line is a shell history, and anyone holding the key can write to the
sign. It lives in `config.local.toml` at the root of the checkout, which
`.gitignore` covers and which the launcher writes with a generated key the first
time it runs. Given no `--serial-url`, the address is read from there too.

### The first run erases the sign

Writing a memory configuration erases every message on the sign, and the service
writes one whenever it has no record of the configuration already applied. The
first run against a sign this machine has never driven therefore erases it,
which is also the only way to allocate the files it then writes into. Every run
after that reads the record and leaves the sign alone.

That record is `.local-sign-state.json`, and it belongs to this launcher alone.
`scripts/run_with_simulator.py` deletes its own `.local-state.json` on every
launch, because the simulator starts empty every time and the service has to
reconfigure it. If the two shared one file, a simulator session would throw the
sign's record away and the next run against the sign would erase it.

## Installing it properly

Two ways, which do the same job. Pick whichever suits the machine.

### With systemd

```
sudo scripts/install.sh --serial-url socket://192.168.2.51:4001
```

This creates a `readerboard` system user, builds a virtual environment in
`/opt/readerboard`, writes `/etc/readerboard/config.toml` with a freshly generated API key,
and enables the `readerboard` service. It prints the key once, and it can be run again
after pulling a new version: your config file and key are left alone. Left alone means
not updated either. When a release renames or removes a setting, `CHANGELOG.md` says so,
and the file needs that edit before the service will start again; the installer keeps
the file as it is and reports success either way.

`sudo scripts/uninstall.sh` removes the service and the program but keeps your config and
your registered messages, so reinstalling puts the sign back as it was. Add `--purge` to
remove those too.

The unit restarts the service whenever it stops, and gives up after ten failed starts in
five minutes. Almost nothing here fails permanently, which is what makes the exceptions
worth stopping for: a memory pool too big for the sign fails identically every time, and
each attempt puts a read on the wire that stalls a scrolling message. `systemctl status
readerboard` says which failure it was. Once the configuration is fixed, clearing the
give-up and starting it again are two commands, because `reset-failed` clears the counter
and leaves the unit stopped:

```
sudo systemctl reset-failed readerboard
sudo systemctl start readerboard
```

### With Docker

The image is published to both registries on every release, for `linux/amd64`,
`linux/arm64` and `linux/arm/v7`, so a Pi pulls the same tag an x86 server does.

```
docker run -d --name readerboard --restart unless-stopped -p 5001:5001 \
    -e READERBOARD_SERIAL_URL=socket://192.168.2.51:4001 \
    -e READERBOARD_API_KEY=YOUR-KEY \
    -v readerboard-state:/var/lib/readerboard \
    ghcr.io/mjaksn/readerboard:latest
```

`packaging/docker-compose.yml` is the same thing as a Compose file, with the settings
worth knowing about written out beside it, and one difference: it sets
`READERBOARD_PICTURE_COUNT` to 16, so icons are on where the command above leaves them
off. Moving a deployment from one to the other reallocates the sign on its first start,
which erases every message on it.

The volume is what matters here. The registered messages are persisted to
`/var/lib/readerboard`, and without it the sign comes back empty after a restart rather
than putting back what was on it.

Every setting is available as an environment variable, so no config file is needed. Mount
one at `/etc/readerboard/config.toml` if you would rather have it, in the format
`packaging/config.example.toml` documents; the environment still wins over the file.

Some container managers clean their form fields before saving them, and Unraid's template
editor is one: it strips `<` and `>`, so `READERBOARD_EXIT_MESSAGE=<red>OFFLINE` reaches
the service as `redOFFLINE`, with nothing to say so. Put a setting that needs markup in
the file instead, and remove its variable from the form entirely rather than emptying it,
because a variable left there still wins over the file. The container runs as uid 10001,
so the file has to be readable by it; a file holding no API key can be mode 0644.

For a sign on a cable rather than on the network, the container needs the device passed
in and needs to be in the group that owns it. The group has to be given as a number,
because the container has no `/etc/group` entry for the host's `dialout`:

```
stat -c '%G %g' /dev/ttyUSB0        # 20 on Debian and Raspberry Pi OS, 18 on Fedora
docker run ... --device /dev/ttyUSB0 --group-add 20 \
    -e READERBOARD_SERIAL_URL=/dev/ttyUSB0 ...
```

## Using it

Every write needs an `X-API-Key` header, and so does `GET /sign/information`,
which asks the sign a question rather than reading the service's own record. The
service's other reads and `GET /health` do not. In the Swagger UI at `/docs`, the
**Authorize** button puts it in once for the whole page.

Register a message:

```
curl -X PUT http://localhost:5001/slots/temperature \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "<green>18.4<degree> <red><time>", "display_mode": "HOLD"}'
```

Register a second one and the sign rotates between them:

```
curl -X PUT http://localhost:5001/slots/doorbell \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "<amber>Someone at the door", "ttl_seconds": 300}'
```

Take a message off the display without giving up its slot, and put it back later:

```
curl -X PUT http://localhost:5001/slots/doorbell/active \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"active": false}'
```

A hidden message keeps its slot, its place in the order and its text, so showing it again
takes `{"active": true}` and no copy of what it said. Hiding or showing one is a single run
sequence write. That does disturb the display briefly, but far less than rewriting a
message does: enough less that it is easy to miss unless you are watching for it on a
static screen. The exception is the last message showing: its file is emptied as it goes,
because a sign whose run sequence names nothing freezes on what it was drawing, so
putting that one back costs the text as well as the sequence.

`active` is a field on the message endpoint too, where leaving it out is the point: a
source re-sending the same content every few minutes says nothing about it and so cannot
switch back on something that was deliberately hidden. Sending it moves the message.

A `ttl_seconds` can hide a message instead of deleting it, which suits anything that comes
back later, such as a bin day or a school notice:

```
curl -X PUT http://localhost:5001/slots/bins \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "<green>BINS OUT TONIGHT", "ttl_seconds": 43200,
          "delete_on_expiry": false}'
```

Put those together and a recurring notification is one call per event, sent in the same
shape every time. This shows the alarm's state for a minute whenever it changes, then takes
it off the rotation until the next one:

```
curl -X PUT http://localhost:5001/slots/alarm \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "<red>ALARM NOW <var:arm_state>", "ttl_seconds": 60,
          "delete_on_expiry": false, "active": true}'
```

The deadline clears itself as it hides the message, so each event gets a fresh minute
rather than the message vanishing again on a deadline the last one left behind.

Show a live value. Create the variable first, then a message that calls it:

```
curl -X PUT http://localhost:5001/variables/temp \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"value": "72", "ttl_seconds": 1800, "stale_value": "--"}'

curl -X PUT http://localhost:5001/slots/weather \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "Outside <var:temp><degree>F", "display_mode": "ROTATE"}'
```

From then on only the variable needs writing, and the message picks each new value up
on its next pass across the sign.

Take the sign over for thirty seconds:

```
curl -X POST http://localhost:5001/alerts \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "<red><flash_on>SMOKE ALARM", "ttl_seconds": 30}'
```

Or show something for a minute once whatever alert is up has finished, and drop it if
that has not happened within the hour:

```
curl -X POST http://localhost:5001/alerts \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"message": "PARCEL AT THE DOOR", "ttl_seconds": 60,
          "if_active": "queue", "key": "parcel", "max_wait_seconds": 3600}'
```

The answer says whether it is `showing` or `waiting`. Sending it again with the same
`key` while it waits updates it where it stands rather than queueing a second copy, and
`DELETE /alerts/queue/parcel` cancels it. `DELETE /alerts` releases the alert that is up
and lets the next one through; add `?clear_queue=true` to cancel the waiting ones too
and have the rotation back.

Make a noise, which is worth pairing with an alert if the sign is somewhere nobody
is watching it:

```
curl -X POST http://localhost:5001/sign/command \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"command": "SOUND", "parameter": "BEEPS"}'
```

`BEEPS` is three short beeps and `TONE` is one continuous tone of about two seconds.
Those are the only two sounds there are: the sign has a fixed-pitch buzzer, so there
is no pitch or volume to choose.

Silence it with `{"command": "SPEAKER", "parameter": "OFF"}`, and turn it back on with
`ON`. That is a real mute: `SOUND` is still accepted and makes no noise. The setting
lives on the sign and survives a restart, so it is also the first thing to check if
`SOUND` ever seems to do nothing.

The full API is at `/docs`. Every markup token, value token, display mode and
control command is listed by the `/enumerations` reads there, which answer at
request time rather than being frozen into the description.

### Writing messages

A message is plain text plus tokens written as `<name>`: `<green>18.4<degree>` is a
colour change, a number, and a degree symbol. `GET /enumerations/markup-tokens` lists
them all.

Text is encoded against the sign's own character table rather than as UTF-8, so `café`
displays correctly. A character the sign cannot render is rejected with a 400, as is an
unknown token: a write is told what the sign would have made of it rather than being
shown something it did not ask for.

### Live values: variables

A variable lives in a small file of its own on the sign, and a message or an alert
calls it with `<var:name>`. Writing a new value rewrites that file and nothing else,
which the sign takes without blanking, so a message showing a temperature or a count can
change every minute and never restart. In a scrolling mode the new value appears on the
message's next pass. An alert carrying a live wind speed works the same way, and keeps
the sign while the number changes.

A few things are worth knowing, all of them measured on the sign:

- **Create the variable before a message calls it.** A message or an alert naming a
  variable that does not exist is refused with a 400, and a variable that a message, the
  alert or an alert waiting its turn still calls cannot be deleted: that is a 409 naming
  what calls it.
- **Formatting in a value carries on after it.** A value of `<red>DOWN` turns the rest
  of the message red as well, and so does a character set or a speed. If the text after
  the call matters, set it again in the message after the call.
- **A value takes the message markup, less two tokens.** `<week_day>` draws as a literal
  `9` from inside a variable, and a variable cannot call another. `GET
  /enumerations/value-tokens` lists what is allowed.
- **Keep a changing number from pushing the text around it.** With the sign's usual
  proportional spacing, `11` and `88` are different widths and the text after them moves.
  Put `<fixed_width>` in the message before the call and send values of the same length.
  Fixed width also left-justifies the line.
- **A value that stops arriving can go stale.** Give a `ttl_seconds` and a `stale_value`
  such as `--`, and once the time passes without a new value the sign shows the stale
  value instead. The variable itself stays, since messages call it.
- **A value that does not fit is refused.** Each holds `variable_capacity` bytes after
  rendering, 32 by default. The sign does not cut an overlong value short, it empties it,
  so the service refuses one rather than send it.

A Home Assistant `rest_command` that keeps a sensor on the sign:

```yaml
rest_command:
  sign_temperature:
    url: http://readerboard.local:5001/variables/temp
    method: put
    headers:
      X-API-Key: !secret readerboard_key
    content_type: application/json
    payload: '{"value": "{{ value }}", "ttl_seconds": 1800, "stale_value": "--"}'
```

Call it from an automation triggered by the sensor, with the reading as `value`:

```yaml
actions:
  - action: rest_command.sign_temperature
    data:
      value: "{{ states('sensor.outside_temperature') | round(0) | int }}"
```

### Icons

A message can draw one of 148 built-in bitmaps where a tag sits. `<icon:sun> FINE`
puts a sun in front of the word, and `<icon:lock:red>` retints an icon that is drawn
in a single ink; the colour words are the colour tokens' own, down to `dimred` and
`dimgreen`, so a message that can say `<red>` needs no second spelling. An icon
drawn in its own colours, such as the sun, takes no tint and asking for one is
refused rather than ignored. `GET /enumerations/icons` lists every icon with its
group, its width and whether it takes a tint, `GET /enumerations/icon-tints` lists
the colours a tint may name, and `GET /enumerations/icons/bitmaps` gives the dots
each icon is drawn with and the colour of each, for anything that wants to show
the icons rather than only name them.

Icons are off until `picture_count` is set, because each one on the sign needs a
picture file of its own and allocating those reallocates the sign's memory, which
erases every message on it. Set it once, alongside the other pool settings, and
16 is a comfortable number.

Four things are worth knowing, and the first is the one that decides how to use them:

- **An icon is not a live value.** Every write to a picture file blanks the display
  and restarts a scrolling message. A weather slot stepping from sun to cloud to rain
  pays that each time it lands on an icon the sign is not already holding. Something
  that changes every minute belongs in a variable, which costs no blank at all.
- **The pool is smaller than the library, and that is the design.** A picture file is
  claimed by whichever icon a message calls, and kept after its last caller goes, so a
  source alternating between two icons costs nothing after the first write. When every
  file is holding an icon something still calls and a new one is asked for, the write
  is refused with a 409. `GET /health` reports pictures used against pictures total,
  and a full pool is the resting state rather than a warning.
- **A tint makes a second picture.** `<icon:check:green>` and `<icon:check:red>` are
  two bitmaps and take two files.
- **An icon can be parted from its word.** A line too wide for the display breaks onto
  a second page in HOLD, and the last word can arrive there without the icon labelling
  it. The service cannot warn about this: it would have to know the width of the sign's
  proportional font.

### Recovering a sign that has stopped responding

A sign mounted out of reach can wedge: a stray bit corrupts what its decoder is
showing, it stops responding to writes, and there is no power switch within reach.
There are two recoveries, and they are not interchangeable. Try the gentle one first.

**A soft reset restarts the sign and erases nothing.** The sign runs the same power-up
diagnostics it runs when you plug it in, then carries on showing what it was showing.
Its memory, its file table and its messages all survive; this was verified on the sign
by reading them back either side of a reset.

```
curl -X POST http://localhost:5001/sign/command \
     -H 'X-API-Key: YOUR-KEY' -H 'Content-Type: application/json' \
     -d '{"command": "SOFT_RESET"}'
```

The call waits out the diagnostics before answering, so a 204 means the sign is
listening again rather than that the bytes went out.

**`POST /sign/reboot` is the escalation, and it is destructive.** It clears the sign
outright, waits for it to restart, then re-pushes every message and the run sequence
from the service's own record, so the display still comes back to what it was. The one
exception is a reboot after a start that changed the pool settings and could not reach
the sign: it writes that new pool, which empties the record as changing the pool always
does, so every source has to send its messages again.

```
curl -X POST http://localhost:5001/sign/reboot -H 'X-API-Key: YOUR-KEY'
```

Reach for it only when a soft reset was not enough. The sign is blank for twelve seconds
or more while it resets, longer with a lot of messages to put back. Neither is a way to
clear messages: `DELETE /slots` does that without resetting anything. The client
fronts the reboot with a warning-coloured confirmation for the same reason.

## How it handles what is written to the sign

Each kind of thing a caller can write takes its own path through the service, and
every one of those paths ends at the same place: the controller, which holds the one
lock on the link, sends from one writer thread, and declines to send a sign file the
bytes it was last sent. The first section below is the whole service on one page. The
next four follow messages, variables and alerts from the request down to the files on
the sign, then come the sign's own commands, the clock and the reboot, then the path
every write takes, and last how the service keeps the sign in step with its record.

Three things hold throughout. A body that is not valid JSON is a 422 straight away.
After that, writes and `GET /sign/information` check the key: a 503 when none is
configured, then a 401 for a wrong or missing one. A request of the wrong shape, such
as an empty message, an unknown display mode, a slot key the path does not allow or
`max_wait_seconds` without `queue`, is then a 422 before anything reaches the services.
And "marked out of step" means the service knows the sign may not match its record:
`GET /health` reports `sign_in_sync` false and a `degraded` status until a refresh, a
reboot or a restart has written everything again.

### The big picture

```mermaid
flowchart TD
    CALLER["Home Assistant, scripts,<br/>the readerboard client"] --> AUTH{"API key?<br/>writes and<br/>GET /sign/information"}
    AUTH -->|"wrong or missing"| E401["401"]
    AUTH -->|"none configured,<br/>checked first"| E503K["503"]

    subgraph API["HTTP API"]
        SLOTS["/slots<br/>messages"]
        VARS["/variables<br/>live values"]
        ALERTS["/alerts<br/>takeovers, queue"]
        SIGNR["/sign<br/>command, sync-clock,<br/>information, reboot"]
    end
    AUTH -->|"matches, or a read<br/>that needs no key"| SLOTS & VARS & ALERTS & SIGNR

    BG["Background loops<br/>sweep every 1 s, refresh every 15 min,<br/>clock hourly, reconnect watcher"]

    REG["SlotRegistry<br/>slots, variables, picture files,<br/>run sequence"]
    AL["AlertService<br/>priority file and queue"]
    CK["ClockService<br/>time set 1 min ahead"]
    CMD["commands.build<br/>one of 6 commands"]
    SHARED[("markup.render, the Layout<br/>file pools and the state file")]

    SLOTS & VARS --> REG
    ALERTS --> AL
    SIGNR --> CK & REG & AL
    SIGNR -->|"builds the command with"| CMD
    BG --> REG & AL & CK
    AL -->|"renders through,<br/>registry lock first"| REG
    REG -->|"lifts the alert<br/>for picture writes"| AL
    REG --- SHARED
    AL ---|"state file only"| SHARED

    CTRL["SignController<br/>one lock, one writer thread,<br/>skips a write of the bytes last sent"]
    REG & AL & CK --> CTRL
    SIGNR -->|"command bytes,<br/>information read"| CTRL
    CTRL --> TRANS["SerialTransport<br/>serial cable, socket://,<br/>rfc2217://, loop://"]
    TRANS --> SIGN["BetaBrite sign<br/>TEXT files A, B, C... one per slot<br/>STRING files a, b, c... one per variable<br/>picture files, one per icon and tint<br/>priority file 0, where an alert covers everything<br/>run sequence, which TEXT files rotate<br/>special functions: clock, speaker, reset, memory"]
```

By default there are 8 slots and 8 variables, and no picture files: icons stay off
until `picture_count` is raised, which reallocates the sign and clears it.

### Writing a message: `PUT /slots/{key}`

```mermaid
flowchart TD
    A["PUT /slots/{key}<br/>message, display_mode, order, ttl_seconds,<br/>delete_on_expiry, active, source"] --> LOCK["Take the registry lock"]
    LOCK --> OWED{"Pool write owed<br/>from startup?"}
    OWED -->|"yes"| E503A["503 sign not restored"]
    OWED -->|"no"| ANY{"Any icon tags?"}
    ANY -->|"no"| RENDER
    ANY -->|"yes"| ICONS["Take the next icon tag in the message"]

    ICONS --> IC1{"Known icon and tint,<br/>icons switched on?"}
    IC1 -->|"no"| E400A["400"]
    IC1 -->|"yes"| IC2{"Already has<br/>a picture file?"}
    IC2 -->|"no"| IC3{"A free<br/>picture file?"}
    IC3 -->|"yes"| CLAIM["Claim it"]
    IC3 -->|"no"| IC4{"An idle<br/>picture?"}
    IC4 -->|"no"| E409A["409 picture files full"]
    IC4 -->|"yes"| EVICT["Evict the idle picture claimed longest ago<br/>and claim its file. Idle means no slot, hidden<br/>or not, and not the alert calls it. This slot's<br/>old text does not count as calling one,<br/>and the icons this message calls<br/>are never evicted."]
    IC2 -->|"yes"| MORE
    CLAIM --> MORE
    EVICT --> MORE
    MORE{"More icon tags?"}
    MORE -->|"yes"| ICONS
    MORE -->|"no"| RENDER

    RENDER["Render the markup strictly<br/>text to the sign's charset, tokens to control codes,<br/>var tag to a call of its STRING file,<br/>icon tag to a call of its picture file"]
    RENDER --> R1{"Renders?"}
    R1 -->|"unknown token, bad character,<br/>unknown variable, variables off"| E400B["400"]
    R1 -->|"yes"| SIZE{"Fits slot_capacity?<br/>256 bytes by default"}
    SIZE -->|"no"| E400C["400 message too long"]
    SIZE -->|"yes"| FILE{"TEXT file for this key?<br/>its own, or a free one"}
    FILE -->|"none free"| E409B["409 all slots in use"]
    FILE -->|"yes"| NEWPIC{"Any pictures<br/>newly claimed?"}
    NEWPIC -->|"yes"| LIFT["Lift any alert off the priority file,<br/>draw the pictures, put the alert back<br/>unless its deadline passed meanwhile"]
    NEWPIC -->|"no"| ACTIVE
    LIFT --> ACTIVE
    LIFT -.->|"sign unreachable"| LIFTFAIL["Free a new file, give the claimed<br/>pictures back. Marked out of step if an<br/>evicted picture was handed back after<br/>a picture write had started."] --> E503C["503"]

    ACTIVE{"Showing or hidden?"}
    ACTIVE -->|"was showing, now hidden"| SEQFIRST["Write the run sequence without it"] --> HIDEA["Hide its file"] --> SAVE
    ACTIVE -->|"showing"| WRITE["Write the TEXT file<br/>with its display mode"] --> CHANGED
    ACTIVE -->|"hidden"| HIDEB["Hide its file"] --> CHANGED
    CHANGED{"New slot, or showing<br/>or order changed?"}
    CHANGED -->|"yes"| SEQ["Write the run sequence<br/>showing slots, by order then key"] --> SAVE
    CHANGED -->|"no"| SAVE
    SAVE["Save the state file"] --> OK["200 slot"]

    WRITE & SEQ & SEQFIRST & HIDEA & HIDEB -.->|"sign unreachable"| ROLLBACK["Put the record back, free a new file,<br/>give the claimed pictures back,<br/>mark the sign out of step"] --> E503B["503"]
```

`active` resolves to what was sent, else to what the slot was, and a new slot shows.
Hiding a file leaves its text in place while any other slot is showing, so showing it
again is one run sequence write. When nothing else is showing it is blanked instead,
because a sign given an empty run sequence freezes on what it was drawing.

### The rest of a slot's life

Each request here is a 503 while a pool write is owed from startup, checked before
anything else. The sweep waits for the pool instead.

**Showing or hiding without resending: `PUT /slots/{key}/active`**

```mermaid
flowchart TD
    SA["active true or false"] --> SA1{"Slot exists?"}
    SA1 -->|"no"| SA404["404"]
    SA1 -->|"already that way"| SAOK["200, nothing sent"]
    SA1 -->|"show"| SA2["Write its TEXT file, skipped when it<br/>is the bytes last sent, then the run sequence"]
    SA2 -.->|"sign unreachable"| SA503["Stays hidden, 503"]
    SA2 --> SAOK2["Save, 200"]
    SA1 -->|"hide"| SA3["Run sequence without it, then hide its file"]
    SA3 -.->|"sign unreachable"| SADIRTY["Accepted anyway, marked out of step"]
    SA3 --> SAOK2
    SADIRTY --> SAOK2
```

**Giving slots up: `DELETE /slots/{key}` and `DELETE /slots`**

```mermaid
flowchart TD
    D0{"DELETE /slots/{key}:<br/>slot exists?"} -->|"no"| D404["404"]
    D0 -->|"yes"| D1["Forget the slot, or every slot,<br/>and free the TEXT files"]
    DALL["DELETE /slots"] --> D1
    D1 --> D2["Write the run sequence without them"]
    D2 --> D3["Blank the freed files, so a frozen sign clears<br/>and the next owner's first write is not skipped"]
    D3 --> D204["204"]
    D2 & D3 -.->|"sign unreachable"| DDIRTY["Accepted, marked out of step"] --> D204
```

**A slot's deadline: the sweep loop, once `ttl_seconds` has passed**

```mermaid
flowchart TD
    X1{"delete_on_expiry?"}
    X1 -->|"true, the default"| X2["Drop the slot and free its file"]
    X1 -->|"false"| X3["Keep it, mark it hidden,<br/>clear its deadline"]
    X2 --> X4["Run sequence, then blank dropped files<br/>and hide kept ones"]
    X3 --> X4
    X4 -.->|"sign unreachable"| XDIRTY["Marked out of step"]
```

### Variables

**Setting a value: `PUT /variables/{name}`**

```mermaid
flowchart TD
    V["PUT /variables/{name}<br/>value, ttl_seconds, stale_value, source"] --> V0{"variable_count<br/>above 0?"}
    V0 -->|"no"| V400A["400 variables switched off"]
    V0 -->|"yes"| V1["Render value and stale_value strictly:<br/>no week_day token, no var or icon calls"]
    V1 -->|"bad markup"| V400B["400"]
    V1 --> V2{"Both fit<br/>variable_capacity?"}
    V2 -->|"no, over 32 bytes by default"| V400C["400 too long,<br/>since the sign empties an overlong value"]
    V2 -->|"yes"| VL["Take the registry lock"] --> VO{"Pool write owed?"}
    VO -->|"yes"| V503A["503"]
    VO -->|"no"| V3{"STRING file for this name?<br/>its own, or a free one"}
    V3 -->|"none free"| V409["409 all variables in use"]
    V3 -->|"yes"| V4["Write the STRING file"]
    V4 -.->|"sign unreachable"| V503B["Record put back, 503"]
    V4 --> V5["Save the state file"] --> V200["200"]
```

Every message and alert calling the variable shows the new value on its next pass,
with no blank and no restart.

**Deleting one: `DELETE /variables/{name}`**

```mermaid
flowchart TD
    DV["DELETE /variables/{name}"] --> DVO{"Pool write owed?"}
    DVO -->|"yes"| DV503["503"]
    DVO -->|"no"| DV1{"Exists?"}
    DV1 -->|"no"| DV404["404"]
    DV1 -->|"yes"| DV2{"Called by a slot,<br/>the alert or a waiting alert?"}
    DV2 -->|"yes"| DV409["409 naming what calls it"]
    DV2 -->|"no"| DV3["Free the file, write it empty"]
    DV3 -.->|"sign unreachable"| DVDIRTY["Accepted, marked out of step"]
    DV3 --> DV204["204"]
    DVDIRTY --> DV204
```

**Going stale: the sweep loop, once `ttl_seconds` has passed**

```mermaid
flowchart TD
    SW{"Pool write owed?"} -->|"yes"| SWWAIT["Wait for the pool"]
    SW -->|"no"| SW1["Mark it stale, clear the deadline,<br/>write stale_value into its STRING file"]
    SW1 --> SW2["The variable stays, because messages call it"]
    SW1 -.->|"sign unreachable"| SWDIRTY["Marked out of step"]
```

### Alerts

**Raising one: `POST /alerts`**

`if_active` decides what happens when an alert is already up: `replace`, the default,
takes the sign from it, `fail` is refused, and `queue` waits its turn, which the next
chart follows. An alert holds the sign while it is up and not past its deadline, and
for `fail` and `queue` an alert waiting in the queue holds it too.

```mermaid
flowchart TD
    A["POST /alerts<br/>message, display_mode, ttl_seconds,<br/>if_active, key, max_wait_seconds"] --> IA{"if_active queue,<br/>and the sign held?"}
    IA -->|"yes"| QUEUE["Queued: see the next chart"]
    IA -->|"no"| SHOW["Take the registry lock"]
    SHOW --> SO{"Pool write owed?"}
    SO -->|"yes"| S503["503"]
    SO -->|"no"| SC["Claim picture files for its icons,<br/>as for a message"]
    SC -->|"refused"| SERR["400 bad icon,<br/>409 picture files full"]
    SC --> SL["Take the alert lock"] --> F{"Sign held?"}
    F -->|"held, and fail"| F409["409 alert already active,<br/>claims given back"]
    F -->|"held, and queue:<br/>taken since the check"| QUEUE
    F -->|"not held, or replace"| RS{"Renders, and fits<br/>the 125 byte priority file?"}
    RS -->|"no"| R400["400 bad markup, unknown<br/>variable, or too long"]
    RS -->|"yes"| NP{"New pictures<br/>to draw?"}
    NP -->|"yes"| REL["Release the priority file, then draw<br/>the pictures, because the sign drops<br/>a picture written under an alert"]
    NP -->|"no"| WP
    REL --> WP["Write the priority file,<br/>which covers the whole display"]
    WP --> REC["Record it as the alert, save"] --> S200["200 showing"]
    REL -.->|"release fails"| RFAIL["Give the claims back"] --> W503["503"]
    WP -.->|"drawing or writing fails"| WFAIL["Give the pictures back, put back<br/>an alert that was lifted for them"] --> W503
```

**Queuing one: `if_active` queue while the sign is held**

```mermaid
flowchart TD
    QC["Check it without claiming pictures,<br/>even while a pool write is owed"]
    QC -->|"refused"| QERR["400 bad markup, unknown variable or icon,<br/>icons or variables off;<br/>409 more icons than picture files"]
    QC --> QS{"Fits the 125 byte<br/>priority file?"}
    QS -->|"no"| Q400["400 alert too long"]
    QS -->|"yes"| QK{"Same key<br/>already waiting?"}
    QK -->|"yes"| QU["Update it where it stands"] --> QW["200 waiting, with its position"]
    QK -->|"no"| QF{"Room in the queue?<br/>alert_queue_limit, 10 by default"}
    QF -->|"no"| Q409["409 queue full"]
    QF -->|"yes"| QA["Join the back of the queue, save.<br/>Its ttl_seconds counts from<br/>when it takes the sign."] --> QW
```

**Ending one: `DELETE /alerts` and the alert's own deadline**

```mermaid
flowchart TD
    E1["DELETE /alerts"] --> EQ{"An alert up, others waiting,<br/>and clear_queue not sent?"}
    E2["Sweep loop:<br/>its ttl_seconds has passed"] --> EQ2{"Others waiting?"}
    EQ -->|"yes"| HAND
    EQ2 -->|"yes"| HAND["Write the next waiting alert straight over it,<br/>so no rotation shows in between.<br/>One that brings a new picture hands the sign<br/>back first, so the rotation shows briefly."]
    HAND -->|"it went up"| DONE204["204 for DELETE /alerts"]
    HAND -->|"refused for itself: too long, bad markup,<br/>unknown variable, picture files full"| DROP["Drop it with a warning, try the next"] --> HAND
    HAND -->|"every one dropped"| RELEASE
    HAND -->|"sign unreachable or pool write owed:<br/>it keeps its place"| RELEASE
    EQ2 -->|"no"| RELEASE
    RELEASE["Release: a bare write to file 0,<br/>the sign goes back to its run sequence by itself"]
    RELEASE -->|"for DELETE /alerts"| DONE204
    RELEASE -.->|"release fails,<br/>DELETE /alerts"| REL503["503"]
    RELEASE -.->|"release fails,<br/>sweep"| RELLOG["Logged, tried again next sweep"]
    EQ -->|"no"| REL1["Release, emptying the queue too if clear_queue<br/>was sent, then put the next waiting alert up at once"] --> DONE204
    REL1 -.->|"release fails"| REL503B["503, queue left as it was"]
```

**The queue in the background**

```mermaid
flowchart TD
    E3["Sweep loop, every 1 s"] --> E4["Drop waiting alerts past max_wait_seconds"]
    E4 --> E5{"Nothing holds the sign, link up,<br/>no pool write owed, alerts waiting?"}
    E5 -->|"yes"| PROMOTE["Put the head of the queue up,<br/>dropping any refused for itself"]
    E5 -->|"no"| WAIT["Try again next sweep"]
    C1["DELETE /alerts/queue"] --> C2["Cancel every waiting alert, 204"]
    C3["DELETE /alerts/queue/{key}"] --> C4{"Waiting under that key?"}
    C4 -->|"no"| C404["404"]
    C4 -->|"yes"| C5["Cancel it, 204"]
```

### The sign itself

The waits that hold the lock while the sign cannot listen apply only when
`settle_delays_enabled` is on. It is on by default, and the simulator launcher turns it off.

**Control commands: `POST /sign/command`**

```mermaid
flowchart TD
    C1["command, parameter"] --> C2{"One of the six?"}
    C2 -->|"no, or a bad parameter"| C400["400"]
    C2 -->|"SET_TIME, SET_DAY_OF_WEEK, SET_TIME_FORMAT,<br/>SPEAKER, SOUND, SOFT_RESET"| C3["Send the special function,<br/>never skipped as unchanged"]
    C3 -.->|"sign unreachable"| C503["503"]
    C3 --> C4["Keep the lock while the sign cannot listen:<br/>SOFT_RESET 10 s, SOUND 3 s"] --> C204["204, the sign is listening again"]
```

**The clock**

```mermaid
flowchart TD
    K0["Every clock_sync_interval_seconds (an hour),<br/>every reconnect, and at startup once the<br/>restore has reached the sign; all only<br/>when clock_sync_enabled, on by default"] --> K1
    KP["POST /sign/sync-clock"] --> K1
    K1["Now plus 1 minute, in the configured time zone<br/>or the host's own, since the protocol<br/>has no seconds field"]
    K1 --> K2["Set Time HHMM, then Set Day of Week"]
    K2 -->|"from the route"| K3["200 synced_at"]
    K2 -.->|"sign unreachable, from the route"| K503["503"]
    K2 -.->|"sign unreachable, in the background"| KLOG["Logged as a warning"]
```

**Asking the sign: `GET /sign/information`**

```mermaid
flowchart TD
    I1["Read the general information function,<br/>holding the lock until the whole reply is in"] --> I2{"Complete reply<br/>within 3 s that parses?"}
    I2 -->|"no, or the write failed"| I503["503"]
    I2 -->|"yes"| I200["200 firmware, clock, speaker,<br/>memory total and free"]
```

**Recovering a wedged sign: `POST /sign/reboot`**

```mermaid
flowchart TD
    B1["Ask the sign its memory pool size,<br/>assume 5482 bytes if it does<br/>not answer clearly"] --> B2{"Configuration fits?"}
    B2 -->|"no"| B409["409, nothing written"]
    B2 -->|"yes"| BO{"Pool write still<br/>owed from startup?"}
    BO -->|"yes"| BF["Write that pool and rewrite everything,<br/>the restore startup could not finish.<br/>A changed pool empties the record,<br/>so sources send their messages again."] --> B6
    BF -.->|"sign unreachable"| BF503["503, the restore stays owed"]
    BO -->|"no"| B3["Save reallocation_pending"]
    B3 --> B4["Clear memory, wait 2 s, write the memory<br/>configuration, wait 10 s. This erases every<br/>file on the sign. Sent again from the clear<br/>once if the link reopened in between."]
    B4 -.->|"sign unreachable"| B503["503, reallocation_pending stays saved,<br/>so the next start writes the pool"]
    B4 --> B5["Rewrite everything from the record:<br/>pictures, variables, slots, run sequence"]
    B5 -.->|"sign unreachable"| B503B["503, marked out of step"]
    B5 --> B6["Re-assert the alert, or release the priority<br/>file, unless the rewrite already put it back"] --> B204["204"]
    B6 -.->|"sign unreachable"| B6503["503"]
```

### Every write on its way to the sign

```mermaid
flowchart TD
    W["A write from a service<br/>TEXT, STRING, picture, priority file, run sequence"] --> FORCED{"Forced?"}
    FORCED -->|"yes: putting an alert back, the exit write,<br/>priority writes while in doubt"| LOCK
    FORCED -->|"no"| CACHE{"The bytes this file<br/>was last sent?"}
    CACHE -->|"yes"| SKIP["Skipped: nothing sent, no flicker"]
    CACHE -->|"no"| LOCK["The controller lock,<br/>one conversation with the sign at a time"]
    SP["Special functions, memory configuration, reads"] --> LOCK
    LOCK --> FRAME["Frame the packet:<br/>6 NULs, SOH, type ^, address 00, STX,<br/>command, label, data, EOT"]
    FRAME --> THREAD["The single sign writer thread,<br/>which keeps writes in order"]
    THREAD --> OPEN{"Link open?"}
    OPEN -->|"no"| FAIL
    OPEN -->|"yes"| WR{"Write<br/>succeeded?"}
    WR -->|"yes"| DONE["Pause inter_packet_delay, 0.25 s by default,<br/>still holding the lock. A file write then<br/>remembers what it sent."]
    WR -->|"failed on an open link"| REOPEN["Reopen at once and send again"]
    REOPEN -->|"sent"| REPAIR["Forget what the sign was sent,<br/>re-push everything in the background,<br/>as after any reconnect"] --> DONE
    REOPEN -->|"failed"| FAIL["Forget what the sign was sent,<br/>raise TransportError"]
    FAIL --> CALLER{"What was the write for?"}
    CALLER -->|"adding or changing content, hiding through<br/>PUT /slots, an alert, a release, a command,<br/>a clock sync from the route, a read, a reboot"| E503["503. A content write puts its record<br/>back, and a failed PUT /slots also<br/>marks the sign out of step."]
    CALLER -->|"an alert's deadline, a waiting alert going up,<br/>a refresh, the startup or reconnect rewrite,<br/>a background clock sync"| LOGGED["Logged, at debug for the refresh timer<br/>and as a warning or error otherwise.<br/>Tried again at the next sweep,<br/>refresh or reconnect."]
    CALLER -->|"hiding through PUT /slots/{key}/active,<br/>deleting one slot, every slot or a variable,<br/>a message or variable deadline"| DIRTY["Accepted, marked out of step"]
```

### Keeping the sign in step

**Startup**

```mermaid
flowchart TD
    S1["Load the state file and open the link.<br/>A link that will not open is not fatal."] --> S2{"Pool settings changed,<br/>or reallocation_pending?"}
    S2 -->|"yes"| S3["Ask the sign its pool size,<br/>assume 5482 bytes if it does<br/>not answer clearly"]
    S3 --> S4{"Fits?"}
    S4 -->|"no"| S5["Refuse to start"]
    S4 -->|"yes"| S6["Clear memory and write the configuration.<br/>This erases the sign. Changed settings<br/>also empty the record."]
    S6 -.->|"sign unreachable"| S7["Restore owed: anything that needs the<br/>sign's files, a message, a variable or an<br/>alert going up, is a 503 until a reconnect<br/>or a reboot finishes it"] --> S11
    S2 -->|"no"| S8
    S6 --> S8["Rewrite everything:<br/>pictures, variables, slots, run sequence"]
    S8 -.->|"sign unreachable"| S11
    S8 --> S9["Put the recorded alert back,<br/>or release the priority file"] --> S10["Sync the clock,<br/>if clock_sync_enabled"] --> S11["Register the reconnect hooks, then start<br/>the sweep and refresh loops, and the clock<br/>loop if clock_sync_enabled. The link<br/>watcher has run since the link opened."]
    S9 -.->|"sign unreachable"| S11
```

**The refresh loop, every `check_interval_seconds` (15 min by default)**

```mermaid
flowchart TD
    F0{"Pool write owed?"} -->|"yes"| F00["Skipped until a reconnect<br/>or a reboot finishes it"]
    F0 -->|"no"| F1{"Any reason<br/>not to ask?"}
    F1 -->|"no"| F2["Read one picture file back"]
    F1 -->|"marked out of step, no pictures to ask about,<br/>a picture not yet written or just reclaimed,<br/>the link down, a read unanswered in the last 15 min"| F4
    F2 -->|"it still holds its bitmap"| F3["Nothing rewritten"]
    F2 -->|"empty, unreadable<br/>or no answer"| F4["Forget what the sign was sent,<br/>rewrite everything"]
    F4 --> F5["Re-assert the alert, or release the<br/>priority file, unless the rewrite already<br/>put it back and no priority write is in doubt"]
    F4 -.->|"sign unreachable"| F8["Logged at debug,<br/>tried at the next interval or reconnect"]
    F3 --> F6{"A priority write in doubt? Such as<br/>the first refresh after a start<br/>with blank_on_exit on"}
    F6 -->|"yes"| F7["Re-assert the alert,<br/>or release the priority file"]
```

**The link comes back**

```mermaid
flowchart TD
    N1["Forget what the sign was sent, sync the clock<br/>if clock_sync_enabled, and allow a picture<br/>read again even if one went unanswered"] --> N2{"Restore owed?"}
    N2 -->|"yes"| N3{"Ask the pool size:<br/>fits?"}
    N3 -->|"yes"| N5["Write the pool, rewrite everything,<br/>restore the alert"]
    N3 -->|"no"| N6["Logged at ERROR. A takeover nobody recorded<br/>is released. The restore stays owed, and writes<br/>that need the sign's files stay a 503, until the<br/>sign reports room or stops answering the question,<br/>or the pool is made smaller and the service restarted."]
    N2 -->|"no"| N4["Rewrite everything, then re-assert the alert,<br/>or release the priority file, unless the rewrite<br/>already put it back and no priority write is in doubt"]
```

**A clean stop**

```mermaid
flowchart TD
    T1["Cancel the loops"] --> T2{"blank_on_exit?<br/>on by default"}
    T2 -->|"yes"| T3["Write the exit message, or a blank,<br/>to the priority file. The files<br/>keep everything in them."]
    T2 -->|"no"| T4
    T3 --> T4["Close the link. The next start releases<br/>the priority file and puts back any alert."]
```

## Configuration

Settings come from `/etc/readerboard/config.toml`, overridden by environment variables
prefixed `READERBOARD_`. `packaging/config.example.toml` documents every one of them.

Every setting has both forms, and the container path relies on it: `slot_count` in the
file is `READERBOARD_SLOT_COUNT` in the environment. Under Docker the file is optional
and usually absent, which is not an error. `READERBOARD_CONFIG_FILE` moves the file if
you want it somewhere other than the default.

The sign's address is a full pyserial URL in `serial_url`: `socket://192.168.2.51:4001`
for an Ethernet to RS-232 adapter, `rfc2217://192.168.2.51:23` for one speaking the
telnet serial protocol, `/dev/ttyUSB0` or `COM3` for a cable plugged straight in, or
`loop://` to run the service with no sign attached. There is no slash between the host
and the port, and pyserial's answer to one that has a slash names neither the setting
nor the value.

Five settings reallocate the sign's memory when changed, and **that erases every message
on it**: `slot_count`, `slot_capacity`, `variable_count`, `variable_capacity` and
`picture_count`. The service will do it, and say so loudly in the log, but they are not
settings to fiddle with. With `variable_count` at 0, `variable_capacity` allocates
nothing, so changing it alone reallocates nothing either. `picture_count` starts at 0,
which switches icons off, so turning them on is one deliberate erase.

All five come out of one memory pool, which a BetaBrite Classic reported as 5482 bytes,
and each file costs thirteen bytes beyond its own size. The defaults take 2518 of that,
and each icon takes 69 on top, so the defaults with sixteen icons take 3622.

That 5482 is a ceiling, and it is checked in two places that do different jobs. A
configuration bigger than it is refused when the settings are read, on any machine,
whether or not a sign is attached; that is the ceiling, and no sign can raise it. Then,
on a start that is about to reallocate the sign's memory and only then, the service asks
the sign for its own figure, and a sign reporting less than 5482 is believed. So the
second check can lower the limit and never raise it. A sign with a bigger pool than this
hardware's would need `ASSUMED_SIGN_MEMORY_POOL` in `readerboard/sign/pool.py` raised
before it could use the extra.

A sign that answers and does not have the room stops the service starting, with a message
naming what was configured, what it needs and what there is; that is the one failure that
does stop it, because the alternative is erasing every message on the sign to write a pool
that could never work. A sign that says nothing does not stop anything. `POST /sign/reboot`
asks the same question before it clears the sign, and answers 409 rather than erasing it,
except when the sign is too wedged to answer, which is the case that endpoint exists for.

### What the sign shows once the service stops

A clean stop, which is `systemctl stop`, `docker stop` or Ctrl+C, takes the sign down
as its last act: blank by default, or showing `exit_message` if that is set, such as
`<red>OFFLINE`. `blank_on_exit = false` leaves the sign showing whatever it was. The
messages are not erased. The stop writes the sign's priority file, which holds the
display over everything else, and the next start releases it and puts back any alert
that was up, so a restart leaves the sign dark only while the service is down.

Only a clean stop can do this. A crash, a kill, or a sign out of reach at the time
leaves the sign as it was, and so does anything that ends the process rather than
asking it to stop. On Windows that includes the launchers in `scripts/` when they
stop the service because the simulator has gone: they give it five seconds and then
end it outright, which on Windows is a kill. Whether an editor's stop button asks or
kills depends on the editor; Ctrl+C in a terminal always asks.

The next start puts the display back, and so does the first refresh after it if the
start's own release went to a sign that was switched off or still starting up.

## Security

An API key is required on every write, compared in constant time, and never logged.
`GET /sign/information` needs one too: it is a read of the sign itself rather than of the
service, so it sends a question over the wire, holds the sign until the answer arrives,
and reports the hardware's firmware and how full its memory is. The service's own reads
and `GET /health` need none, so a monitor can watch the slots without holding a key that
could write to them.

The key is declared to the API description as a security scheme, so the Swagger UI at
`/docs` has an **Authorize** button: enter the key once and everything on the page that
needs it carries it. It is the same `X-API-Key` header a client sends, so nothing about a
script or a Home Assistant `rest_command` changes.

That page is configured to remember the key, so it survives a reload or a browser
restart rather than needing to be pasted in again. Convenient on your own machine, and
worth knowing before you use **Authorize** on a shared or kiosk browser, where the next
person to open `/docs` inherits it. Use the browser's Logout in the Authorize dialog, or
just do not authorize there.

**Message content reaches the sign as protocol bytes**, so it is worth knowing what a
client holding the key can do. The markup renderer emits bytes only for tokens it
recognises and for characters in the sign's own table, so arbitrary control sequences
cannot be injected through a message. What the holder of a key can do is display
anything they like on your wall and set the sign's clock. There is nothing beyond the
sign to reach: the service opens one serial link and touches nothing else.

Sensible precautions remain sensible:

- Do not expose the service to the internet.
- Keep `/etc/readerboard/config.toml` mode 0640. Anyone who can read it can write to the
  sign.
- Give the key only to clients you trust, and prefer a firewall allow-list on top.
- The service runs as a dedicated system user under a hardened systemd unit, which is
  worth keeping rather than running it as root for convenience.

Under Docker the same points apply, with different mechanisms:

- The image runs as an unprivileged user, UID and GID 10001, not as root. A bind-mounted
  state directory has to be owned by that number on the host.
- An API key passed as an environment variable is visible to anyone who can run
  `docker inspect` on the container, and to anything that reads the Compose file's
  environment. Mounting a config file mode 0640 keeps it out of both.
- Bind the published port to the loopback address, `-p 127.0.0.1:5001:5001`, unless
  clients on other machines need to reach it.
- Passing a serial device in with `--device` gives the container that device and nothing
  else. It does not need `--privileged`, and giving it that would hand it every device on
  the host.

## Development

```
pip install -e ".[dev]"
pytest
ruff check .
mypy readerboard
```

No sign is needed. The tests run against a capturing fake transport and against
pyserial's `loop://` URL, so the real serial code path is exercised without hardware.

`docs/protocol-notes.md` records what the Alpha protocol actually says about the memory
configuration, the run sequence and the priority file, with the quotations that back each
claim. Read it before changing anything in `readerboard/protocol/`.

`scripts/protocol_spike.py` settles the few questions the document cannot answer about
this particular sign. It is destructive and refuses to run without `--confirm-erase`.

`tools/signsim/` is the sign simulator, a PySide6 stand-in for the sign, described
above. `tools/apiclient/` is the client, a PySide6 application for calling the API by
hand: every endpoint, responses shown as text rather than JSON, and a vocabulary it
loads from the service rather than one compiled into it. The tests of both are
collected by the `pytest` run here and need no Qt installed; the applications do, and
each is pinned separately so that nothing the service installs ever pulls Qt in.

`scripts/run_with_simulator.py` starts the service and the simulator together, and
with `--with-client` the client as well, so the whole loop comes up from one command.
Both editors carry it as a launch configuration under the same name, "readerboard and
the sign simulator", in `.vscode/launch.json` and in `.idea/runConfigurations/`, beside
configurations for running the pieces separately, the client among them as
"readerboard client". Both carry the three way one as "readerboard, the sign simulator
and the client" as well.

`scripts/run_against_a_sign.py` is the other one, for when the sign is real: the
service and the client, no simulator, and the sign's address passed as an argument so
that it can be edited in a run configuration dialog. Both editors carry it as
"readerboard against the real sign and the client". The section above has the rest,
including the one thing about it that is dangerous. The two launchers share their
process supervision through `scripts/_supervise.py` and differ in what each child is
given, which is the part that matters: the simulator launcher discards its state file
on every run and this one never discards anything.

Every one of those that starts the service sets `READERBOARD_OPEN_DOCS`, so `/docs`
opens in a browser once the port answers. The service does the waiting and the
opening, which is why it lands on the port actually bound rather than one repeated in
a launch file. The setting is off unless asked for, so an installed service opens
nothing.

## Licence

MIT. See [LICENSE](https://github.com/mjaksn/readerboard/blob/main/LICENSE).

## Credits

The protocol is documented in the Alpha Sign Communications Protocol, form 9708-8061,
published by Adaptive Micro Systems. Every byte value in
`readerboard/protocol/constants.py` is transcribed from that document, and
`tests/test_constant_values.py` pins each one against it with a citation per assertion.

An earlier version of this project took that table from
[jonathankoren/readerboard](https://github.com/jonathankoren/readerboard), which is
recorded here with thanks even though no code from it remains.
