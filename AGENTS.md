# Working on readerboard

An HTTP service that drives a BetaBrite Classic sign over the Alpha protocol,
either through a serial cable or through an Ethernet to RS-232 adapter.

## Work in a worktree, not in this checkout

**Cut a worktree and work in that, before making the first change.** The
failure this guards against is two agents editing one checkout at the same
time, and every part of it is quiet: each reads the other's half-finished
edits as its own, a test fails for a reason nothing in the branch explains,
and a commit carries away work belonging to a change somebody else was in the
middle of. Nothing announces any of it, and the repository root is where a
person is most likely to be sitting.

So fetch, and cut a branch from `origin/main` into a worktree under
`.claude/worktrees/`, which is where this repository already keeps them and
which `.gitignore` covers. `EnterWorktree` does it, an `Agent` given
`isolation: "worktree"` does it, and by hand it is
`git worktree add .claude/worktrees/<name> -b <name> origin/main`.

Two things a worktree does not inherit have to be made again inside it, and
both are quiet when they are not.

- **A virtual environment of its own, with `pip install -e ".[dev]"` in it.**
  Borrowing the one beside the main checkout looks like it works and does not.
  An editable install resolves the package to the tree it was made from, and
  `tests/` holds a `conftest.py` and no `__init__.py`, so pytest puts that
  directory on `sys.path` rather than the root above it and nothing points at
  the worktree. A run started in the worktree therefore collects the
  worktree's tests and imports the service from the main checkout, and passes
  or fails against code nobody is editing. This was measured rather than
  feared.
- **The state file, before the service is started at all.** There are two,
  `.local-state.json` for simulator runs and `.local-sign-state.json` for runs
  against a real sign. Each is one machine's file, both are ignored, and
  neither is in a fresh worktree. No state file means no record of which memory
  configuration was applied, and `Layout.needs_reconfiguration` answers True to
  that. Against the sign simulator it costs nothing. Against a real sign it is
  the one dangerous operation described below, and it erases every message on
  it.

  `config.local.toml` no longer saves a worktree the way it used to, and this
  is the change worth knowing about. The sign's address is an argument in the
  run configurations now rather than a setting in that file, so a worktree that
  copies the run configurations has an address and needs no file: it writes
  itself one, with a key generated into it, and starts. Point a worktree at the
  simulator, or take the address out of the Parameters field in the copy.

Three kinds of work stay in the main checkout, and all three are work a
worktree cannot see or cannot reach.

- **Anything about uncommitted work there.** Committing what is already in the
  tree, saying what has changed, or chasing a failure that only happens with
  those edits in place. A worktree has none of it.
- **Anything about the repository rather than the code**: pruning branches,
  tagging a release, listing or removing worktrees. These act on one shared
  git directory whichever checkout runs them, and a branch that is checked out
  in a worktree cannot be deleted at all.
- **Reading, when nothing is going to be written.** Answering a question or
  reviewing what is there costs a worktree nothing and gains nothing, and the
  checkout is likely to be the tree the question is about.

And being told to, which needs no reason.

## Read this first

`docs/protocol-notes.md` records what the Alpha Sign Communications Protocol
actually says about the memory configuration, the run sequence and the priority
file, with the quotation behind each claim. Read it before changing anything
under `readerboard/protocol/`. It also lists, under "What the spike has
settled", the eleven questions the document cannot answer, all of which three
sessions with the sign have now settled. The last of them, what a read costs the
display, was answered on 2026-09-12: nothing while the sign holds a message
still, about half a second of stall and blank while it scrolls one, whichever
read goes out. Two of the settled answers were wrong the first time and were
caught on a repeat run, and both were about something brief on the display; the
record of how is kept beside each answer, because it is the part that
generalises.

## Data sensitivity: Level 1

This project is public, or could be made public as it stands. Nothing in it
is tied to its author beyond authorship.

- Before adding code, assets or data that somebody else wrote, check that its
  licence allows the use and is compatible with this project's own licence.
- Keep the copyright notice and the licence text the licence requires, and
  record where the material came from and at which version.
- Do not add anything whose licence or origin is unknown, and do not paste
  code from a source whose terms you have not read.

## The one dangerous operation

**Writing a memory configuration erases every message on the sign.** The
protocol is explicit: "whenever a Memory Configuration is written, the previous
table is overwritten."

So the service allocates its whole file pool once, records the applied plan in
its state file, and reconfigures only when the plan itself changes. Changing
`slot_count`, `slot_capacity`, `variable_count`, `variable_capacity` or
`picture_count` is therefore destructive on the next start. It is done
deliberately, it is logged at WARNING, and it must never become something an
ordinary message, variable or icon update can trigger.

`picture_count` defaults to 0, which is what makes it safe to add: a state file
written before icons existed describes a configuration with no pictures in it,
and that is exactly the configuration a service left at the default wants, so
upgrading reallocates nobody's sign. Turning icons on is one deliberate erase.

The pool has to fit, and there is less of it than there looks. This sign
reported 5482 bytes on 2026-09-12, having been budgeted against 26000 since
before anybody asked it, so a configuration five times too big for it passed
every check the service had. `Settings` now refuses one no BetaBrite Classic
could hold, and `readerboard/sign/pool.py` asks the sign for its own figure
before it is reallocated.

Two things about that shape are worth knowing before changing either of them.

**The settings check is a ceiling and the sign can only lower it.** A
configuration over `ASSUMED_SIGN_MEMORY_POOL` is refused where the settings are
read, which is every machine, sign or no sign, so a sign with a bigger pool is
never asked and cannot permit one. That is deliberate: raising it for a larger
sign would mean letting an unbounded configuration past validation everywhere,
to be caught only at a reallocation that may be months off. A larger sign means
raising that constant.

**Every path that writes a memory configuration asks, and there are three.**
The startup in `readerboard/api/app.py`, on the start that is about to reallocate
and on no other, so an ordinary restart is untouched and nothing there can bring
on an erase that was not already coming. `SlotRegistry.reboot`, which is
`POST /sign/reboot`, because a sign swapped for a smaller one leaves a state file
that still matches and startup therefore asks nothing. And
`SlotRegistry.finish_owed_restore`, the first reconnect after a start that was
about to reallocate and could not reach the sign, described below; it is that
start's erase, owed rather than new, and nothing else can bring it on. Adding a
fourth path means asking there too.

A sign that says nothing, answers rubbish or is a `loop://` URL falls back to the
5482 at WARNING and carries on exactly as before, which is what keeps the reboot
able to recover a sign too wedged to talk. A sign that answers and does not have
the room stops the service starting, which is the one thing that does, because
the alternative is erasing every message on it to write a pool that could never
work; on the reboot path the same answer is a 409 and the sign is left alone.

A start that is about to reallocate and cannot reach the sign, because the
adapter is off the network, asks a question nobody answers, passes on the 5482,
and then fails to send the clear. That leaves the restore owed, which
`SlotRegistry.restore_owed` says, and three things follow until it is done.
Everything in the registry that writes a slot, a variable, a picture or the run
sequence, and drawing an alert onto the sign, is refused with
`SignNotRestored`, a `TransportError` and so a 503, before it sends anything:
in the changed-pool case the records still name the files of the old pool,
which the layout has not been told about, and handing one of them to a new
variable is what put two values in one STRING file. What needs no file goes on
as before: releasing an alert, its own deadline, queueing one behind it, the
clock and the sign commands. `/health` says the sign is
out of step. And the first reconnect does the restore instead of its usual
refresh, asking the sign for its room first, since the answer the start went on
was an assumption; a sign without the room is left alone, logged at ERROR, and
the restore stays owed until a restart with a smaller pool. A reboot while it
is owed finishes it the same way, rather than recording the new pool over
records that still name the old one. Message and variable expiries wait for it,
and a waiting alert whose turn comes keeps its place, because the sign not
being ready is not the alert being unshowable. The reconnect that finishes it
puts the alert back as well, and reads which alert that is only once it holds
both locks: requests are being served by then, and an alert raised or
dismissed while the pool was being written gets in first. When the pool has not changed, which is a reboot the
state file says may not have written it, the records keep their files the whole
time; only a changed pool leaves them detached, and those records are emptied
when the new pool goes out, as they always have been.

Note that the protocol has a second reset which is nothing to do with this one.
`E,`, the `SOFT_RESET` control command, restarts the sign and keeps its memory,
verified on hardware by reading everything back either side of it. It is the
gentle recovery and carries none of the warnings below. The two are a byte
apart, so read which one a change means.

There is one place the dangerous one runs on demand: `POST /sign/reboot`, the
recovery path for a sign whose decoder has wedged out of reach and which a soft
reset did not bring back. It clears the sign deliberately to reset it, then
re-pushes every slot and the run sequence from the service's own record, so the
erase is followed at once by a restore and the display comes back rather than
staying blank. `SlotRegistry.reboot` is the whole of it; it is gated behind
the API key like every other write, and the client fronts it with a
warning-coloured confirmation. This is the exception the paragraph above allows
for, not a hole in it: a message write still cannot reach the clear, only this
one route asked for by name can.

A reboot can stop between its clear and the configuration after it, cancelled
by a client that went away or failed by the link, and then the sign may have no
files at all. So before the clear it saves `reallocation_pending` in the state
file, and clears it only once the configuration has gone out. A start that finds
it set writes the pool again, after asking the sign for its room like any other
start that does, and keeps every slot, variable and picture in the record. It
is deliberately not recorded by setting the applied layout to None: a start
that finds no layout takes the pool to have changed and drops every message from
the record along with the sign. While it is set, `/health` says the sign is out
of step, and a refresh cannot change that, since the sign may have no files for
it to write into.
The flag is set before a byte is sent and the controller cannot say how far a
failed write got, so a reboot that failed before anything left costs one start
that writes the pool for nothing. That is the harmless way round.

Once the pool has gone out, the sign is blank until every file is back, so the
save between the two, in the reboot and in the start that finishes one, logs a
failure and carries on rather than raising, and the rewrite that brings the
display back is not stopped by a full disk. The file then still says the pool
is pending until the save after the rewrite, which usually clears it. Only when
that one fails too does the flag outlive a pool that was written, and then the
next start writes the pool once more. The start that finishes a reboot also marks the sign out of step
until its rewrite is done, so one that stops in between reports it.

## What each thing is called

Three things here can be run, and each answers to a name in three tiers. Use the
tier that fits the surface, and coin nothing new.

| | Identifier | Display name | Prose name |
|---|---|---|---|
| the service | `readerboard` | readerboard | the service |
| the sign simulator | `signsim` | readerboard sign simulator | the sign simulator |
| the client | `apiclient` | readerboard client | the client |

- The **identifier** is for code: directories, Python packages, `prog=`,
  `setApplicationName`, lock file paths, `testpaths`, CI job ids. It is the
  expensive one. Renaming it moves directories, imports, and for the client the
  QSettings location that holds the remembered base URL.
- The **display name** is for what a person reads on a window title, a launch
  configuration or a unit file. It leads with `readerboard` so that a window in
  a taskbar says which project it belongs to before it says which part.
- The **prose name** is for sentences: README, this file, CI step names, log
  lines, `--help`. Use the display name on first mention in a document, then the
  prose name. Shortening it further once the document has established which
  thing is meant is fine and often reads better: "the simulator" after "the sign
  simulator" is a short form, not a fourth name. Coining a different word for it
  is what the rule is against.

Each component reads its own three names off a `names.py` beside its code, which
is what stops one component's surfaces disagreeing with each other. They had:
the simulator's directory, application name and window title were three
different strings at once, and the client's identifier was built on a word that
appeared nowhere else in the tree.

`tests/test_component_names.py` pins the table above, and separately fails if a
retired name reappears anywhere in the tree. That second half is the one that
matters, because a constant catches an edit to the constant and does nothing
about an old name creeping back into a README or a CI step.

One ambiguity is worth naming rather than fixing. `readerboard` is the project,
the repository, the PyPI distribution and the service inside it. Where the
difference matters, write the service.

"The API" is not a fourth name for the service, and the places that say it are
right as they stand. It is the HTTP surface the service exposes, which is what
"the API key" and "exercising the API by hand" are about. The service is the
process; the API is what it answers on.

## How it works, in one pass

A **slot** is a named place on the sign that a source owns. Each slot lives in
its own sign file, and the run sequence names the files of the slots that are
showing, in order. The sign cycles them by itself, so a message appearing or
disappearing costs one small write and nothing after that. This is the whole
design: the host does not rotate anything.

A slot can also be **hidden**, which is `PUT /slots/{key}/active` and
`SlotRegistry.set_active`. The run sequence names the active slots and
nothing else, so hiding one is a single sequence write. That write does disturb
the display, measured on 2026-09-12, but far less than rewriting a TEXT file:
short enough to be imperceptible when anything else on screen is changing, and
easy to miss even on static content. A hidden slot keeps its file, its order,
its text and its name, so showing it again needs no copy of the message.

Two parts of that are easy to get wrong. **A hidden slot's file keeps its text**,
so showing it again is one run sequence write and no redraw: the controller still
holds those bytes and declines to send them a second time. The exception is the
last visible message, whose file is emptied as it goes, because a sign handed a
run sequence naming nothing freezes on the message it was drawing and holds it
there, measured on 2026-09-11; without the blank it would sit there for good.
`SlotRegistry._hide` is the whole rule and is the only thing that should
decide it.

And **`active` is three-valued on `PUT /slots`**, which is not the same as
being absent from it. Omitted, it leaves the slot showing or hidden exactly as it
found it, so a source re-sending the same content every five minutes cannot
switch back on something deliberately hidden. Sent, it moves the slot, which is
what lets one call write a message and put it up: a notification with a minute on
it is `active` true with a `ttl_seconds` and `delete_on_expiry` false, sent again
in full the next time the thing it reports changes. `PUT /slots/{key}/active`
stays for hiding something whose text the caller does not have in hand.

A **variable** is a value in a STRING file of its own, which a slot's message
calls with `<var:name>`. Writing one rewrites only that STRING file, and the
sign takes that without blanking or restarting the message calling it, so a
value that changes every minute costs one short packet and no flicker. Three
rules hold it together, and each has a reason that is easy to lose:

- **A variable a message, the alert or a waiting alert calls cannot be
  deleted.** The STRING
  file's label is written into every caller as raw bytes, so handing that file
  to the next variable would put the wrong value on the sign with nothing to say
  so. `SlotRegistry.remove_variable` refuses with a 409 instead, and slots and
  variables share one lock so that nothing can slip between the check and the
  write. The alert service renders through `SlotRegistry.rendering`, which
  holds that lock until the priority file is written and the alert recorded.
  Take the registry's lock before the alert service's, never the other way
  round. The two are wired to each other in both directions now, and that order
  is what keeps it from being a cycle: `alerts.set_rendering(registry.rendering)`
  goes one way, `registry.set_priority_hold(alerts.lifted)` the other, and the
  second is called with the registry's lock already held. That is also why
  `lifted` is handed a renderer rather than reaching for one: every renderer the
  alert service has takes the lock its caller is holding.
- **Variables are written before messages** on a restore, a refresh and a
  reboot, so no message is drawn calling a STRING not yet written.
- **The size check is not optional.** The sign does not truncate a value that
  overruns its file, it empties it. `docs/protocol-notes.md` has that and the
  rest of what the sign was measured doing, under "STRING files, measured on
  the sign".

An **icon** is a bitmap from the built-in library, drawn into a SMALL DOTS
PICTURE file of its own and called from a message with `<icon:name>`, or
`<icon:name:colour>` for one that takes a tint. That is the third pool of sign
files, beside the slots and the variables, and it is the one nobody creates: no
route makes an icon or deletes one, and the registry hands the files out by
itself. Four things hold it together:

- **A picture file is keyed by the icon and its tint**, since a tint changes the
  bitmap. `<icon:check:green>` and `<icon:check:red>` are two pictures.
- **Release is lazy**, which is where this stops being the variable design.
  A file is given up when the pool is full and a new icon needs one, because
  every write to a picture blanks the display and restarts a scroll. Freeing a
  file the moment its last caller went would spend a blank on tidiness. So a
  full pool is the resting state, not a warning, and `GET /health` reports it as
  pictures used. There is one other way a file goes back, and it is a recovery
  rather than a policy: a rollback that could not draw an evicted bitmap again
  gives that file up, because a record saying a file holds an icon it does not
  is what puts a wrong picture on the display.
- **Every holder counts, not only the visible ones.** A hidden slot counts, or
  showing it again would stop being one run sequence write, and the alert counts
  too. `picture_occupancy` and `_icon_in_use` are where that lives.
- **Pictures are written before messages**, ahead of the variables, on a
  restore, a refresh and a reboot, so no message is drawn calling a picture file
  with nothing in it yet. A call to an empty one draws nothing at all, with one
  exception worth knowing because it is the common shape: a call that is the
  *first thing in the message* draws its own file label as a character instead,
  measured on 2026-09-13. `<icon:lock> DOOR LOCKED` with no picture in the file
  shows a stray digit, not a gap. It is a reason the ordering above matters
  rather than a thing to work around.
- **A picture cannot be written while an alert is up**, so the alert comes off
  the sign for that write and goes straight back on. The sign does not take a
  picture while a priority message is running, measured on 2026-09-13 and
  recorded in `docs/protocol-notes.md`, and nothing retries it: the controller
  believes it sent those bytes. The sign is handed back whether or not an alert
  is recorded, because the state file is not a reading of the sign: an unclean
  stop between writing an alert and saving it leaves a takeover nothing knows
  about, which is why `AlertService.restore` clears the priority file at startup
  with no alert recorded either. The release is unforced, so it costs one write
  per run rather than one per picture. `SlotRegistry._priority_lifted` wraps the
  picture writes and nothing else, because the STRING, TEXT and run sequence
  writes around them are all measured landing under an alert. `AlertService`
  does the same for its own case, an alert replacing an alert with a new icon,
  since the registry is called from inside that lock and cannot take it again.
  Both are gated on there actually being a picture to write, or every alert
  would hand the sign back and take it again for nothing.

The renderer is told which file each icon lives in and nothing else, exactly as
it is for variables, so the registry stays the single answer to whether a name
exists. That puts an obligation on the registry: it resolves every name through
`icons.resolve` before rendering, or a misspelled icon would be reported as
having no picture, which is true and useless.

One thing to say rather than check: a line too wide for the display breaks onto
a second page in HOLD, and the last word can land there without the icon that
labelled it. Warning about that would need the width of the sign's proportional
font, which is not recorded anywhere here and was never measured.

An **alert** is written to the sign's priority file, which by protocol
suppresses every other file until a bare priority write releases it. An
ordinary write with an empty body is not a release: the sign reads its
formatting bytes as a blank message and keeps the screen. An alert can draw an
icon, and it is the one caller that renders without claiming: putting a stored
alert back on the sign after a restart uses the file the alert itself is
already holding, because failing to restore the display is worse than a call
that draws nothing.

That blank message is also what a **clean stop** leaves, `blank_on_exit` and
`exit_message`: the priority file holds the display dark, or holds the exit
message, over files that keep everything in them. `SignController.stop`
writes it, after cancelling every task that could write after it, and a link
reopened under it starts no repair, because a repair re-pushes pictures and a
picture write hands the sign back. A write a cancelled task left running lands
before it, because every write goes through the controller's one writer
thread; with a pool the exit write could overtake a release. The record of any
alert is left alone.

Undoing it is the part that is easy to get wrong, because the release that
undoes it can be lost with nothing to say so. `AlertService.restore` releases
the priority file at startup, but restore never runs when the sign is out of
reach, and when the adapter is up and the sign behind it is switched off or
still booting, the release goes nowhere and the sign comes up still holding the
exit write. So three things back it up:

- **The start calls `AlertService.distrust_the_priority_file`** before anything
  is restored. With `blank_on_exit` on, the doubt lasts until the first refresh
  has re-asserted, not merely until a release has been sent, so that first
  refresh re-asserts even when the sign answers that its pictures are intact,
  which costs one release, or one restart of the alert. With it off, a write or
  a release ends the doubt, and nothing extra is paid.
- **A re-assert with no alert recorded is a release, every time.** It runs
  after every re-push, and a re-push forgot what the controller believed, so
  the release is not suppressed. A service with no icons re-pushes on every
  refresh, so it releases on every refresh too.
- **An owed restore that finds the sign too small** releases the priority file
  if no alert is recorded, through
  `AlertService.release_an_unrecorded_takeover`. Every refresh is refused from
  then until a restart, so nothing else would.

An alert can also **wait its turn**, `if_active` `queue` on `POST /alerts`. The
queue is in the state file beside the alert, and five things about it are easy
to get wrong:

- **Promotion happens in the sweep loop, and in place of a release for a ttl
  or `DELETE /alerts`.** An alert ends in several places, and
  `AlertService._put_back` is one of them with the registry's lock already
  held, while rendering the next alert has to take that lock first.
  `AlertService.promote` runs from the sweep loop, which holds neither, so one
  step covers every way an alert can end. The two common ways, an alert
  reaching its ttl in `AlertService.sweep` and `AlertService.dismiss` behind
  `DELETE /alerts`, hold neither either, and go through
  `AlertService._hand_on`: the next waiting alert is written straight over the
  one ending, which is released whenever none went up, a failure or a
  cancellation included, because before this the release went out first and
  the alert was gone whatever became of the promotion. A release followed by
  the next write showed the rotation between the two, long enough to be seen,
  and in the sweep loop for as long as the registry's sweep in between took as
  well. A write over a running priority message shows none of the rotation,
  measured on 2026-11-17 and recorded in `docs/protocol-notes.md`. The
  dismissal promotes before it returns either way, because a second release
  sent in a gap found nothing showing and was answered 204 regardless. One
  ending any other way without a caller asking waits up to a sweep interval.
  Do not promote from anywhere else an alert is released. `_hand_on` ends
  only the alert its caller found up under the locks, the expired one for the
  sweep and the one showing for a dismissal, because that is where a release
  used to take effect: an alert raised after it with `replace` is somebody
  else's and stays up, with the waiting ones behind it, and so does the next
  alert once a promotion has put it there. A next alert that draws a new
  picture still hands the sign back for that write, as a replacement always
  has, so the rotation shows as it goes up.
- **Everything that changes the queue holds the alert service's lock**, the
  drop for an alert that has waited too long included. A promotion writes the
  head with that lock held and takes it out of the queue afterwards, by identity,
  so nothing can make it remove the wrong one. The lock is for what the others
  would report: a drop or a cancel during the write would say that alert was
  never shown while it goes up on the sign, and an update by its key would leave
  a second copy waiting behind the one now showing.
- **Every save the alert service makes holds the registry's lock too.** The two
  share one state file, and the registry claims a message's pictures in it
  before writing them and gives them back only in memory if the write fails, so
  a save made in between puts the claim on disk for a restart to load.
  An alert just put on the sign is saved inside the rendering it went up in,
  with no await between the write and the save, so that nothing can cancel the
  save and leave the file one alert behind; `AlertService._save_holding_both`
  has the rest. Everything else saves inside a `rendering(None)` taken with the
  alert service's own lock. `_put_back` is the exception, and runs inside the
  registry's own write.
- **A waiting alert counts as holding the sign** for `queue` and `fail`, so
  nothing gets ahead of the queue in the moment between one alert ending and the
  next being promoted. `replace` leaves the queue alone.
- **A waiting alert is checked when it is sent and claims nothing until it
  shows.** `_Rendering.check` renders it as if its icons had files, so a caller
  hears about a bad alert while it is still listening, and the picture pool is
  not held by alerts nobody can see. That covers everything about the alert
  itself, including calling more icons than there are picture files, and not
  the pool being full of the slots' icons, which may have changed by its turn.
  It does hold the variables it calls, which cannot be deleted while it waits.
  One that cannot be shown when its turn comes is dropped with a warning and the
  next one tried, because there is nobody left to tell and keeping it would hold
  everything behind it.

`SignController` is the only thing allowed to talk to the sign. Every write goes
through one `asyncio.Lock`, with the blocking pyserial call dispatched to a
worker thread. It also remembers the exact bytes last written to each file and
declines to write them again.

## Things that look wrong and are not

- **The timer asks the sign a question rather than re-pushing blindly.** The
  sign and the adapter are separately powered, so the sign can be power cycled
  with the TCP link still up: nothing fires, the write cache stays warm, and
  suppression would then skip exactly the writes that would repair a blank sign.
  That used to mean re-pushing everything every interval, which is expensive in
  the one currency that matters, since a picture write blanks the whole display
  and a sign with five icons blanked five times an interval for a repair almost
  never needed. So `SlotRegistry.refresh` reads one picture file back first. A
  power cycle takes the sign's memory or leaves it alone, there is no version of
  it that loses one file, so one answer stands in for the whole sign. Every
  answer it is not sure about, and every question it cannot ask, falls through
  to the re-push that used to be unconditional, and so does every refresh of a
  service with no icons, which has no picture to ask about.
- **The alert is not re-asserted after every refresh.** It looks like a gap and
  it is the opposite. A refresh that hands the sign back to write a picture ends
  by writing the alert on again, and the sign restarts an alert when it takes
  one, so re-asserting it straight after restarts it a second time for nothing.
  `SlotRegistry.refresh` reports whether the alert can be left alone, and
  `SlotRegistry.reboot` whether it put the alert back, and the callers in
  `app.py` and `routes.py` ask before they act. A refresh whose picture read
  found the sign intact reports it can be left alone too, because the sign keeps
  its priority file exactly as long as its other files: unplugged for half a
  minute mid-alert on 2026-11-05, it came back showing the alert. The case that
  still needs the re-assert is a service with no icons, which never hands the
  sign back and never asks it anything; without it a sign power cycled mid-alert
  would stay blank. So does a change the service made to the priority file and
  did not finish, such as an alert lifted for a picture and not put back, which
  no answer from the sign can speak for: `AlertService.sign_may_not_match` is
  set before every priority write, release and lift, and cleared only once the
  sign and the record agree, so a failure or a cancellation leaves it set and
  the next refresh puts the record back on the sign. Every start sets it too,
  before anything is restored, since the last stop may have left the sign dark
  through the priority file, and with `blank_on_exit` on it stays set until the
  first refresh, since the start's release may not have landed. What this gives
  up is an alert raised while the sign is switched off and back on within a
  refresh interval: the write is lost, the read then finds the sign intact, and
  nothing writes it again. A message written in that window has always had the
  same gap.
- **An idle link to the sign is not probed.** TCP keepalive would notice an
  adapter that went off the network while nothing was being sent, and 0.7.1
  turned it on. The adapter it runs against acknowledges every byte of data and
  answers no probe at all, measured on 2026-11-06 by watching the probe count in
  `/proc/net/tcp` climb to three, so the kernel dropped a healthy connection
  after every minute of quiet and the next request failed while the link was
  reopened. Only `TCP_USER_TIMEOUT` is set now, which gives up on data left
  unacknowledged and so needs something to have been sent.
  `SerialTransport.write` reopens a link that failed under it once and sends
  again, which is what keeps a dropped connection from becoming a 503. That
  reopen is a reconnect in every other respect: a write to a connection that had
  already died went no further than the local buffer, so the controller forgets
  what it believed the sign held and runs the reconnect hooks in a task of its
  own once the caller's locks are free, and the registry's hook marks the record
  as not on the sign so that the refresh pushes everything rather than asking
  about one picture the caller may have written again in the meantime. Turning
  keepalive back on would want an adapter that answers it, and a check that this
  one does.
- **The paths carry no version prefix.** They read `/v2` until the second,
  older surface beside them was removed. With one surface left, a prefix that
  distinguishes it from nothing is a word every caller writes and no reader
  learns anything from. `CHANGELOG.md` has the migration.
- **A route body never decides a status code.** Every failure it can raise is
  one of the service's own exceptions, and `readerboard/api/errors.py` maps each
  to a code once. That table is what registers the handlers, so an exception it
  does not name reaches no handler of ours and is a 500, which is the honest
  answer for something the service never planned for. The failures decided
  before a route body runs are not in it and do not belong there: the 401 and
  the no-key 503 are raised by `require_api_key` in `deps.py`, and the 422 is
  pydantic rejecting the body. That 422 has a handler of its own in `app.py`,
  which is FastAPI's except that it can write a rejected Infinity, NaN, lone
  surrogate or body that is not UTF-8 back to the caller; without it such a body
  was a 500.
- **`%` formatting throughout, not f-strings.** It matches the lazy `%` that
  logging takes, so one idiom covers a log line and the exception text beside
  it. `UP031` is disabled for this reason.

## Testing

No sign is needed. The suite runs against a capturing fake transport and against
pyserial's `loop://` URL, so the real serial code path is exercised without
hardware.

```
pip install -e ".[dev]"
pytest
ruff check .
mypy readerboard
```

`tests/test_constant_values.py` pins every protocol byte value against the
document, with a citation per assertion. It exists because
`test_every_token_in_the_table_renders` compares the token table to itself and
would pass if every byte in it were wrong. If you add a protocol constant, pin
it there too.

`tests/test_frames.py` asserts whole transmissions literally. When one of those
fails, the frame builder is wrong, not the test.

`pytest` also collects `tools/signsim/tests` and `tools/apiclient/tests`, the
two tools' own suites. Both import only the pure half of their tool, never
PySide6, so they run in CI where Qt is not installed. That leaves one gap, which
CI covers separately: nothing in either suite ever builds a window, so a signal
wired to an attribute that does not exist yet would raise only on construction
and no test would see it. The lint job already installs Qt to type-check the
tools, so it builds each window once offscreen as well.

Building one is not enough for every part of it, and the simulator is built
twice for that reason. A window given an empty sign fills no panel, so anything
that draws a row stays unrun: the files panel paints a picture through a
QPainter, and constructing the window never reaches it. The second build is
handed a sign holding a picture and asked to redraw, which is the only place
that code runs before somebody sends a picture to the simulator by hand. A panel
that draws something no test can assert about wants one of these.

The client is built three times for the same kind of reason. Its window keeps
one form per operation for its whole life, so that switching operations loses
nothing typed, and the second build types into one, selects another and comes
back. It reads the form on screen rather than the one it typed into, because a
form dropped with `deleteLater` outlives its replacement when no event loop
runs, and the old one would still hold the text. The third opens an icon list
holding a bitmap, chooses a tint in it and asks the response panel for a
picture, which is the client's own QPainter path: the thumbnails beside each
icon are painted there and nowhere else.

The test worth knowing about in the simulator's suite round trips the service's
frame builders through the simulator's decoder: whatever the service builds has
to read back as the command that built it. The one worth knowing about in the
client's suite diffs its endpoint catalogue against `docs/openapi.json` in both
directions, so a route added here fails that tool's tests in the same commit
rather than leaving it quietly unable to call it.

CI also builds the container image for amd64 and starts it against `loop://`,
for the reason it diffs the checked-in OpenAPI description: a thing exercised
only at tag time rots silently, and the first anybody hears of it is a failed
release.

## Watching what goes to the sign

`tools/signsim/` is the sign simulator, a PySide6 application that stands in for
the sign. It listens on a TCP port, and because `serial_url` already takes any
pyserial URL, pointing the service at `socket://127.0.0.1:4001` is the whole
integration. Nothing in the service knows it exists.

It shows each transmission byte by byte, coloured by what each span is and
annotated with the protocol's own meaning, and it keeps the sign's state: the
file table, the contents of each file, each STRING file and each picture file,
the run sequence and the priority file. The state is what makes it worth having
over a packet log. It says when a write lands in a file no memory configuration
allocated, when a message overruns its file, when the run sequence names a file
that does not exist, and when a message calls a picture file that is allocated
but has nothing drawn in it yet. Picture files are drawn as dots rather than
listed as bytes, because that is the only form a person can check one in.

Two things to know before relying on it. It decodes against
`readerboard.protocol`'s own tables, so it can confirm which token was sent but
never that the token's byte value is right; `tests/test_constant_values.py` is
still the only thing that checks that. And it is one way: read commands are
decoded and shown, and nothing is answered. That last one is visible now that
the service asks how big the memory pool is before allocating one: every
simulator run waits out the read's three second deadline and logs a warning that
it is assuming the figure a real sign gave, which is correct and is not a fault
in either of them. `POST /sign/reboot` against the simulator costs the same
three seconds, for the same reason.

The periodic refresh now asks a question too, and would cost those three seconds
every interval rather than once. It costs them at most once in fifteen minutes,
and the rule is worth knowing because it is the one place the service changes
its mind about the thing on the other end: one unanswered read and it stops
asking and goes back to re-pushing everything, until the link has been down and
come back or fifteen minutes have passed, whichever is first. The link condition
is what tells a network adapter that dropped off apart from the simulator, since
at the moment of the read the two look identical, and only the adapter's link
then drops. Not every missed answer is followed by a drop, though. The common
one that is not is a sign switched off behind a connected adapter for longer
than a refresh interval; a sign power cycled while a refresh lands, or a network
outage shorter than the time the connection takes to give up, does the same.
Those are what the fifteen minutes are for, `ASK_AGAIN_AFTER` in
`readerboard/services/registry.py`: every refresh until then rewrites every
picture, and the first one after asks again. The same figure bounds the
simulator's cost to one three second stall per fifteen minutes whatever the
refresh interval, so between asks it sees the old behaviour, which is what makes
it still a fair rehearsal of what a sign gets when a sign stops answering.

Qt is not a dependency of the service and must not become one. It has its own
`requirements.lock`, `tools/` is in `.dockerignore`, and nothing in
`pyproject.toml` mentions it. The image builds for `linux/arm/v7` under
emulation, which is reason enough. `tools/signsim/README.md` has the rest.

## Exercising the API by hand

`tools/apiclient/` is the client, the other end of the same idea: a PySide6
application that calls the service rather than standing in for the sign. Point
it at a running service and it can call all twenty-eight endpoints, formats
every response as text rather than JSON, and knows no vocabulary it was not
told.

Two things about it are load bearing rather than stylistic. The enumerations are
empty until a button is pressed, so the markup tokens a message field offers are
the ones this service answered rather than a copy that went stale. And an error
is not only a 4xx: a body that is not JSON is one too, whatever the status above
it, because every formatter it has reads a missing value as a value and would
state the absence as a fact. That is what a proxy error page on the right port
looks like, and a tool that coloured by status code alone would show it in
green.

It also asks each address for its own `/openapi.json` the first time that address
answers anything, and says when the surface it finds is not the one the client was
built for. That is what a Pi running an older release looks like, and without the
check it looks like a bug in the client instead.

It splits the same way the simulator does, with the logic in modules that import
no Qt, and it needs no dependency the simulator does not already have because its
HTTP client is `QtNetwork`. `tools/apiclient/README.md` has the rest.

With the simulator on one side and the client on the other, the whole loop runs
with no sign in the room. `scripts/run_with_simulator.py --with-client` brings
all three up from one command, and both editors have that as "readerboard, the
sign simulator and the client". Closing the client leaves the other two running,
which closing either of those does not: they are no use without each other,
and the client is only a thing to poke the service with.

`scripts/run_against_a_sign.py` is the same idea with the sign real rather than
simulated: the service and the client, no simulator. Both editors have it as
"readerboard against the real sign and the client". Three things about it are
load bearing.

The sign's address is a `--serial-url` argument in those configurations rather
than a setting in a file, which is the one deliberate exception to keeping the
real sign's details out of a tracked file. It is there because changing which
sign is driven is the thing somebody does most often, and the Parameters field
is where a person editing a run configuration is already looking. The API key
stays in the ignored `config.local.toml`, because a tracked file and a shell
history are both bad places for it. `tests/test_run_against_a_sign.py` parses
the address out of both editors' files and checks the launcher accepts it, so a
bad one fails the suite rather than a launch.

It never discards its state file, because a service with no record of the
applied memory configuration writes a new one, which is the dangerous operation
above; and its state file is its own, because the simulator launcher deletes
`.local-state.json` on every run and a shared file would mean a simulator
session erasing the sign on the next real one. Both are pinned by reading the
source, since neither can be rehearsed without hardware.

Keep the comment in that PyCharm configuration short. PyCharm rewrites a
configuration file whenever a field in it is edited and drops the comment when
it does, and this is the one configuration whose whole point is that a field in
it gets edited. The explanation belongs in `README.md`, which survives.

The two launchers share their process supervision through
`scripts/_supervise.py`: starting children, tagging and streaming their output,
waiting for a port, and stopping the rest when one that matters goes away. What
each child is given is the part that differs, and it stays in the launcher that
gives it.

Each tool has an icon of its own, an `icon.svg` beside its code and the
`icon.ico` rendered from it by `scripts/render_icons.py`. They are deliberately
nothing alike, so that they are told apart at a glance on a taskbar: the
simulator's is the sign itself, amber dots on black, and the client's is a
paper plane on a blue tile. Edit the SVG and rerun the script; CI runs its
`--check` so that one cannot land without the other. On Windows each `app.py`
also names its process to the taskbar as `readerboard.<identifier>`, which is
what makes the taskbar show the window's icon rather than Python's.

## Prose is part of the product

Log lines, exception text, `--help` output and the OpenAPI descriptions are read
by people, usually at an unwelcome hour, and they go stale exactly as a README
does. A change that alters behaviour should change the prose describing it in
the same commit.

## Releasing

Tag `vX.Y.Z`. The release workflow checks the tag against `pyproject.toml` and
against `readerboard.__version__`, all three of which must agree, and lifts the
release notes out of `CHANGELOG.md`.

A tag publishes three things: the distributions to PyPI, the container image to
GHCR and Docker Hub, and the GitHub release page. PyPI goes through a trusted
publisher and GHCR through the workflow's own token, so neither has a secret in
the repository. Docker Hub is the exception and needs `DOCKERHUB_USERNAME` and
`DOCKERHUB_TOKEN`, and its token needs write access rather than only push.

The two registries are separate jobs. GHCR authenticates with the workflow's
own token, so it cannot fail for want of a secret; Docker Hub needs a stored
one, and in a job of its own a rotated token or an outage there costs Docker
Hub and nothing else. The GitHub release waits for GHCR, so a release page
cannot announce an image that was never pushed.

The publishing itself lives in `mjaksn/workflows` and is called from here,
pinned by commit like any other third-party step. It was the same hundred and
forty lines in three repositories before that, and they had begun to drift.
Two calls rather than one, and that is load-bearing: a called workflow
succeeds only when every job in it succeeds, so a single call covering both
registries would put Docker Hub back in front of the release page. The
Dockerfile stays here, with the thing it packages.

Because the shared file is now one point of failure for three releases, and a
release is the hardest thing here to rehearse, CI calls the GHCR half with
`push: false` on one platform. That is what the `rehearsal` job is, and it is
why the publishing path is exercised on a pull request rather than first at
tag time.

A tag also pushes `README.md` to the Docker Hub page as its overview. That page
is not part of the image and no label reaches it, so without that step it stays
blank however well the image is labelled. GHCR needs no equivalent: it reads the
description and the source link off the image itself. One consequence worth
knowing: the overview only moves when a tag does, so a README change lands there
at the next release rather than at the merge.

The image is built for `linux/amd64`, `linux/arm64` and `linux/arm/v7`, the arm
legs under QEMU emulation. Keep every dependency on a platform that publishes a
wheel for all three. This is why `pyproject.toml` takes plain `uvicorn` rather
than the `standard` extra: that extra's `uvloop`, `httptools` and `PyYAML` have
no 32-bit arm wheel, and compiling them under emulation took eight minutes of a
thirteen minute build, to speed up an event loop that spends its life waiting on
a 9600 baud serial line.

`requirements.lock` carries a hash for every file of every pinned version, and
both the image and `scripts/install.sh` install with `--require-hashes`.
`requirements-build.lock` does the same for setuptools, the one package needed
to turn this tree into a wheel, so that both installers can build with
`--no-build-isolation` rather than fetching an unverified one. The floor in
`pyproject.toml` stays a floor: it is what a third party building from source
sees, and only the two installers here are pinned.

The two tools under `tools/` have a lock file each, the third and fourth in the
tree. Nothing that installs the service reads either, and nothing should: they
pin Qt. They pin the same two packages today, and are still separate files, so
that one tool can move Qt without obliging the other to move on the same day.

When moving a version, edit the pin and then run `scripts/lock_hashes.py`, which
brings the hashes with it from the index's own digests and covers all four
files. `--check` fails if any of them has drifted.
