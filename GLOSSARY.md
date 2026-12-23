# Loop

A personal fork of the Loop automated insulin delivery app, run with an Omnipod pod. Its main change from upstream is **pod communication throttling**.

## Loop cycle

**Loop cycle**:
One run of the algorithm, started by each new CGM reading: it predicts glucose and recommends an **automatic dose**.
_Avoid_: loop interval, loop run

**Display-only cycle**:
A **loop cycle** that updates prediction and recommendation but neither contacts the pod nor enacts a dose.
_Avoid_: dry run, preview loop

**Loop completion**:
A **loop cycle** that ended without error, whether or not it was a **display-only cycle**. In closed loop, after a failed **pod communication**, only a cycle that enacts a dose counts, until a **pod communication** succeeds again.

**Loop ring**:
The status-screen indicator of the age of the last **loop completion**, coloured by **freshness**.
_Avoid_: loop circle, loop completion HUD, status ring

**Freshness**:
How recent the last **loop completion** is: fresh, aging or stale.

## Pod communication

**Pod communication**:
An exchange with the pod that reads fresh **pump data** or sends it a command.
_Avoid_: pod sync (when a command is meant)

**Pump data**:
What the pod reports about its state: reservoir level and the doses it delivered.

**Pod communication throttling**:
Limiting non-urgent **pod communication** to once per **pod communication interval**, to save pod battery and Bluetooth traffic.
_Avoid_: custom loop interval, reduced pod communication

**Pod communication interval**:
The user-set minimum time, 5 to 60 minutes, between two non-urgent **pod communications**.
_Avoid_: loop interval, custom loop interval

**Routine sync**:
A **pod communication** that only refreshes **pump data**, made once the **pod communication interval** has passed and no dose is due.
_Avoid_: freshness sync, background sync

**Background sync skipping**:
The user option to make no **routine sync** while the app is in the background.
_Avoid_: suppress pod communication

## Dosing

**Automatic dose**:
A temp basal change or automatic bolus that the loop enacts without the user.

**Dose urgency**:
How soon a recommended **automatic dose** must reach the pod: **urgent dose**, can wait, or no dose.

**Urgent dose**:
An **automatic dose** that reduces insulin (a suspend, or stopping a temp basal above scheduled basal) and so is sent at once, regardless of the **pod communication interval**.

**Lost insulin**:
Insulin the pod delivered that never arrived, e.g. through a leaking cannula. The user or the automatic booking books it; Loop subtracts it at the times it was delivered and so leaves it out of insulin on board and insulin effects (ADR 0002).
_Avoid_: fake carbs (the workaround it replaces), leaked bolus

**Candidate dose**:
A dose the pod delivered from three hours before an unexplained rise until now, which a leak since then could have swallowed. Insulin entered by hand (a pen, inhaled insulin) never ran through the cannula and is never a candidate dose. **Lost insulin** is taken off every candidate dose in proportion to what it delivered: a leak loses the same share of everything that runs through it, so no dose is emptied before the next is touched. Insulin that has shown less than 5 % of its effect is no candidate: nothing has been observed about it yet, and booking it would cancel a correction just given.

**Portion**:
The part of **candidate doses** or of a **lost insulin** entry at one delivery time. A bolus is one portion; a lasting dose (basal, temp basal) is cut into **slices**. Each portion of an entry is subtracted as one negative bolus at its own time, so an entry can have dozens of portions; the screens sum them per half hour on the clock, and the insulin delivery chart shows a whole entry as one point at the start of the leak.

**Slice**:
A five-minute piece of a lasting dose, dated at its start, cut so that each part of a basal or temp basal can be judged and booked at the time it was delivered. Slices are anchored at the dose's own start; only where a window begins inside a slice is that slice cut short and dated at the window's start.

**Dynamic ISF**:
An insulin sensitivity derived from current glucose and total daily dose, after Trio's oref algorithm, used in place of the profile's fixed sensitivity.
_Avoid_: DISF, auto ISF
