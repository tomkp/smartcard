# smartcard's ReaderMonitor and waitForChange() in TLA+

TLA+ specifications of the native `ReaderMonitor`
([`src/reader_monitor.cpp`](../src/reader_monitor.cpp)) and of
`Context.waitForChange()`
([`src/async_workers.cpp`](../src/async_workers.cpp),
[`src/pcsc_context.cpp`](../src/pcsc_context.cpp)), model-checked with
TLC. `Design = "current"` models the code as it is now. For the monitor,
`Design = "v3.8"` models it as released in smartcard 3.8.0 (`master` at
`f3d782e`), where the specs found findings 1–4; the line links below point
at that commit. For `waitForChange()`, `Design = "pre161"` models it as it
was before #161 (see [waitForChange()](#waitforchange)). When the monitor or
`waitForChange()` changes, the specs should change in the same PR.

| Spec | Question |
|---|---|
| `MonitorLifecycle.tla` | Can `start()`, `stop()`, the destructor or Node's teardown deadlock, hang or crash? Covers the JS thread, the monitor thread, `mutex_`, `SCardCancel` and the thread-safe function (tsfn). |
| `MonitorEvents.tla` | Is JS told about every reader and card? Covers the monitor loop against pcscd. |
| `WaitLifecycle.tla` | Do `cancel()` and `close()` end every pending `waitForChange()`, does every call return, and can teardown hang or crash? Covers the JS thread, each wait's thread and PC/SC context, its `mutex_`, `SCardCancel`, pcsc-lite's locks and the wait's tsfn. |

## Running

You need Java 11 or later. `spec/check.sh` runs every config in `cfg/` and
checks that TLC returns the verdict written on the config's first line. An
optional second line, `\* Trace:`, gives text the counterexample must contain,
such as which crash it reaches. It takes about 8 minutes on a laptop and
10 to 15 in CI. CI
(`.github/workflows/spec.yml`) runs it when `spec/` changes. On first use,
`tlc.sh` downloads `tla2tools.jar` v1.7.4 into `.tools/` and checks its
SHA-256.

To see a counterexample:

```sh
cd spec
./tlc.sh MonitorEvents.tla cfg/Events-v3.8-swap.cfg -difftrace
```

`-difftrace` prints only the variables that changed in each step.

## Reading TLA+ with a Z background

| Z | TLA+ here |
|---|---|
| State schema | `VARIABLES`, plus `TypeOK` for the declarations |
| Initial state schema | `Init` |
| Operation schema `ΔS`, with pre- and postconditions | An action such as `StopJoin`. Unprimed names are the before-state, primed names are the after-state, and a conjunct like `thread # "running"` is the precondition. |
| `ΞS` for the parts left alone | `UNCHANGED <<...>>` |
| State invariant | An `INVARIANT` in a config, e.g. `NoCrash` or `WellFormed`. TLC checks it in every reachable state. |
| The system | `Next` is the disjunction of every operation. `Spec == Init /\ [][Next]_vars /\ fairness` |

Two ideas have no counterpart in Z:

- **Interleaving.** Each step is one action by one actor, and TLC tries every
  order. Atomicity is a modelling decision: whatever one action does happens
  indivisibly.
- **Liveness.** Z says what an operation may do. TLA+ can also say what must
  *eventually* happen, using `~>` ("leads to") and `<>[]` ("eventually
  always"). That is how "`stop()` always returns" and "JS eventually learns
  which card is in the reader" are written. Liveness needs fairness: `WF`
  says that a thread able to run does eventually run. The world (readers and
  cards) gets no fairness, so it is allowed to do nothing.

## Results

| Config | Checks | Verdict |
|---|---|---|
| `Lifecycle-current` | The code as it is, with 3 sessions and 4 PC/SC events | No errors (147k states) |
| `Lifecycle-pre139` | The code before PR #139 | Use-after-free: the tsfn finalizer runs after the destructor |
| `Lifecycle-pre139-restart` | The same code, with JS restarting the monitor | `std::terminate`: a stale finalizer stops the new session |
| `Lifecycle-boundedq` | What if the tsfn queue were bounded? | Deadlock |
| `Lifecycle-notimeout` | What if the wait had no timeout? | `stop()` can hang forever |
| `Lifecycle-teardown` | Node tears down the environment while the monitor runs | No errors |
| `Lifecycle-v3.8-teardown` | 3.8.0: the same | Use-after-free (finding 4) |
| `Lifecycle-hookorder` | What if `start()` added its teardown hook before creating the tsfn? | No errors: the order doesn't matter |
| `Lifecycle-pre157-delivery` | Teardown with events still queued, delivered as before #157 | `std::terminate` (finding 5) |
| `Lifecycle-pre157-leak` | The same: the events Node drains | Leaked (finding 5) |
| `Events-current` | The current monitor, with pcsc-lite 2.3.0 or later: every event makes sense, JS learns every reader and card, and the loop keeps waiting (3 readers, 6 world steps) | No errors |
| `Events-oldpcsc` | The same with pcsc-lite before 2.3.0, which doesn't count reader events | No errors |
| `Events-nopoll` | What if the monitor relied on pcsc-lite's reader event count instead of re-listing the readers? | Violated: a reader plugged in before the first wait is never announced |
| `Events-seeded` | The same, with the count read once before the first listing: are readers announced? | No errors |
| `Events-seeded-swap` | The same: does JS learn which card is in the reader? | Violated: a swap in a reader plugged in with its card is missed |
| `Events-replug` | The same, counting a reader replugged between waits | Violated: the one gap left (see Fixes) |
| `Events-v3.8-swap` | 3.8.0: JS learns which card is in the reader | Violated (finding 1) |
| `Events-v3.8-newreader` | 3.8.0: JS learns about every reader that is plugged in | Violated (finding 2) |
| `Events-v3.8-gonereader` | 3.8.0: JS learns about every reader that goes away | Violated (finding 3) |
| `Events-v3.8-deaf` | 3.8.0: JS learns whether each reader holds a card | Violated (finding 3) |
| `Wait-current` | `waitForChange()` with 2 waits, `cancel()`, `close()` and `listReaders()`, and `cancel()` retrying until the wait returns: every call returns, `cancel()` and `close()` end every pending wait, every wait is settled and freed, and no thread blocks on a lock holding pcsc-lite's global lock | No errors (120k states) |
| `Wait-teardown` | The same, with Node tearing the environment down | No errors |
| `Wait-wide` | The invariants alone, with more of pcscd, a teardown, and `cancel()` giving up after 2 attempts as the code does after 200 | No errors (3M states) |
| `Wait-giveup` | What if a wait doesn't reach the point where it can be cancelled before `cancel()` stops trying? | Violated: the wait goes on (see [waitForChange()](#waitforchange)) |
| `Wait-pre161-cancel` | Before #161: a `cancel()` that comes before the wait begins | Violated: the wait goes on |
| `Wait-pre161-list` | Before #161: `listReaders()` with a wait pending | The JS thread blocks until the wait ends |
| `Wait-pre161-close` | Before #161: `close()` with a wait pending | The same |
| `Wait-pre161-twowaits` | Before #161: `cancel()` with two waits pending | The JS thread blocks until the first wait ends |

The two pre-#139 configs reproduce, step for step, the two bugs that #139's
commit message describes. A human reviewer found those bugs; TLC finds them
in under a second. The current code passes the same checks.

## Findings

All five findings were in the monitor up to 3.8.0 and are fixed (see Fixes
below); their configs keep them as regression checks, against
`Design = "v3.8"` (findings 1–4) or `SafeDelivery = FALSE` (finding 5).

Findings 1–3 all come from the same window: the time between one
`SCardGetStatusChange` returning and the next one starting. That covers
emitting events, the re-read after a timeout, the 1 s sleep after any PC/SC
error ([`reader_monitor.cpp:334`](https://github.com/tomkp/smartcard/blob/f3d782eb1a57603ae1934dc90dba2feeb9715281/src/reader_monitor.cpp#L334)), and at startup the gap between
`UpdateReaderList` and the first wait. In normal running the window lasts
milliseconds. After an error it lasts about a second. Tests rarely hit
interleavings like these, but a model checker always does.

The PC/SC behaviour behind findings 1–3 comes from pcsc-lite's source
([`src/winscard_clnt.c`](https://github.com/LudovicRousseau/PCSC/blob/master/src/winscard_clnt.c)).

### 1. A card swapped between two waits is never reported

This is `Events-v3.8-swap`:

1. Reader r1 is plugged in with card 1. pcscd's event counter for r1 is 1.
2. The monitor starts and JS is told `reader-attached r1` with card 1.
3. Card 1 is removed and card 2 is inserted before the next wait. The counter
   is now 3.
4. The wait returns at once with r1 CHANGED, because pcsc-lite compares the
   counter in the upper 16 bits. `DetectCardStateChange` compares only the
   PRESENT bit, so present → present produces no event. The new `lastState`
   is committed.
5. From then on every wait blocks and times out. JS still believes card 1 is
   in the reader.

pcsc-lite documents the counter for exactly this purpose ("can be used to
detect a card removal/insertion between two calls"). The monitor stores the
counter in `lastState` but ignores it when deciding whether to emit.

### 2. A reader plugged in between two waits is never announced

This is `Events-v3.8-newreader`. The monitor starts with no readers, and r1 is
plugged in before the first wait. The PnP entry is passed
`SCARD_STATE_UNAWARE` ([`reader_monitor.cpp:266`](https://github.com/tomkp/smartcard/blob/f3d782eb1a57603ae1934dc90dba2feeb9715281/src/reader_monitor.cpp#L266)). pcsc-lite flags it only if
the reader count changes *during* the call, counted from the start of that
call, so the wait blocks. On timeout, `RefreshAllReaderStates` re-reads only
the readers already tracked. r1 stays unannounced until some other reader
event happens.

### 3. A reader unplugged between two waits makes the monitor go deaf

This is `Events-v3.8-gonereader` and `Events-v3.8-deaf`. Before waiting, pcsc-lite
checks every reader name it is passed. If one no longer exists, the whole
`SCardGetStatusChange` call fails with `SCARD_E_UNKNOWN_READER`. So once a
tracked reader is unplugged between waits, every main wait fails. The error
path ([`reader_monitor.cpp:291-336`](https://github.com/tomkp/smartcard/blob/f3d782eb1a57603ae1934dc90dba2feeb9715281/src/reader_monitor.cpp#L291-L336)) emits an `error` event,
sleeps 1 s and tries again with the same reader list. That error isn't
context-fatal, so the reader list is never refreshed. The periodic
`RefreshAllReaderStates` fails the same way and changes nothing.

The monitor stays in this state until the reader is plugged back in or the
monitor is restarted. Meanwhile:

- JS gets one `error` event per second, with code `0x80100009`.
- JS is never told the reader has gone (`Events-v3.8-gonereader`). If it held a
  card, there is no `card-removed` either.
- Card events on every other reader are lost (`Events-v3.8-deaf`). In TLC's trace,
  readers r1 and r2 are announced and a card goes into r1. Then r2 is
  unplugged before the next wait. The wait fails (`failed = TRUE`), and JS
  never hears about the card in r1.

The code comment says "the PnP path handles vanished readers". That holds only
when the reader vanishes *during* a wait: pcsc-lite then reports that reader
as UNKNOWN and the PnP entry fires.

### 4. Node tearing down the environment while the monitor runs: use-after-free

This is `Lifecycle-v3.8-teardown`. JS calls `start()`, then Node tears down the
environment before the monitor thread has emitted its first
`reader-attached`. The thread then calls `BlockingCall` on a tsfn that Node
has already deleted. If the destructor runs after that, its
`tsfn_.Release()` ([`reader_monitor.cpp:75-78`](https://github.com/tomkp/smartcard/blob/f3d782eb1a57603ae1934dc90dba2feeb9715281/src/reader_monitor.cpp#L75-L78)) touches the deleted tsfn as
well.

At teardown, Node deletes the tsfn whatever its thread count. In
[`src/node_api.cc`](https://github.com/nodejs/node/blob/v22.x/src/node_api.cc),
the tsfn's cleanup hook, `Cleanup`, calls `CloseHandlesAndMaybeDelete(true)`,
which marks it closing and schedules `uv_close`. Once every cleanup hook
has run, Node closes handles
([`Environment::RunCleanup`](https://github.com/nodejs/node/blob/v22.x/src/env.cc)),
and the close callback runs `Finalize`, then `EmptyQueueAndDelete`, then
`delete this`. Until then a push to the closing tsfn is refused
(`napi_closing`), which is harmless. The finalizer's `sessionActive = false` is only checked at the top of the loop
and just after the wait, so a thread that has already passed those checks
still pushes.

In practice the trigger is a `worker_thread` that uses smartcard and exits,
or is terminated, without calling `stop()`. How it fails depends on the
Node version:

- **Node 20 and 22** behave as described above, which is what the model
  follows. The destructor runs from inside the tsfn's own destructor (it
  drops the last reference to the Node-API environment), so `Release()`
  reaches an object that is being destroyed and survives by luck. The
  thread-side push stays a race; TLC's shortest trace takes it.
- **Node 24.15 and later** keep a tsfn alive while a thread still holds it,
  but run the environment's finalizers while holding the tsfn's own mutex.
  `~ReaderMonitor`'s `Release()` locks that mutex again. That fails every
  time: on macOS the process aborts in `uv_mutex_lock` (SIGABRT, Node
  24.22, a release build), and on Linux the worker's teardown deadlocks,
  so the process hangs (CI, Node 24). It is
  [nodejs/node#65100](https://github.com/nodejs/node/issues/65100), fixed
  on Node's main branch by
  [#65967](https://github.com/nodejs/node/pull/65967) but not yet released
  in 24.x.

### 5. Teardown with events still queued: std::terminate, and a leak

This one was found by testing, after the fix for finding 4, and the model
missed it because it assumed Node dispatches nothing once teardown begins.
It does: as the environment starts to tear down, after JS can no longer
run, Node runs the event loop once more, and the monitor's queued events
are dispatched into it.

The trigger is a worker that ends while its monitor still has events
queued, e.g. its event loop was busy when the monitor emitted
`reader-attached`. Delivering one called into JS, which failed;
`callback.Call()` turned that into a C++ exception, and node-addon-api,
unable to throw it into JS, threw a new one into Node: `std::terminate`,
on Node 20, 22 and 24. Events Node drained without an environment at all
were never freed: node-addon-api's `ThreadSafeFunction` returns without
deleting them. The async operations (`waitForChange()` and the rest) had
the same crash when a worker ended with one in flight.

`Lifecycle-pre157-delivery` and `Lifecycle-pre157-leak` show both, with
`SafeDelivery = FALSE`. The model now has a `dying` phase (JS can't run,
the loop runs once more) before the cleanup hooks.

### Details that look incidental but that correctness depends on

- **The unlimited queue** (`0` at [`reader_monitor.cpp:121`](https://github.com/tomkp/smartcard/blob/f3d782eb1a57603ae1934dc90dba2feeb9715281/src/reader_monitor.cpp#L121)). The monitor calls
  `BlockingCall` while holding `mutex_` (when emitting `reader-attached`,
  card events and resync events). With any bound, the queue can fill while
  the JS thread sits in `stop()` waiting for `mutex_`, and neither side can
  move (`Lifecycle-boundedq`). The comment says "Unlimited queue size" but
  not that it must stay unlimited.
- **The 1000 ms timeout** ([`:271`](https://github.com/tomkp/smartcard/blob/f3d782eb1a57603ae1934dc90dba2feeb9715281/src/reader_monitor.cpp#L271)). `SCardCancel` interrupts only a call that
  is already blocked. pcsc-lite returns early when nothing can be cancelled.
  If `stop()` lands between the loop check and `SCardGetStatusChange`, the
  cancel does nothing and `join()` waits for the timeout. With `INFINITE` it
  would wait forever (`Lifecycle-notimeout`). So `stop()` can block the JS
  thread for up to about 1 s, by design.
- **When the teardown hook joins** (fix 4). The hook must join the
  monitor thread before Node closes handles, and Node closes them only
  once every cleanup hook has run. So the order of `start()`'s hook and
  the tsfn's own doesn't matter (`Lifecycle-hookorder` passes): the tsfn's
  hook only starts closing it. Taking the join out of the hook does
  matter: TLC then finds the use-after-free again.

## Fixes

The code now does the following. `Events-current` passes every event
property with 3 readers and 6 world steps, and `Lifecycle-teardown` covers
fix 4.

1. **Swaps.** `DetectCardStateChange` (`src/reader_state_utils.h`) returns
   `Replaced` when a card is present at both readings and pcsc-lite's event
   counter (`dwEventState >> 16`) moved *forward* in between.
   `ApplyCardStateChange` and `ResyncReaderList` then emit `card-removed`
   followed by `card-inserted`. pcscd restarts the counter at 0 when it
   re-creates a reader (plugged back in, or pcscd restarted) and doesn't
   count a card already inside, so a restarted counter reads as a backward
   jump and is never taken for a swap. Native unit tests cover the detection.
2. **Missed attaches.** The timeout path and the periodic refresh call
   `ResyncReaderList`, which re-lists the readers, in place of
   `RefreshAllReaderStates`. A reader plugged in between waits is announced
   within about a second.
3. **Missed detaches.** When `SCardGetStatusChange` fails with
   `SCARD_E_UNKNOWN_READER`, the monitor calls `ResyncReaderList` and waits
   again at once. An unplug is routine, so there is no `error` event and no
   sleep. If the very next wait fails the same way, it falls back to the
   error path (one `error` a second, still re-listing), so a lasting failure
   can't spin.
4. **Teardown.** `start()` adds an environment cleanup hook
   (`napi_add_env_cleanup_hook`) after creating the tsfn. At teardown it
   stops the monitor as `stop()` does (cancel, join, release). Node deletes
   the tsfn only once every cleanup hook has run, so the monitor thread is
   gone by then. `stop()` and the destructor remove the hook.
   `Lifecycle-teardown` checks this design, including that the hook returns
   (`TeardownReturns`); with the join taken out of the hook, TLC finds the
   use-after-free again. A worker that exits or is terminated with its
   monitor running now exits cleanly on Node 20, 22 and 24, under ASan
   too (and, since fix 5, with events still queued). The fix doesn't rely
   on how any Node version destroys a tsfn.
5. **Delivery during teardown** (#157). The monitor's tsfn is a
   `TypedThreadSafeFunction` whose delivery function owns each event: it
   frees it when Node drains the queue with no environment, and calls the
   callback through `napi_call_function`, so a call the dying environment
   refuses is dropped rather than turned into a C++ exception. The build
   defines `NODE_API_SWALLOW_UNTHROWABLE_EXCEPTIONS`, so node-addon-api no
   longer rethrows into Node when a callback can't throw into JS; that
   covers the async operations too. `Lifecycle-teardown` checks
   `SafeDelivery` with `EventsFreed`.

What is still not covered:

- **Swaps on Windows and macOS.** Fix 1 relies on the event counter, which
  only pcsc-lite documents for reader entries; Windows uses the PnP entry's
  high word for the reader count, so the counter is only trusted on Linux
  (`SMARTCARD_PCSC_COUNTS_CARD_EVENTS` in `src/platform/pcsc.h`). Comparing
  ATRs instead was rejected: `SCardReconnect` with a reset can change a card's
  ATR (cold vs warm), which would report a swap that never happened.
- **A swap through a replugged reader** (`Events-replug`). If a reader is
  unplugged, plugged back and given a different card between two waits,
  its restarted counter need not move forward, and the swap is invisible.
  That takes three physical actions inside the window, so the main property,
  `CardsConverge`, excuses a replugged reader with a ghost variable until JS
  is next told an event about it, and `Events-replug` keeps the gap visible.

With fix 2 in place the PnP entry is a latency optimisation. Since then
the monitor also uses it to see reader changes between waits sooner.
pcsc-lite 2.3.0 and later count readers added or removed, and report the
count in the upper 16 bits of the PnP entry's `dwEventState`. The monitor
passes it back as that entry's `dwCurrentState`, so a reader plugged in or
unplugged between two waits ends the next wait at once, instead of at the
next re-list up to a second later. Older pcsc-lite reports 0, which turns
the check off (`Events-oldpcsc`). Windows reports the number of readers in
that word instead, and macOS doesn't support the PnP entry, so the monitor
does this only with pcsc-lite (`SMARTCARD_PCSC_PNP_COUNTS_READER_EVENTS`).

The re-list stays: on timeout, and every 10 waits. The model shows it has
to, even with pcsc-lite 2.3.0 or later.

- `Events-nopoll` drops it and relies on the count. A reader plugged in
  between the first `UpdateReaderList` and the first wait is never
  announced, because the monitor has no count to pass back yet.
- `Events-seeded` also reads the count before that first listing. Then
  the count alone announces every reader and notices every one that goes,
  which checks that feeding it back works.
- `Events-seeded-swap` finds a second gap. A reader plugged in with a card
  already inside has a card event counter of 0, and pcsc-lite compares a
  reader's counter only when the one passed in is nonzero. So if that card
  is swapped between two waits, the wait doesn't end, and only the
  re-list's fresh read catches the swap.

Like `stop()`, the teardown hook waits for the monitor thread: normally
up to the 1 s wait timeout. (The 1 s pause between retries on the error
path is cut short.) So a worker with a running monitor can take up to a
second to exit.

## waitForChange()

`WaitLifecycle.tla` models `waitForChange()`, `cancel()`, `close()` and
`listReaders()` on one `Context`, Node's event loop and environment
teardown, and the part of pcsc-lite that matters for them. In
[`src/winscard_clnt.c`](https://github.com/LudovicRousseau/PCSC/blob/master/src/winscard_clnt.c),
every call takes a global lock. `SCardGetStatusChange` and
`SCardReleaseContext` then lock their context while still holding it, and
a wait keeps its context locked for as long as it lasts. `SCardCancel`
ends a wait only while the wait is blocked on pcscd, which it marks with
the context's `cancellable` flag. At any other moment, such as while the
wait is registering with pcscd or comparing reader states, the cancel does
nothing. The model assumes pcscd answers: each call's exchange with it is
one step.

### Before #161

#161 fixed three bugs, found by tests. The model reproduces each one, step
for step, against `Design = "pre161"` (#158, at `698e2d9`, where every wait
used the `Context`'s own PC/SC context):

- **A `cancel()` that comes too early is lost** (`Wait-pre161-cancel`).
  `cancel()` called `SCardCancel` once. If the wait had locked the context
  but wasn't yet blocked on pcscd, the cancel did nothing, and the wait
  went on (with no timeout, forever). On macOS `waitForChange();
  cancel()` did this every time.
- **`listReaders()` and `close()` block** (`Wait-pre161-list`,
  `Wait-pre161-close`). Each locks
  the context the wait holds, so the JS thread waited until the wait
  ended.
- **A second wait blocks every PC/SC call** (`Wait-pre161-twowaits`). The
  second wait's thread blocks on the context's lock while holding the
  global lock, so `cancel()`, which needs the global lock, blocks the JS
  thread until the first wait ends: with no timeout, forever.

### The current design

Each wait establishes and releases a PC/SC context of its own, on its own
thread. `cancel()` and `close()` call `CancelUntilReturned` on each pending
wait. It sets `cancelled_`, which the wait checks before it calls
`SCardGetStatusChange`, and calls `SCardCancel` every 5 ms until the wait
has returned. `Wait-current` and `Wait-teardown` check that:

- every `cancel()`, `close()` and `listReaders()` returns (`JsReturns`)
- `cancel()` and `close()` end every wait pending at the time
  (`CancelEnds`)
- every wait that returns is settled and freed (`Delivered`), and only a
  cancelled one resolves with `null` (`NullOnlyIfCancelled`)
- no thread ever blocks on a lock while holding pcsc-lite's global lock
  (`GlobalLockFree`), and only a wait locks its own context
  (`OwnContextsUnshared`), so a pending wait can't hold up any other
  PC/SC call in the process, the monitor's included. This assumes pcscd
  answers: `SCardEstablishContext`, which each wait now calls, holds the
  global lock through its round trips to pcscd, so a pcscd that stops
  answering stalls every PC/SC call in the process, as it would anyway.
- `SCardCancel` is never called on a released context (`NoCrash`). PC/SC
  reuses handle values, so such a call could cancel someone else's wait.
- at teardown, every wait is cancelled, joined and freed
  (`TeardownFrees`), and teardown completes (`TeardownReturns`)

`Wait-current` and `Wait-teardown` let the retry go on until the wait
returns (`MaxAttempts = 0`). The code gives up after 200 attempts, about a
second, so that `cancel()` can't block the JS thread for longer. The model
has no clock, so with any limit TLC finds the case where the retries run
out first (`Wait-giveup`). The wait has read `cancelled_` before `cancel()`
set it, and is still inside `SCardGetStatusChange`, not yet blocked on
pcscd, every time `SCardCancel` is called. Then `cancel()` returns, the wait
goes on, and with no timeout its promise stays pending until a reader or
card changes. That needs the wait to take more than a second to get from
`cancelled_` to blocking on pcscd, for instance if pcscd is that slow to
answer. A teardown has no limit (`OnEnvCleanup` keeps trying), so this
doesn't affect it.

The liveness properties are checked with one pcscd event in all
(`MaxEvents = 1`), to keep CI short. `Wait-current` also passes with two,
checked by hand (322k states, about 6 minutes). `Wait-wide` checks the
invariants with three.

At teardown, Node runs every cleanup hook before any tsfn's finalizer. The
tsfn's own hook only starts closing it (`Cleanup` in `node_api.cc`), and
`OnDone` runs afterwards, when Node closes its handles. That is so on Node
22 and 24, and the model follows it, so the order of `Start()`'s two hooks
doesn't matter here.

`WaitLifecycle.tla` leaves out the paths where `Start()` can't add its
cleanup hook or start a thread (the promise is rejected at once), the GC of
a `Context` with waits pending, and what `Settle` does when `OnDone` runs
after JS has stopped running (it fails, and the model assumes `OnDone`'s
`try`/`catch` swallows that). Like the other specs, it models pcsc-lite
only.

## What the model leaves out

- **Other platforms.** Only pcsc-lite's PC/SC semantics are modelled.
  Windows WinSCard and macOS behave differently around the PnP entry and the
  event counter, and may not fail a whole call for an unknown reader.
- **Counter wrap-around.** pcscd's reader event count is 16 bits and wraps
  back to 1. The model treats two counts as different whenever a reader was
  added or removed in between, so a wait that spans exactly 32767 reader
  events is out of scope.
- **The service-outage recovery path** in `MonitorEvents`. `MonitorLifecycle`
  has it only abstractly. It is tested instead: `test/virtual` restarts
  pcscd under a running monitor with a virtual card in the reader.
- **The JS layer** (`lib/devices.ts`). A hypothesis that was listed here
  for modelling turned out true, and was found by a unit test instead:
  after a same-tick `stop()`/`start()`, events still queued in the old
  monitor's tsfn are delivered, because Node keeps dispatching a released
  tsfn until its queue drains. They reached `_processEvent` with `_running`
  already true again, so a stale `monitor-recovered` closed the new
  session's context. Events now carry the generation of the session that
  started their monitor, and other sessions drop them.
- **Larger sizes.** TLC checks every behaviour, but only within the bounds:
  2–3 sessions, 1–3 readers and at most 6 world steps. The bet (the "small
  scope hypothesis") is that bugs show up at small sizes. Every finding here
  needed 4 steps or fewer.
- **Finer atomicity.** Each action is indivisible. For example,
  `UpdateReaderList`'s list-then-query is a single step, so a reader
  vanishing between the two (which fails the query; the code then keeps its
  current map until the next resync) isn't explored.
