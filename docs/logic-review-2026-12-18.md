# Logic review — Chronos (2026-12-18)

Scope: `source/extension.js`, `source/prefs.js`, `source/components/*`, the
schema, the Makefile and `tools/shexli-gate.py`, checked against `AGENTS.md` and
`openspec/specs/*`. The focus is correctness, consistency and efficiency.

It is meant to be read together with
[architecture-review-2026-12-18.html](architecture-review-2026-12-18.html),
whose five refactor candidates are called **ARCH-1** to **ARCH-5** here. Most
of the findings below sit inside one of those future modules. The
[Relation to the architecture review](#relation-to-the-architecture-review)
section says which tasks to fix now, which to fold into a refactor, and which
interface changes the refactors need so that they don't rebuild the defects.

## How to use this file

- Each `CHR-NN` entry is one task. Take them in the order given in
  [Suggested order](#suggested-order). Tasks marked **Decision** need the
  user's answer before any code is written.
- **Evidence** says how the finding was established: *run* means reproduced
  with a script (the recipe is in the entry), *code* means read from the
  source, and *verify* means a claim that still has to be checked before
  relying on it.
- Before starting a task:
  - A behaviour change goes through an OpenSpec change
    (`openspec new change …`). The affected spec is named in each entry.
  - An API change is checked against Shell 46 **and** 50 (AGENTS.md,
    "Shell Version Compatibility").
  - Prefs fixes are verified headlessly with gjs under `GSETTINGS_BACKEND=memory`.
    Extension fixes are verified in the nested-Shell driver (AGENTS.md,
    "Automated Testing").
  - A version bump means prepending a `CHANGELOG` record in `prefs.js`.
- Line numbers refer to commit `813464d`.

Severity: **P1** = wrong behaviour or data loss in normal use · **P2** = wrong
behaviour in a reachable edge case · **P3** = robustness or efficiency ·
**P4** = cleanup, docs or i18n.

*Phase* refers to [Suggested order](#suggested-order). **0** is a standalone
fix on today's code. **A1–A4** means the task is done inside that refactor, and
its acceptance check becomes part of the refactor's. **—** means no refactor is
involved and the task can be done at any time.

| ID | Sev | Title | Evidence | Arch | Phase |
|---|---|---|---|---|---|
| CHR-01 | P1 | Notification actions outlive the indicator | code | 1 | 0, then A1 |
| CHR-02 | P1 | TimeRow clamps hours to ±999 and an edit truncates the tracked time | run | — | 0 |
| CHR-03 | P1 | A throwing log write kills the tick for good or leaves a pause half done | run + code | 4, 3 | 0, then A3/A4 |
| CHR-04 | P2 | Sentinel switches can be "on" with the "off" value stored | run + code | — | 0 |
| CHR-05 | P2 | Stale notification actions re-arm alarms for a state that has gone | code | 1 | 0 for (a), A1 for the rest |
| CHR-06 | P2 | Restart from paused bypasses `onResume()` | code | 2 | 0 |
| CHR-07 | P2 | **Decision**: a tracked-time edit in prefs lands on top of unflushed time | code | 2 | A2 |
| CHR-08 | P2 | Suspend without a lock is counted as tracked time | code | 2, 3 | A2 + A3 |
| CHR-09 | P2 | **Decision**: with "pause while locked" off, logout and shutdown are recovered as work | code | 2 | A2 |
| CHR-10 | P3 | The goal alarm relies on tick cadence to tell accumulation from jumps | code | 1, 2 | A1 |
| CHR-11 | P3 | The start-alarm delay runs a 1 Hz tick with about 9 GSettings reads a second | code | 1, 3 | A3 |
| CHR-12 | P3 | The 60 s poll runs on after the window closes or the alarm fires | code | 3 | A3 |
| CHR-13 | P3 | 1 Hz tick while counting with seconds hidden | code | 3 | A3 |
| CHR-14 | P3 | Log appends are synchronous I/O in the compositor | code | 4 | A4 |
| CHR-15 | P3 | Postpone dialogs can offer "0 seconds" | code | 1 | 0 |
| CHR-16 | P3 | `PostponeDialog` registers a global, unprefixed GType name | code | — | 0 |
| CHR-17 | P4 | Russian translation gaps and untranslatable strings | run | — | — |
| CHR-18 | P4 | TimeRow papercuts | run + code | — | 0, with CHR-02 |
| CHR-19 | P4 | `destroy()` is not idempotent | code | all | 0 |
| CHR-20 | P4 | Small inconsistencies in the gate script and comments | code | 1, 2 | — |
| CHR-21 | P4 | Stale documentation | code | — | — |

## Relation to the architecture review

### Which findings fall under which candidate

| Candidate | Findings it absorbs | What the finding adds to the refactor |
|---|---|---|
| **ARCH-1** Each alarm its own module | CHR-01, 05, 10, 11, 15 (and 20, for per-key settings) | The alarm interface needs a notification lifecycle and a way to hear about counter jumps. See amendments A and B below. |
| **ARCH-2** Deepen the tracked-time counter | CHR-06, 07, 09, 19 (and CHR-08's pause/resume half) | The counter is the one writer of `state-tracked-time`, so it is the right place to tell its own writes from external ones (CHR-07) and to emit jumps (CHR-10). `persist(t, keepRunning)` is where the lock-or-logout decision of CHR-09 goes. |
| **ARCH-3** One wakeup module | CHR-03 (the tick half), 08 (the wake half), 11, 12, 13 | The current interface, "given `needsTick`, `needsPoll` and the next midnight", keeps three sources. CHR-11 to CHR-13 argue for one source driven by the next event. See amendment C. |
| **ARCH-4** State log module | CHR-03 (the log half), CHR-14 | `StateLog.write()` must never throw and should append asynchronously. Both belong in the module's contract. |
| **ARCH-5** Shared local-day encoding | — | No defect found in either copy of the encoding. CHR-08's midnight lateness after suspend is a scheduling issue (ARCH-3), not an encoding one. |

### Proposed amendments to the architecture review

Without these changes, the refactors would carry today's defects into the new
modules. They have been merged into the
[architecture review](architecture-review-2026-12-18.html#amendments), both in
each candidate's own amendment box and in a summary table. If the two
documents ever disagree, update both.

- **A. The ARCH-1 alarm interface has to own its notification** (CHR-01,
  CHR-05).
  - Add `withdraw()`: it destroys the alarm's live notification. Call it from
    `stretchBegan`, `paused` (where relevant) and the module's `destroy()`.
  - Each action handler first checks that the alarm is still in the state it
    was raised for.
  - Postpone options are built inside the module, with the filter from
    CHR-15.
  - Posting goes through an injected `notify(body, actions)` port backed by
    one shared Chronos `MessageTray.Source`. Today's alarms would `import`
    `messageTray.js`, a Shell resource that fails at link time outside the
    Shell. So without the port, ARCH-1's claim "testable headless with a fake
    instant" does not hold.
- **B. The goal alarm resyncs on cause, not on step size** (CHR-10). ARCH-1's
  goal module lists "tick tolerance · step vs jump". Replace that with
  `counterJumped(tracked)`, called by whoever moved the counter: rollover,
  reset, recovery, and an external write. Then `TICK_TOLERANCE` is not ported
  at all. Until ARCH-2 exists, Chronos makes those calls itself. After ARCH-2,
  the counter emits them.
- **C. One wakeup source, not three** (CHR-11, 12, 13).
  - Replace `needsTick(instant): bool` in ARCH-1 with
    `nextWakeAt(instant): uint | null`, the wall-clock second the alarm next
    needs a pass. The label and the flush also report a next wake.
  - ARCH-3 then arms **one** one-shot source for
    `min(next wake of every consumer, now + 60 s)`.
  - The 60 s cap keeps the `tick-scheduling` contract
    (`openspec/specs/tick-scheduling/spec.md:56`: re-derive the time of day on
    every check rather than count down to a precomputed moment) and makes
    suspend, timezone and DST changes self-correcting.
  - The separate poll and midnight timers disappear. Midnight is simply one
    more `nextWakeAt`. The `needsTick` comment table in `extension.js:433-447`
    goes away, which is what ARCH-1 wanted anyway.
- **D. ARCH-3's adapter has to survive a throwing consumer** (CHR-03). GJS
  removes a source whose callback throws. The adapter clears its source id in
  a `finally` and re-arms itself, so one failing consumer cannot stop every
  wakeup.
- **E. Every new module's `destroy()` is idempotent and is called from
  `Chronos.destroy()`** (CHR-19, AGENTS.md gotcha 7). The EGO linter only
  follows releases reachable from cleanup-named methods.

---

## P1

### CHR-01 — Notification actions outlive the indicator

- **Where:** `source/extension.js:791-867` (`postNotification`, the three
  `show*Notification`) and `destroy()` at `:632`.
- **Problem:** Notifications go to `getSystemSource()` and survive in the
  message tray after `disable()`. Every lock and unlock runs `disable()` and
  then `enable()`. The action closures capture the **old** indicator, whose
  `_settings`, `_extension` and `_label` are nulled in `destroy()`.
- **Failure:** The start alarm fires, the screen auto-locks, and the user
  unlocks and clicks *Start*. `onResume()` reaches `beginWorkingStretch()`,
  then `getBreakDeadline()` reads `this._settings.get_int`, and that throws a
  TypeError on null. The tracker does not start. *Not today* (`:845`) and
  *Postpone…* (`postponeOptions`, `:806`) throw in the same way. Notifications
  also pile up: each alarm adds one and nothing removes the old ones.
- **Fix:**
  1. Keep a reference to each live notification (one per alarm kind). Destroy
     the previous one before posting a new one, and destroy all of them in
     `destroy()`.
  2. Better: give Chronos its own `MessageTray.Source` (title *Chronos*, app
     icon), added with `Main.messageTray.add(source)`, and call
     `source.destroy()` in `destroy()`. This also groups the alarms under
     Chronos rather than "System", and it is the prerequisite for the README
     plan on alarm urgency.
     - *Verify:* the `Source({title, iconName})` constructor and
       `messageTray.add` at the `46.0` tag of `js/ui/messageTray.js`.
  3. Also destroy the start notification in `onResume()`, because it is
     moot once tracking starts.
- **Accept:** In a nested Shell, fire the start alarm, `disable()` and
  `enable()`, then invoke the old notification's actions. Expect no JS error,
  and expect no Chronos notification left in the tray after disable.
- **Spec:** `start-alarm`, `break-alarm`, `goal-alarm`. Add the requirement
  "notifications are withdrawn on disable".
- **Arch:** Phase 0 adds the shared `Source` and the per-kind handles on
  `Chronos`. ARCH-1 then moves each handle into its alarm module
  (amendment A).

### CHR-02 — TimeRow clamps hours to ±999 and an edit truncates the tracked time

- **Where:** `source/components/TimeRow.js:50-55` (adjustment bounds) and
  `:79-90` (`changeValue` on `output`). Used for `state-tracked-time` at
  `source/prefs.js:101-108`.
- **Problem:** `state-tracked-time` has no reset unless the user restarts or
  turns on the daily reset. It grows past 999 h after about 125 eight-hour
  days. `setSpinnerValues()` assigns the hours to an adjustment capped at 999,
  so it clamps, and `changeValue` then rebuilds the value from the clamped
  spin.
- **Evidence (run):** Headless gjs, with a real `Gio.Settings` binding in
  memory:

  ```
  settings 1200:05 → after bind: settings 1200.08 h, row 999.08 h
  user clicks minutes +1          → settings 999.13 h   (≈201 h lost)
  ```

  Recipe: copy `TimeRow.js` into a scratch directory, compile the schema into
  `./schemas`, then `s.bind('state-tracked-time', row, 'value', DEFAULT)` and
  `row.mSpin.spin(Gtk.SpinType.STEP_FORWARD, 1)`. Run it under
  `GSETTINGS_BACKEND=memory gjs -m`.
- **Fix:**
  - Lift the default hour bounds to what `int32` seconds allow (±596 523 h),
    or drop the hard cap on the tracked-time row.
  - Never derive `value` from a clamped adjustment. Use `value-changed` on
    the adjustments (see CHR-18) and update `_value` only from user input.
- **Accept:** The headless script above keeps 1200:05 and shows 1200:06 after
  a +1-minute nudge. Also check a negative value under −999 h.
- **Spec:** none (UI defect). Note it in the CHANGELOG.

### CHR-03 — A throwing log write kills the tick for good or leaves a pause half done

- **Where:** `logging()` and `writeLogLine()` at `source/extension.js:752-776`.
  The call sites are inside state transitions: `onPause` at `:580`, between
  `_startTime = null` and `updateIndicatorStyle()`/`set_boolean('state-paused')`;
  `rollover` at `:276`, which runs inside `onTick` and between flushing and
  resetting the counter; and `destroy()` at `:657`, before the signal
  disconnect and `super.destroy()`.
- **Problem:** `append_to()`/`write_bytes()` throw `GLib.Error` when
  `~/timeTrack.log` cannot be written: permission denied, disk full, or an
  unavailable network home.
  - **Evidence (run):** GJS removes a `GLib.timeout_add` source whose callback
    throws. A probe that throws on its second call shows
    `calls 2, source still attached: false`.
  - The extension still holds `_timeout` non-null, so `_ensureTick()` never
    re-arms the tick and the panel label freezes until the next enable.
  - In `onPause` the tracker stops counting, but the label keeps the running
    colour and `state-paused` stays `false`.
  - In `destroy()` teardown stops early: the `changed` handler stays connected
    and the actor is not destroyed.
- **Fix:**
  - Make logging best-effort: wrap the body of `writeLogLine` in `try/catch`,
    log once with `console.error`, and drop the stream so a later write
    retries.
  - As defence in depth, have `onTick` clear `this._timeout` in a `finally`
    whenever it is about to return `SOURCE_REMOVE`, or wrap the whole body.
  - Call `logging()` after a transition's state writes, never in the middle.
- **Accept:** In a nested Shell, `chmod 000 ~/timeTrack.log`, enable logging,
  then pause, resume and cross midnight with the daily reset on (fake
  `_dailyResetDay`). The label keeps updating, the state stays consistent,
  and exactly one error is logged per failure.
- **Spec:** `log-truncation` (rename or extend to "logging"): logging failures
  never affect tracking.
- **Arch:** Phase 0 is the try/catch plus the `finally` in `onTick`.
  "`write()` never throws" becomes part of ARCH-4's `StateLog` contract, and
  the source-id cleanup moves into ARCH-3's adapter (amendment D).

---

## P2

### CHR-04 — Sentinel switches can be "on" with the "off" value stored

- **Where:** `bindSentinelSwitch` at `source/prefs.js:49-56`. The break
  interval row is at `:304`, with default hour bounds −999…999. The weekday
  row is at `:337`.
- **Problem:** The `notify::value` handler writes **any** value while the
  switch is on, including values that `isOn()` rejects.
  - Break interval: stepping the hours down from 1:00 gives −1:00. This was
    reproduced (run): the row's value is `-3600`. A value of `0:00` is also
    reachable. The extension treats `interval <= 0` as off
    (`extension.js:371`), so the switch shows the alarm on while it is off.
    On the next prefs open, the switch reads as off.
  - Start alarm days: deselecting every weekday writes `[]` and the alarm
    turns off while its switch still shows on.
- **Fix:**
  - In `bindSentinelSwitch`, when `!isOn(valueRow.value)` either skip the
    write (keep the last live value stored) or flip the switch off. Skipping
    is simpler and keeps the switch as the only way to turn the alarm off.
  - Give the interval row `hoursLower: 0`.
- **Accept:** Drive the prefs headlessly (see `screenshots.md`). Set the
  interval row to −1:00 and to 0:00, and deselect every day. The stored keys
  keep their last live values while each switch is on.
- **Spec:** `break-alarm`, `start-alarm`. The prefs requirement becomes "the
  value row can't express off".

### CHR-05 — Stale notification actions re-arm alarms for a state that has gone

Notification actions run whenever the user clicks them, possibly long after
the state they were raised for has changed. None of them checks that state.

- **(a) Start alarm postponed after resuming** (`extension.js:834`). The
  alarm fires, the user starts tracking from the menu (which clears
  `_startDeadline`), and then clicks *Postpone…* on the notification still in
  the tray. That pins `_startDeadline` while the tracker is running.
  `onPause()` at `:572` does not clear it. On the next pause inside the
  window, `getStartDeadline()` returns the stale, already past moment, so the
  alarm fires on the first tick instead of after the delay. This contradicts
  `openspec/specs/start-alarm/spec.md:78` ("Starting the tracker SHALL drop
  any scheduled start alarm, including one that was postponed").
- **(b) Break alarm postponed while paused** (`:816`). This sets
  `_breakDeadline` during a pause. `onTick` checks `_breakDeadline` at `:325`
  without regard to `isPaused`. While the start-alarm window keeps the tick
  alive, "Time to take a break" fires **during the break**.
- **(c) Goal alarm postponed after Restart** (`:857`). The postponement
  becomes `reset + N`, so "target reached" fires at, for example, 0:05.
- **Fix:**
  - (a) Clear `_startDeadline` and set `_startAlarmFired = false` in
    `onPause()` as well, and ignore the postpone when `!this.isPaused`.
  - (b) Ignore the postpone when paused, and gate the break check in
    `onTick` on `!this.isPaused`.
  - (c) Ignore it when `!this._goalFired`.
  - CHR-01's "destroy the notification on resume" removes most of the
    exposure.
- **Accept:** A nested-Shell scenario for each of (a), (b) and (c).
- **Spec:** `start-alarm`, `break-alarm`, `goal-alarm`. Add a scenario for
  each case.
- **Arch:** Fix (a) in Phase 0: it breaks a spec and the fix is two lines in
  `onPause()`. Cases (b) and (c) become invariants of the ARCH-1 modules
  (amendment A). Write the three scenarios as headless tests of those modules
  with a fake instant, rather than as nested-Shell runs.

### CHR-06 — Restart from paused bypasses `onResume()`

- **Where:** `onReset` at `source/extension.js:598-614`.
- **Problem:** With *Start tracker when restart timer* on, a Restart from
  paused sets `_startTime` and calls `beginWorkingStretch()` directly. It does
  not persist `state-paused = false` and logs no `start` entry. If the Shell
  crashes before the next `destroy()`, the next session comes up paused. The
  log also shows `reset` followed by nothing, although tracking started.
- **Fix:** Set the counter first. Then, if counting, set
  `_startTime = getUintTime()`; otherwise, if `pref-start-on-reset` is on,
  call `this.onResume()`. One path to "started".
- **Accept:** After Restart from paused, the nested-Shell driver reads back
  `state-paused === false` and the log has `reset` then `start`.
- **Arch:** This is small enough to fix now. In ARCH-2,
  `reset(value, t, {start})` has to reuse the counter's own `start(t)` path,
  so that one path persists `state-paused`.

### CHR-07 — **Decision**: a tracked-time edit in prefs lands on top of unflushed time

- **Where:** `getTrackedSeconds` at `extension.js:486` and
  `storeCountedTime` at `:553`. In prefs, `state-tracked-time` is bound at
  `prefs.js:107` with the subtitle "value can be diff with indicator".
- **Problem:** While the tracker counts, the stored value lags the indicator
  by up to 2 min, because it is flushed every 120 s. Prefs shows the stale
  stored value. Whatever the user enters is then increased by the unflushed
  span (`now - _startTime`): entering 5:00 shows 5:01:47. There is also a
  small lost-update race: the extension's read-modify-write in
  `storeCountedTime` can overwrite a prefs write that has not propagated yet.
- **Options:**
  1. *Absolute edit* (recommended). The extension remembers the last value it
     wrote. On a `changed::state-tracked-time` carrying a different value, it
     treats the change as external and sets `_startTime = now`. The entered
     value then means "as of now", and the unflushed span before the edit is
     discarded, as the user intended. It also closes the race, because the
     extension no longer adds the old span to a value it did not write.
  2. *Live prefs.* Persist the running start (a new `state-run-start` key),
     have prefs display `stored + (now - start)`, and write back with that
     offset removed. More code, and it needs a ticking prefs row.
  3. Leave it and fix only the subtitle text.
- **Accept (option 1):** Counting, wait 90 s, set 5:00 in prefs. The indicator
  shows 5:00 (±1 s), and the goal alarm stays silent (CHR-10 applies).
- **Spec:** new requirement under a "tracking" capability. There is none
  today; the HANDOFF notes that no spec covers basic tracking.
- **Arch:** Do this inside ARCH-2. The counter is the only writer, so it can
  remember its last write and classify a `changed::state-tracked-time`
  itself. Write the "tracking" spec as part of ARCH-2; it doubles as the
  counter's test list.

### CHR-08 — Suspend without a lock is counted as tracked time

- **Where:** No suspend handling exists. `pref-pause-on-destroy` only acts
  through `disable()` (`extension.js:646-651`).
- **Problem:** GNOME disables the extension on lock, because it declares no
  `session-modes`. That is the whole pause-on-lock mechanism. A user with
  "lock screen on suspend" turned off keeps the extension enabled through a
  suspend, `_startTime` stays put, and the suspended hours count as work,
  whatever *Pause while screen locked (and other inactive states)* says.
  - Side effect: while paused, the one-shot midnight timer runs on the
    monotonic clock and fires late after such a suspend. The daily reset
    then lands hours late; the tick only catches it once tracking resumes.
    The same applies to a timezone change.
- **Fix:** Subscribe to logind `PrepareForSleep(bool)` on the system bus
  (`Gio.DBus.system.signal_subscribe`, released in `destroy()`).
  - On `true`: apply the same rule as `destroy()`. With pause-on-destroy on,
    flush and pause, then auto-resume on wake to mirror the lock behaviour.
    With it off, do nothing, because the gap counts.
  - On `false`: call `rollover(takeInstant())` and re-arm the midnight timer.

  A cheaper heuristic is to treat a tick gap greater than, say, 30 s while
  counting as a suspend. That covers only the counting case, not the
  rollover-while-paused case.
- **Accept:** In a nested Shell, emit a fake `PrepareForSleep` on a private
  bus, or splice a call to the handler. Assert on the tracked time and the
  rollover.
- **Spec:** new requirement; also update `daily-reset`.
- **Arch:** This is split between two candidates. The pause and resume on
  sleep are counter operations (ARCH-2). The late midnight is a scheduling
  problem that amendment C's 60 s cap already solves without any D-Bus
  subscription. With ARCH-3 in place, only the counter half of this task
  remains.

### CHR-09 — **Decision**: with "pause while locked" off, logout and shutdown are recovered as work

- **Where:** `destroy()` at `extension.js:648-651` and recovery at `:110-125`.
- **Problem:** `destroy()` cannot tell a lock from a logout, a shutdown or
  the user turning the extension off. With the preference off, logging out at
  18:00 and back in at 09:00 credits 15 h, and turning the extension off for
  three days credits 72 h. The schema description says this is intended
  ("…shutdown or any other case"). The README and the prefs label speak only
  of the *screen lock*, and the README says "Off = time while locked is
  counted".
- **Options:**
  1. Recover only real locks: stamp `state-pause-start-time` only when
     `Main.sessionMode.isLocked` (or `currentMode === 'unlock-dialog'`) holds
     at disable. *Verify* that the mode has already switched when `disable()`
     runs, on 46 and 50.
  2. Keep the behaviour and fix the wording in the README, the prefs label
     and `metadata.json`.
- **Spec:** new "tracking" capability (see CHR-07).
- **Arch:** ARCH-2's `persist(t, keepRunning)` is the place for this. Make
  the caller pass the reason, e.g. `persist(t, {locked})`, so that the
  counter does not read `Main.sessionMode` itself and stays testable without
  the Shell.

---

## P3 — robustness and efficiency

### CHR-10 — The goal alarm relies on tick cadence to tell accumulation from jumps

- **Where:** `TICK_TOLERANCE` at `extension.js:30` and `checkGoalAlarm` at
  `:497`.
- **Problem:** A step of 5 s or less counts as accumulation; anything larger
  is a "jump" and is resynced silently. The tick runs at `PRIORITY_LOW`, which
  a busy compositor can starve. A tick late by more than 5 s at the crossing
  resyncs with `_goalFired = true`, and **the alarm is lost**. The rule also
  blocks any longer tick period (CHR-13), as the comment at `:26` admits.
- **Fix:** Classify jumps by their cause, not by their size. Every writer of
  the counter is known: `rollover`, `onReset`, the recovery in `_init`, and an
  external write detected as in CHR-07. Each calls
  `resyncGoal(trackedSeconds)`. All other movement is accumulation, so a
  crossing fires whatever the step. `TICK_TOLERANCE` goes away.
- **Accept:** The `goal-alarm` spec scenarios, plus a new one: a tick delayed
  by 10 s across the target still notifies.
- **Spec:** `goal-alarm` (the "Only tracking raises the notification" wording
  already fits).
- **Arch:** Do this as part of ARCH-1's goal module (amendment B). Don't port
  `TICK_TOLERANCE` into the module and then remove it later. This task has to
  land before CHR-13, because a minute-long tick would turn every step into a
  "jump".

### CHR-11 — The start-alarm delay runs a 1 Hz tick with about 9 GSettings reads a second

- **Where:** `needsTick` at `:448`, `isStartAlarmEligible` at `:420`,
  `isStartAlarmConfiguredToday` at `:392` and `getStartDeadline` at `:461`.
- **Problem:** Each pause inside the window keeps the 1 Hz tick alive for the
  whole delay (900 ticks by default). Each pass reads `days`, `dismissed`,
  `from` and `to` (the thunk), then `from` and `to` again, then `from` and
  `delay`. That is about 8–9 GSettings reads plus a `getTrackedSeconds` read
  each second, and it breaks AGENTS.md gotcha 10 (tick-path keys belong in
  `readCachedSettings()`). The deadline is known exactly when the pause
  begins.
- **Fix:**
  - Cache the five start-alarm keys in `readCachedSettings()`. Under ARCH-1,
    the start module subscribes to its own keys instead.
  - Make the start alarm report `nextWakeAt(instant)`: the deadline while
    waiting, or the window opening.
  - The wakeup module (amendment C) sleeps until
    `min(that, other consumers, now + 60 s)`. The 1 Hz tick is gone; the
    worst case is one pass a minute while paused, plus one at the deadline.
  - Postponing, a settings change or a wake from suspend all just call
    `reschedule()`.
- **Spec:** `tick-scheduling`. `:56` forbids counting down to a moment
  computed in advance. The 60 s cap keeps that property, because every wake
  re-derives the time of day, so the spec text can stay. Add scenarios
  "no per-second work while waiting for a start deadline" and "the deadline
  is hit to the second".
- **Arch:** ARCH-3 together with ARCH-1, as amendment C.

### CHR-12 — The 60 s poll runs on after the window closes or the alarm fires

- **Where:** `needsPoll` at `extension.js:455`.
- **Problem:** `needsPoll = !needsTick && configuredToday()`, and
  `configuredToday` is day-level, so the poll keeps waking every 60 s:
  - after `pref-start-alarm-to` has passed, until midnight;
  - after the alarm has fired (`_startAlarmFired`) for this paused period.
    Only a resume re-arms the alarm, and the resume calls `_ensureTick`
    itself.
- **Fix:** Also require `secondsOfDay < to` and `!_startAlarmFired`.
- **Arch:** Do not fix this on today's code. Under amendment C, the start
  module's `nextWakeAt` returns `null` in both states, and the poll no longer
  exists. Only worth a standalone fix if ARCH-3 is dropped.
- **Spec:** `tick-scheduling` ("cannot fire at the present moment" is
  already satisfied; tighten it).

### CHR-13 — 1 Hz tick while counting with seconds hidden

- **Where:** `onTick` at `:310`; README Plans,
  "more flexible timer ticks: 1 min…".
- **Problem:** With seconds hidden, the label changes once a minute, yet the
  tick runs every second for the whole working day.
- **Fix:** Use next-event scheduling. Wake at the earliest of:
  - the next minute boundary of the counter (`60 - tracked % 60`), or the
    next second when seconds are shown;
  - the break deadline;
  - the goal crossing (`target - tracked`);
  - the 120 s flush;
  - midnight.

  This depends on CHR-10, which removes the cadence dependency.
- **Spec:** `tick-scheduling` (the "Seconds hidden" scenarios exist already).
- **Arch:** This is amendment C's main payoff. With the 60 s cap the minute
  boundary rarely matters, and the label just becomes one more `nextWakeAt`
  (the next second, or the next counter minute). Land it in ARCH-3, after
  ARCH-1 and CHR-10.

### CHR-14 — Log appends are synchronous I/O in the compositor

- **Where:** `writeLogLine` at `extension.js:770-776`.
- **Problem:** Truncation was made fully asynchronous for EGO-X-004, but every
  entry still opens the file with a synchronous `append_to()` and writes it
  with a synchronous `write_bytes()` on the Shell's main thread. On a slow or
  network home this stalls the compositor, and an `auto reset` entry at
  midnight does so inside the tick. The two paths are inconsistent.
- **Fix:** Queue the lines and drain them with
  `append_to_async`/`write_bytes_async`, one in flight at a time; the
  existing `_pendingLog` queue is the natural home. Combine this with the
  try/catch from CHR-03.
- **Arch:** Do this inside ARCH-4. It is the same queue `StateLog` already
  owns, with an async drain added. Keep the "`init` is written first"
  ordering, and make `destroy()` flush the queue synchronously, because it
  has nowhere left to wait.

### CHR-15 — Postpone dialogs can offer "0 seconds"

- **Where:** `postponeOptions` at `extension.js:805`.
- **Problem:** The configured interval or delay is merged into the offers
  unfiltered. `pref-start-alarm-delay` may be 0:00 (prefs allow it), and the
  break interval is 0 once the alarm is switched off after it fired. Choosing
  "0 seconds" re-fires the alarm on the next tick.
- **Fix:** `.filter((s) => s > 0)`.
- **Arch:** This is a one-line fix to make now. Under ARCH-1 the helper moves
  into the alarm modules (amendment A), so carry the filter with it.

### CHR-16 — `PostponeDialog` registers a global, unprefixed GType name

- **Where:** `source/components/PostponeDialog.js:37`
  (`GTypeName: 'PostponeDialog'`).
- **Problem:** GType names are process-wide in gnome-shell. Any other
  extension that registers `PostponeDialog` makes the second registration
  throw, so one of the two extensions fails to load.
- **Fix:** Drop the explicit `GTypeName`, which lets GJS generate a unique
  one, or use `ChronosPostponeDialog`.

---

## P4 — cleanup, i18n, docs

### CHR-17 — Russian translation gaps and untranslatable strings

- `msgfmt --statistics` reports 68 translated, **4 fuzzy** and **11
  untranslated** messages.
  - Fuzzy entries are ignored at runtime, so these show in English:
    "Adjust tracked time", "Reset time", "Colors", and "%d second". The last
    one's draft msgstr is also **wrong**: "Показывать секунды" means "Show
    seconds".
  - Untranslated: the About page (About, Chronos Time Tracker, Description,
    the description text, Website, Open) and the Postpone dialog (%d
    day/hour/minute, Select Duration, Cancel).
- Hard-coded English:
  - `'Log file is ~/timeTrack.log'` (`prefs.js:204`, not wrapped in `_()`).
  - `` `Version ${version}` `` (`prefs.js:502`). Use
    `_('Version %d').format(version)`, which still keeps the number out of
    the msgid.
  - The initial `'Loading...'` label (`extension.js:74`).
- The README claims "Localisation — English and Russian".

### CHR-18 — TimeRow papercuts

All in `source/components/TimeRow.js`.

- It **crashes without a subtitle**: `subtitle: params.subtitle` passes
  `undefined` (`:34`). Reproduced (run): "Invalid value 'undefined' for
  property subtitle". Every current caller passes one. Use `?? ''` as
  `ColorRow` does.
- Minutes wrap without a carry: spinning up from 1:59 gives 1:00 (run).
- The tracked-time hours wrap from 999 to −999 (`wrap: true` at `:48` with
  the ±999 bounds).
- It uses the `output` signal, a rendering hook, as its change notification
  (`:89-90`), so a programmatic adjustment change re-enters `changeValue`
  half-way through `setSpinnerValues`. This is the root of CHR-02. Use the
  adjustments' `value-changed` with a re-entrancy guard, as `WeekdayRow` does
  with `_updating`.
- Magic numbers: `halign: 3` and `orientation: 1`. Use `Gtk.Align.CENTER`
  and `Gtk.Orientation.VERTICAL`. `ColorRow` has the same `halign: 3`.

### CHR-19 — `destroy()` is not idempotent

- **Where:** `extension.js:632`.
- A second call, from Clutter tearing down the panel or a double `disable()`,
  reaches `storeCountedTime()` → `this._settings.get_int` on null.
- **Fix:** Return early with `if (this._settings === null) { super.destroy(); return; }`.
- **Arch:** Apply the same rule to every module ARCH-1 to ARCH-4 introduces
  (amendment E).

### CHR-20 — Small inconsistencies in the gate script and comments

- `tools/shexli-gate.py:24-29`, `waiver_for`:
  - A finding with **no evidence** is waived whenever its rule has any entry,
    because the loop never runs.
  - It returns the first file's reason, not the one that matched.
  - `WAIVED` is empty today, so this is latent. Fix: require evidence, and
    return `files[path]`.
- `prefs.js:25-27`: the `CHANGELOG` comment sits above `bindSentinelSwitch`
  and runs into that function's own comment. Move it to `:66`.
- `onChangeSettings` (`extension.js:616`) runs for every key, including the
  extension's own `state-paused`, `state-tracked-time` and
  `state-daily-reset-day` writes. That is harmless today. Per-key
  `changed::` handlers would make CHR-07's "external write" detection
  explicit. This happens naturally in ARCH-1 and ARCH-2, where each module
  connects to its own keys and releases them in its `destroy()`.

### CHR-21 — Stale documentation

- `README.md:123`: the Plans entry "more flexible timer ticks" is half done
  (the tick stands down when idle). Reword it to the remaining per-minute
  part (CHR-13).
- `HANDOFF-middle-click-toggle.md`:
  - It gives the repo path `/home/projects/chronos`, says it "targets Shell
    45–50", and mentions an "uncommitted metadata 17→19". All three are
    wrong at `813464d`, which has 46–50 committed.
  - Fix the facts or move the file under `openspec/changes/` when that work
    starts.
- `README.md:30-31` says "time spent locked **or suspended** is recovered".
  A suspend without a lock is not recovered, it is simply counted (CHR-08).

---

## Product questions (no code until answered)

1. **CHR-07:** should a prefs edit of the tracked time mean "as of now"?
   Option 1 is recommended. Needed before A2.
2. **CHR-09:** should "pause while locked = off" also credit logouts,
   shutdowns and the extension being turned off? Needed before A2.
3. **Break alarm turned off mid-stretch still fires.** This follows
   `break-alarm` spec `:100-103` and is deliberate, but users usually expect
   a switch to take effect immediately. Settle it before A1, because the
   break module's settings subscription is where either answer is
   implemented.

## Suggested order

The phases follow the architecture review's own ranking: ARCH-1 is the top
recommendation, ARCH-2 is "the natural next step", ARCH-3 is "most valuable
after candidate 1", and ARCH-4 is independent. Phase 0 comes first because
those defects reach users today. None of them touches code that a refactor
would delete, apart from the few lines CHR-01 and CHR-05(a) add, which A1
then moves.

**Phase 0 — fixes on today's code** (each a small, separate change):

1. CHR-03 (try/catch in the log, plus a `finally` in `onTick`), then CHR-01
   (shared `Source`, withdraw on disable and resume).
2. CHR-02 with CHR-18 (TimeRow), then CHR-04 (`bindSentinelSwitch`). These are
   prefs only and are verified headlessly.
3. CHR-05(a), CHR-06, CHR-15, CHR-16, CHR-19. Run one nested-Shell driver
   session for the three behavioural ones.
4. Ask the three product questions.

**A1 — ARCH-1, alarm modules,** with amendments A, B and E. It absorbs
CHR-05(b)(c) and CHR-10, and moves the CHR-01 and CHR-15 code into the modules.
The goal module comes with `counterJumped()`, called by Chronos for now. The
three modules still answer `needsTick` here, so A1 changes no scheduling and
the `tick-scheduling` spec is untouched.

**A2 — ARCH-2, tracked-time counter,** after product questions 1 and 2. It
absorbs CHR-07 and CHR-09 and CHR-08's pause/resume half, re-homes CHR-06, and
takes over emitting `counterJumped()`. Write the missing "tracking" OpenSpec
capability here.

**A3 — ARCH-3, wakeup module,** with amendments C and D. It absorbs CHR-11,
CHR-12 and CHR-13, and CHR-08's wake half. `needsTick` becomes `nextWakeAt` in
the A1 modules. It needs A1, because the modules are where `nextWakeAt` lives,
and CHR-10, because the goal alarm must not depend on cadence.

**A4 — ARCH-4, state log,** at any point after Phase 0. It absorbs CHR-14 and
the log half of CHR-03.

**Any time:** CHR-17, CHR-20, CHR-21. ARCH-5 is optional; nothing here
depends on it.

```mermaid
flowchart LR
  subgraph P0[Phase 0]
    C03[CHR-03 log errors]
    C01[CHR-01 notif lifecycle]
    C18[CHR-18 TimeRow] --> C02[CHR-02 clamp] --> C04[CHR-04 sentinel]
    C05a[CHR-05a onPause]
    Q[product questions]
  end
  C01 --> A1
  C05a --> A1
  A1["A1 · ARCH-1 alarms<br/>CHR-05bc, CHR-10, amend A/B/E"]
  Q --> A2["A2 · ARCH-2 counter<br/>CHR-07, 09, 08 pause half"]
  A1 --> A2
  A1 --> A3["A3 · ARCH-3 wakeups<br/>CHR-11, 12, 13, 08 wake half; amend C/D"]
  C03 --> A4["A4 · ARCH-4 state log<br/>CHR-14"]
```
