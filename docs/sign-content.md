# How the service handles what is written to the sign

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

## The big picture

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

## Writing a message: `PUT /slots/{key}`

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

## The rest of a slot's life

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

## Variables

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

## Alerts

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

## The sign itself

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
    BF -.->|"sign unreachable before<br/>the pool went out"| BF503["503, the restore stays owed"]
    BF -.->|"sign unreachable after<br/>the pool went out"| BF503A["503, but the restore is no longer owed:<br/>content writes work again and the<br/>next refresh rewrites the files"]
    BO -->|"no"| B3["Save reallocation_pending"]
    B3 --> B4["Clear memory, wait 2 s, write the memory<br/>configuration, wait 10 s. This erases every<br/>file on the sign. Sent again from the clear<br/>once if the link reopened in between."]
    B4 -.->|"sign unreachable"| B503["503, reallocation_pending stays saved,<br/>so the next start writes the pool"]
    B4 --> B5["Rewrite everything from the record:<br/>pictures, variables, slots, run sequence"]
    B5 -.->|"sign unreachable"| B503B["503, marked out of step"]
    B5 --> B6["Re-assert the alert, or release the priority<br/>file, unless the rewrite already put it back"] --> B204["204"]
    B6 -.->|"sign unreachable"| B6503["503"]
```

## Every write on its way to the sign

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

## Keeping the sign in step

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
