# How the service runs, from startup to shutdown

Seven flow charts of readerboard's own life: the process starting, the startup that
restores the sign, the loops and reconnects that keep it in step, a request on its way
through, and the orderly stop that leaves the sign blank or showing the exit message.
Where one chart hands over to another, it names it by number. How each kind of content
is written to the sign is drawn separately, in [sign-content.md](sign-content.md).

They were checked against the code as of commit `7ea0efd`, and against the versions of
uvicorn, Starlette and FastAPI that `requirements.lock` pins, so library behaviour such
as signal handling is as those versions do it. A change to the lifecycle should change
the chart that draws it in the same commit.

## 1. From process start to exit

The whole life of the process: reading settings, handing over to uvicorn, startup,
serving, the signal that stops it, and how systemd or Docker brings it back.

```mermaid
flowchart TD
  A(["systemd runs /opt/readerboard/venv/bin/readerboard<br/>(or Docker runs it as the entrypoint, or someone runs it by hand)"]) --> B["main(): parse arguments<br/>--host --port --reload --print-config --version"]
  B -->|"--version"| V(["print name and version, exit 0"])
  B --> C["Settings(): defaults, then config.toml<br/>(READERBOARD_CONFIG_FILE or /etc/readerboard/config.toml),<br/>then READERBOARD_* environment variables win"]
  C -->|"bad TOML, unknown key, pool too big for 5482 bytes,<br/>backoff_max below backoff_initial, bad log level or timezone,<br/>renamed setting, unusable exit_message"| CE(["exception, process exits non-zero"])
  C --> D["configure logging (log_level, log_file)"]
  D -->|"log_file cannot be opened,<br/>for example outside the unit's writable paths"| CE
  D --> E{"--print-config?"}
  E -->|yes| EP(["print settings with api_key redacted, exit 0"])
  E -->|no| F["host and port: argument if given, else settings<br/>(defaults 0.0.0.0 and 5001)"]
  F --> G{"open_docs?"}
  G -->|yes| GT["start daemon thread 'open-docs':<br/>poll the port up to 30 s, then open /docs in a browser.<br/>Any failure is a log line only"]
  G -->|no| H
  GT --> H["uvicorn.run('readerboard.api.app:app')<br/>(with --reload: a supervisor binds the port first, so a bind error exits 3<br/>without any lifespan, then runs a worker that restarts on code changes,<br/>running chart 6 then chart 2; a worker that fails startup leaves the supervisor running)"]
  H --> I["uvicorn imports readerboard.api.app:<br/>module level app = create_app()"]
  I --> J["create_app(): Settings() read again, FastAPI app,<br/>error handlers from errors.STATUS_FOR_ERROR,<br/>routes, GET /health, lifespan attached"]
  J --> K[["Lifespan startup: chart 2"]]
  K -->|"PoolTooLarge, or any exception outside<br/>the restore's own handlers"| KF(["uvicorn logs 'Application startup failed',<br/>exits with code 3 before binding the port"])
  K -->|"SIGINT or SIGTERM arrives during startup"| KS["startup still runs to the end, reallocation waits included;<br/>uvicorn then binds the port, serves nothing,<br/>and goes straight to shutdown"]
  KS --> N
  K --> BIND["uvicorn binds host:port"]
  BIND -->|"OSError, such as port in use"| BF[["uvicorn runs the lifespan shutdown (chart 6),<br/>so the exit write still goes out"]]
  BF --> BX(["exit code 3"])
  BIND --> L[["Running: background work in chart 3,<br/>reconnects and repairs in chart 4,<br/>requests in chart 5"]]
  L --> M{"SIGINT or SIGTERM"}
  M --> N["uvicorn: stop accepting connections,<br/>wait for open connections and their requests to finish.<br/>No graceful timeout is set, so a request that never ends holds this<br/>until the stop timeout sends SIGKILL, which skips chart 6:<br/>systemd's default is 90 s, Docker's is 10 s"]
  N -->|"second Ctrl+C (SIGINT only) while waiting"| FX["force exit: open requests are cancelled and uvicorn skips its own<br/>shutdown event, but asyncio's teardown cancels the lifespan task,<br/>so its finally block (chart 6) still runs.<br/>Requests and the lifespan are cancelled together in that teardown,<br/>and uvicorn logs a shutdown failure with a CancelledError traceback"]
  FX --> PI
  N --> O[["Lifespan shutdown: chart 6"]]
  O --> P{"which signal?"}
  P -->|"SIGINT (Ctrl+C)"| PI(["uvicorn re-raises it, asyncio turns it into KeyboardInterrupt,<br/>uvicorn.run swallows it, main() returns 0"])
  P -->|"SIGTERM under systemd"| PT(["uvicorn re-raises SIGTERM with the default handler,<br/>so the process ends by that signal, which systemd treats as a clean stop"])
  P -->|"SIGTERM under Docker, where readerboard is PID 1"| PD(["the kernel ignores the re-raise for PID 1,<br/>so main() returns 0 and the exit code is 0"])
  KF -.->|"systemd Restart=always, RestartSec=5:<br/>any exit systemctl stop did not cause,<br/>at most 10 starts in 300 s"| A
  CE -.-> A
  BX -.-> A
  PI -.->|"systemd also restarts a clean exit<br/>that systemctl stop did not cause"| A
  DK["Docker instead: restart unless-stopped restarts after any exit<br/>the operator did not stop, with no start limit"]
```

## 2. Startup, before the port opens

Everything here runs before uvicorn binds the port. Nothing refuses to start because the
sign is unreachable; only a pool the sign answers it cannot hold stops the service.

```mermaid
flowchart TD
  S(["lifespan startup begins"]) --> S1["configure logging again;<br/>log 'readerboard VERSION starting; sign at serial_url'"]
  S1 --> S2{"blank_on_exit?<br/>(default true)"}
  S2 -->|yes| S2a["render exit_message into the farewell body now<br/>(empty by default, which holds the display dark)"]
  S2 -->|no| S3
  S2a --> S3["build SerialTransport from serial_url<br/>(socket://host:port or /dev/tty...; default loop://; tests inject a fake)"]
  S3 --> S4["SignController: one lock, suppression cache,<br/>one writer thread made on first write"]
  S4 --> S5["StateStore.load(state.json): missing, OS error, bad JSON,<br/>wrong version or failed validation: log it and start empty"]
  S5 -->|"bytes that are not UTF-8, or JSON that is not an object:<br/>not caught here, outside the restore try"| SF
  S5 --> S6["Layout from slot, variable and picture counts and capacities"]
  S6 --> S7["AlertService and SlotRegistry built and wired together:<br/>alerts render through the registry's lock,<br/>registry lifts the alert before writing a picture.<br/>Lock order: registry, then alerts, then controller"]
  S7 --> S8["ClockService built; all parts hung on app.state"]
  S8 --> S9["controller.start(): try to open the link"]
  S9 -->|opened| S9a["link up"]
  S9 -->|"TransportError, or anything else"| S9b["log a warning (a traceback for anything else)<br/>and carry on with the link down"]
  S9a --> S10["start the reconnect loop task (chart 4)"]
  S9b --> S10
  S10 --> S11{"layout differs from state.layout,<br/>or state.reallocation_pending?<br/>(no usable state file counts as a changed layout,<br/>so the sign is measured, then erased<br/>and given the configured file pool)"}
  S11 -->|no| S14
  S11 -->|yes| S12["pool.measure: ask the sign for its memory total.<br/>No answer, bad reply or zero: assume 5482 bytes"]
  S12 --> S13{"pool fits?"}
  S13 -->|no| S13a["log 'refusing to start', controller.stop(), raise PoolTooLarge"]
  S13a --> SF(["startup fails (chart 1)"])
  S13 -->|yes| S14["alerts.distrust_the_priority_file<br/>(until the first refresh when blank_on_exit is on)"]
  S14 --> S15[["registry.restore(): chart 2b"]]
  S15 --> S16[["alerts.restore(): chart 2b"]]
  S16 --> S17{"clock_sync_enabled?"}
  S17 -->|yes| S17a["clock.sync_quietly(): set time one minute ahead, and day of week"]
  S17 -->|no| S20
  S17a --> S20
  S15 -->|"TransportError"| S18["log 'could not restore the sign's contents yet';<br/>the reconnect redoes it"]
  S16 -->|"TransportError"| S18
  S15 -->|"any other exception"| S19["log the traceback and start anyway;<br/>sign may be blank until the next write or refresh"]
  S16 -->|"any other exception"| S19
  S18 --> S20
  S19 --> S20
  S20["register reconnect hooks, only now so the link opening above did not repeat the restore:<br/>1. clock.sync_quietly (if clock sync is on)<br/>2. _after_reconnect(registry, alerts)<br/>A repair a write already asked for starts here"]
  S20 --> S21["start background tasks (chart 3):<br/>clock loop (if on), sweep loop, refresh loop"]
  S21 --> Y(["yield: uvicorn binds the port and serves requests"])
```

## 2b. Putting the sign back at startup

The registry's restore, then the alert's. A restore that has to write the file pool and
cannot reach the sign is left owed for the next reconnect.

```mermaid
flowchart TD
  R0(["registry.restore(), under the registry lock"]) --> R1{"pool changed?<br/>(layout.needs_reconfiguration)"}
  R1 -->|yes| R2["restore_owed = true"]
  R2 --> R3["apply_memory_config, under the controller lock:<br/>E$ clear, wait 2 s, memory configuration, wait 10 s.<br/>Sent again from the clear once if the link reopened mid-way"]
  R3 --> R4["record new layout, clear reallocation_pending;<br/>empty slots, variables and pictures (the sign was erased);<br/>restore_owed = false; reattach labels"]
  R1 -->|"no, but reallocation_pending"| R5["reattach labels, mark dirty, restore_owed = true"]
  R5 --> R6["apply_memory_config (as above)"]
  R6 --> R7["clear reallocation_pending, restore_owed = false, save state"]
  R1 -->|"no (ordinary restart)"| R8["reattach labels; nothing is erased"]
  R3 -->|"TransportError: sign unreachable"| OWE(["restore stays owed: writes are refused (503),<br/>/health is degraded, the next reconnect finishes it"])
  R6 -->|"TransportError"| OWE
  R4 --> RW
  R7 --> RW
  R8 --> RW
  RW["rewrite everything:<br/>1. reclaim picture files for icons that lost one<br/>2. pictures, with the alert lifted off the priority file<br/>3. variables<br/>4. slots: active ones written, hidden ones hidden<br/>5. run sequence<br/>(identical bytes are suppressed by the controller)"]
  RW --> R9["dirty = false, save state"]
  RW -->|"TransportError partway"| RWF(["raised to the caller (chart 2 logs it);<br/>the next refresh rewrites everything"])
  R9 --> A0
  A0(["alerts.restore(), under registry lock then alert lock"]) --> A1{"alert recorded?"}
  A1 -->|no| A2["release the priority file<br/>(forced while it is distrusted)"]
  A1 -->|yes| A3{"message empty, or expired?"}
  A3 -->|yes| A4["release it"]
  A3 -->|no| A5{"rendered alert fits the priority file?"}
  A5 -->|yes| A6["write it: forced while the priority file is still distrusted;<br/>suppressed if the picture rewrite already put it back"]
  A5 -->|no| A7["warn and release it"]
  A2 --> AD(["done"])
  A4 --> AD
  A6 --> AD
  A7 --> AD
```

## 3. The loops that run beside the requests

Three loops share the event loop with the requests. The reconnect watcher is the fourth,
in chart 4.

```mermaid
flowchart TD
  subgraph SW["Sweep loop: every registry_sweep_seconds (1 s)"]
    W0["sleep"] --> W1["alerts.sweep: drop waiting alerts past their wait limit;<br/>active alert past its deadline: put the next waiting alert<br/>straight over it, or release it"]
    W1 --> W2["registry.sweep (skipped while a restore is owed):<br/>variables past their ttl take their stale value;<br/>expired slots are deleted or hidden (delete_on_expiry):<br/>run sequence first, then blank or hide writes, then save.<br/>An unreachable sign marks the record dirty instead of raising"]
    W2 --> W3["alerts.promote: if nothing holds the sign and the link is up,<br/>show the next waiting alert"]
    W3 --> W0
  end
  subgraph RF["Refresh loop: every check_interval_seconds (900 s)"]
    F0["sleep"] --> F1["registry.refresh, under the registry lock"]
    F1 -->|"restore owed"| FX["SignNotRestored (a TransportError)"]
    F1 --> F2{"can the sign vouch for itself?<br/>not dirty, no picture file just reclaimed, pictures exist,<br/>link up, reads not paused, every picture written, and a picture read back holds rows"}
    F2 -->|yes| F3["leave everything alone"]
    F2 -->|"no, or no answer (reads pause 15 min after a silent one)"| F4["forget the suppression cache and rewrite everything<br/>(same order as the restore)"]
    F3 --> F5{"re-assert the alert?<br/>yes when neither the answer nor the rewrite covered it,<br/>or the priority file is distrusted"}
    F4 --> F5
    F5 -->|yes| F6["alerts.reassert: write the alert again, forced,<br/>or release the priority file if none is recorded"]
    F5 -->|no| F0
    F6 --> F0
    FX --> FL["log at debug: refresh skipped"]
    FL --> F0
  end
  subgraph CK["Clock loop: every clock_sync_interval_seconds (3600 s), if enabled"]
    K0["wait for the interval or the stop event"] -->|interval passed| K1["sync_quietly: Set Time to now plus one minute,<br/>Set Day of Week. TransportError or OSError is a warning;<br/>anything else ends this loop, and resurfaces at clock.stop()"]
    K1 --> K0
    K0 -->|stop event| KE(["loop ends"])
  end
  NOTE["Each sweep step is isolated: a TransportError is a warning,<br/>anything else is logged with a traceback, and the loop carries on.<br/>The refresh loop does the same: unreachable is a debug line, anything else a traceback.<br/>The clock loop is the exception noted in its box."]
```

## 4. Reconnects and repairs

Only the reconnect loop opens a link that is down. A write that finds a dead connection
reopens it once itself, and that starts the same repair a reconnect does.

```mermaid
flowchart TD
  subgraph RL["Reconnect loop (controller), runs until stop"]
    L0{"link open?"} -->|no| L1["_connect: transport.ensure_open<br/>(refuses until the backoff window passes:<br/>1 s doubling to 60 s)"]
    L1 -->|"TransportError (debug line) or anything else (traceback)"| L9
    L1 -->|"already open: a write reopened it meanwhile"| L9
    L1 -->|"opened by this call"| L2["forget the suppression cache"]
    L2 --> L3{"a reopen repair is already queued or running?"}
    L3 -->|yes| L4["mark the hooks it already finished to run again; leave the rest to it"]
    L3 -->|no| L5["run each reconnect hook in order;<br/>a hook that raises is logged and the next one runs"]
    L0 -->|yes| L9
    L4 --> L9
    L5 --> L9
    L9["wait max(1 s, time until the next retry) or the stop event"] -->|timeout| L0
    L9 -->|stop event| LE(["loop ends"])
  end
  subgraph WR["A write or read that finds a dead connection (transport)"]
    T0["write on a link that was open fails"] --> T1["close, reopen at once without backoff, send again, count a reopen"]
    T1 -->|"reopen or resend fails"| T2["record the failure, start the backoff, raise TransportError (caller gets 503)"]
    T1 -->|"sent"| T3["controller notices the reopen after the write"]
    T3 --> T4{"stopping?"}
    T4 -->|yes| T5["ignore it (it is the exit write)"]
    R0["a read that fails drops the link with no reopen;<br/>the reconnect loop brings it back.<br/>A read that gets no answer leaves the link open"]
    T4 -->|no| T6["forget the cache; start a repair task that runs every reconnect hook,<br/>going round again if the link reopens meanwhile.<br/>With no hooks registered yet, the repair waits for on_reconnect"]
  end
  subgraph HK["Hooks, in registration order"]
    H1["1. clock.sync_quietly (if clock sync is on)"] --> H2["2. _after_reconnect"]
    H2 --> H3["registry.ask_the_sign_again: lift any pause on picture reads"]
    H3 --> H4{"startup restore owed?"}
    H4 -->|no| H5["registry.repush_at_next_refresh: mark dirty"]
    H5 --> H6["refresh and re-assert (as in the refresh loop):<br/>dirty forces a full rewrite"]
    H4 -->|yes| H7["finish_owed_restore: measure the pool, check it fits,<br/>then the restore that the start could not do"]
    H7 -->|"fits and written"| H8["alerts.restore(); log 'finished restoring'<br/>(a TransportError there is a warning, and the log line is skipped)"]
    H7 -->|"PoolTooLarge"| H9["log ERROR; release the priority file if no alert is recorded<br/>and it is still in doubt. The restore stays owed until a reconnect<br/>or reboot whose measure fits (a sign that does not answer counts<br/>as 5482 bytes, which always fits), or a restart"]
    H7 -->|"TransportError"| H10["log a warning. Still owed if the pool write failed;<br/>if the pool went out and the rewrite failed, it is not owed<br/>and the next refresh repairs the rest"]
  end
  L5 -.-> H1
  T6 -.-> H1
```

## 5. Handling a request

Every request runs on the one event loop and takes the same locks as the background
work. How each kind of write reaches the sign is in [sign-content.md](sign-content.md).

```mermaid
flowchart TD
  Q0(["HTTP request arrives (uvicorn, one asyncio event loop)"]) --> Q1{"which route?"}
  Q1 -->|"GET /health"| HL["no key needed. status ok when the link is up and the record is in sync<br/>(not dirty, no reallocation pending, no restore owed), else degraded"]
  Q1 -->|"GET /slots, /slots/key, /variables, /variables/name,<br/>/alerts, /alerts/queue, /enumerations/*"| RD["no key needed; answered from memory, nothing sent to the sign<br/>(404 for an unknown slot or variable)"]
  Q1 -->|"any write, or GET /sign/information"| K1{"api_key configured?"}
  K1 -->|no| K503(["503: no API key is configured"])
  K1 -->|yes| K2{"X-API-Key matches?<br/>(constant-time compare)"}
  K2 -->|no| K401(["401"])
  K2 -->|"header holds non-ASCII characters"| K500(["500: the compare raises TypeError"])
  K2 -->|yes| V1{"body matches the model?"}
  V1 -->|no| V422(["422, with unencodable values echoed back as text.<br/>A body that is not JSON at all may get 422 before the key check"])
  V1 -->|yes| D{"route"}
  D -->|"PUT /slots/key, PUT /variables/name,<br/>PUT /slots/key/active putting a slot back"| S1["SlotRegistry, under its lock:<br/>refuse while a restore is owed (503);<br/>render and check (400, 404, 409);<br/>claim files; draw pictures with the alert lifted;<br/>write file, update run sequence; save state.<br/>A failed write rolls the record back and the error goes back;<br/>a failed PUT /slots also marks the record dirty for the next refresh"]
  D -->|"DELETE /slots/key, DELETE /slots, DELETE /variables/name,<br/>PUT /slots/key/active taking a slot off"| S2["SlotRegistry, under its lock:<br/>refuse while a restore is owed (503); 404 or 409 if it cannot go;<br/>change the record, then blank or hide and update the run sequence.<br/>The change is kept and saved even if the sign is unreachable:<br/>the record is marked dirty, the request still succeeds,<br/>and the next refresh writes the sign"]
  D -->|"POST /alerts, DELETE /alerts,<br/>DELETE /alerts/queue, DELETE /alerts/queue/key"| A1["AlertService, registry lock then alert lock:<br/>raise, queue, dismiss or cancel; write or release<br/>the priority file; save state. A dismiss shows the next waiting alert"]
  D -->|"POST /sign/sync-clock"| C1["clock.sync(): Set Time (now plus one minute), Set Day of Week"]
  D -->|"GET /sign/information"| I1["controller.read_special: lock held across<br/>send and read, 3 s deadline for the closing EOT"]
  D -->|"POST /sign/command"| X1["controller.send_special, lock held through the settle:<br/>10 s after a soft reset, 3 s after a sound"]
  D -->|"POST /sign/reboot"| B1["registry.reboot, under its lock: measure the pool, check it fits (409);<br/>owed restore: finish it; otherwise record reallocation_pending,<br/>apply_memory_config, rewrite everything, save.<br/>If the clear cannot be sent: 503, and reallocation_pending stays set,<br/>so /health reads degraded until a restart or a reboot that succeeds.<br/>An owed restore that fails before the pool goes out stays owed (503);<br/>one that fails after it is no longer owed, and the next refresh rewrites the files"]
  B1 --> B2["alerts.reassert() if the rewrite did not put the alert back"]
  S1 --> W
  S2 -->|"through the same controller;<br/>a TransportError is caught here"| OK
  S2 -->|"404, 409, or 503 while a restore is owed"| E1
  A1 --> W
  C1 --> W
  I1 --> W
  X1 --> W
  B2 --> W
  W["every byte goes through SignController under one lock:<br/>identical file contents are suppressed; else the packet goes to the one<br/>writer thread, then a 0.25 s inter-packet delay.<br/>A link that is down fails at once with TransportError"]
  W -->|ok| OK(["200 or 204"])
  W -->|"exception"| E1["errors.STATUS_FOR_ERROR:<br/>400 bad markup, command, length; 404 unknown slot, variable, waiting alert;<br/>409 pool full, alert already up, queue full, variable in use, pool too large;<br/>503 TransportError (link down, no answer, restore owed) or unreadable reply;<br/>500 for anything not in the table"]
  E1 --> ER(["error response with a detail field"])
```

## 6. Shutdown

Runs once uvicorn has stopped accepting connections and the open requests have finished.
Everything that could write is stopped first, so the exit write is the last word.

```mermaid
flowchart TD
  D0(["lifespan shutdown (the finally after yield)"]) --> D1["cancel the sweep and refresh tasks, both before awaiting either,<br/>so neither starts a write that lands before the exit write"]
  D1 --> D2{"clock_sync_enabled?"}
  D2 -->|yes| D3["clock.stop(): set its stop event, cancel and await its task"]
  D2 -->|no| D4
  D3 -->|"an unexpected error the clock loop stored earlier is raised"| DF(["the rest of the finally is skipped: no exit write,<br/>link not closed, no stopped log line.<br/>Starlette reports shutdown failed and uvicorn logs it"])
  D3 --> D4["controller.stop(leave_showing = farewell or None)"]
  D4 --> D5["set the stopping flag: a reopen from here on starts no repair"]
  D5 --> D6["cancel the reconnect loop and any repair task, then await them"]
  D6 --> D7{"farewell set? (blank_on_exit)"}
  D7 -->|yes| D8["write_priority(farewell, force): the exit message,<br/>or an empty body that holds the display dark.<br/>A write already on the writer thread lands first"]
  D8 -->|"TransportError"| D9["warn: sign left showing what it was"]
  D8 -->|ok| D10["log 'left the sign showing the exit message' or 'left the sign blank'"]
  D7 -->|no| D11
  D9 --> D11
  D10 --> D11["close the transport (on a thread); shut down the writer thread"]
  D11 --> D12(["log 'readerboard stopped'; control returns to uvicorn (chart 1)"])
  D12 -.-> N1["The state file keeps any alert and every slot as they were,<br/>so the next start puts them back, and its distrust of the<br/>priority file releases the exit write"]
```
