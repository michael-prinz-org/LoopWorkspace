# Lost insulin is subtracted where it was delivered

When insulin leaks at the pod site, Loop still counts it as active insulin and holds back. The fork lets the user, or an automatic booking from the insulin effect monitor's estimate, book **lost insulin**: units the pod delivered that never arrived. Lost insulin never acted — not for a second — so an entry is subtracted as negative boluses at the times the insulin was **delivered**, one per dose the amount is taken from. Loop reads those doses when it computes insulin on board and insulin effects, so it doses for the missing insulin by itself (issue #3, reworked in issue #4).

The entries live in their own store in Loop, not in DoseStore: the pump's records, Apple Health and remote uploads stay what the pod reported. A wrapper (`LostInsulinAdjustedDoseStore`) adds them for everything that computes insulin on board or insulin effects: the loop cycle, the forecast and recommendations, the status charts, carb absorption, the statistics and the Therapy Optimizer. LoopAlgorithm, which is upstream, stays unchanged: its insulin math is linear in a dose's volume, so a negative bolus lowers insulin on board by its remaining share and takes its effect out of the insulin effect history.

## Why the delivery time, not the leak

A negative dose dated after the dose it cancels removes `units × percentEffectRemaining(t − date)` at every `t`, and that share falls monotonically — so the later the date, the more it removes, and for a while it keeps removing after the real dose has decayed away. Dating at the leak therefore overstated the loss twice over: the estimate divided the missing effect by a share measured from too late a point, and insulin on board could end up below zero. A 5 U bolus three hours before the leak has about 0.65 U active; booking that 0.65 U dated half an hour ago left net insulin on board at about −0.12 U three hours later, which also opened `maxActiveInsulin − activeInsulin` beyond the configured limit.

Placing each part of the amount at the time that part was delivered makes the negative cancel the pump's own dose exactly. Insulin on board then falls by precisely what those doses still hold and can never go below zero, because an entry never takes more from a dose than the dose delivered.

## How the amount is found

1. The rise that is not explained: walking back from the latest counteraction rate while each interval exceeds what the entered carbs explain there. The carb effect comes from Loop's own dynamic absorption (`output.effects.carbStatus`, recomputed over the whole lookback), interval by interval — not from a flat allowance derived from the carbs that happen to be on board now. Otherwise a meal that has absorbed while glucose is still rising leaves its whole tail counted as unexplained. This applies to the estimate only: the monitor's own checks keep the flat allowance they had before lost insulin (carbs on board × ISF / carb ratio over `carbAllowanceDuration`). Dynamic absorption is fitted to the observed rise, so as the monitor's carb allowance it can explain away the very rises the monitor exists to flag.
2. Divided by the insulin sensitivity, that rise is the insulin effect missing so far.
3. The candidate doses are everything the pod delivered from three hours before the rise until now, cut into five-minute slices at their delivery times, less what is already booked as lost. Insulin entered by hand — a pen, inhaled insulin — never ran through the cannula and is never a candidate; it stays in insulin on board as usual. The slices are held youngest first, but that is only the order they are shown and stored in — it decides nothing about the amount.
4. A slice counts only once it has shown at least **5 %** of its effect (`LostInsulinEstimator.minimumShownShare`), roughly the last 25 minutes of delivery held back. See "Why insulin just given is no candidate".
5. Loss already booked is taken off the very insulin it was booked from, matched by delivery time: each negative bolus sits at the time of the portion it was booked for. See "Why the deduction is matched by time".
6. **One share for the whole pool.** Each slice would by now have shown `1 − percentEffectRemaining` of its effect, counted from its delivery. Summed over the pool, weighted by units, that is the effect the pool would have shown had all of it arrived. The missing effect over that sum is the share lost; the share times what the pool delivered is the amount. It is taken off every slice in proportion to what that slice delivered, so each gives up the same share of itself (`LostInsulinEstimator.unitsLost` and `spread`). See "Why one share, not dose by dose".
7. The result is rounded down to 0.05 U, and an estimate below **0.1 U** (`LostInsulinEstimator.minimumUnits`) is not offered at all. Below that the amount is within the noise of the measurement it came from, and a bolus that small would not be worth a pod change. The same floor applies to an automatic booking after its own limits have been applied.

## Why one share, not dose by dose

A leaking cannula does not swallow whole doses and spare others. It loses a **share** of everything that runs through it, and that share is almost never 1. The user said so plainly after seeing the feature work: when a dose is lost, it is far more likely that only part of it was lost.

The first implementation assumed the opposite. It walked the pool youngest first and asked each slice "how many units of this, if lost, would show the effect still missing?" — taking the slice whole when the answer exceeded it and moving on. Partial loss existed only for the last, oldest slice; every younger one was emptied to 100 % first.

That is the most aggressive reading the data allows. The problem is underdetermined — one observation, the missing effect, against one unknown per slice — and loading the youngest slices to the brim maximises the total booked, because young insulin has shown the least and therefore takes the most units to explain anything. For one observation of 1 U of missing effect against two 2 U boluses an hour apart, the three plausible rules give:

| Rule | booked |
|---|---|
| empty the youngest first (as built) | 3.00 U |
| the same share of every dose | 2.55 U |
| the oldest first, the least that explains it | 1.80 U |

Nearly double, from the same measurement. Emptying the oldest first is the most conservative but says the leak ate the old insulin and spared the fresh, which is backwards. One share for the whole pool is what the physics actually says, and it sits in between.

It also behaves better. The share is `missingEffect / Σ(units × shown)` — a division by the pool's whole shown effect, not by one dose's share, so a single young slice that has shown almost nothing can no longer drive the result. And because the share never exceeds 1, no delivery time ever gives up more than it delivered: insulin on board staying non-negative now follows from the construction instead of from a separate argument about dating.

Consequently `LostInsulinEstimator.take` is gone. Both the estimate and a manual booking distribute their amount with `spread`, proportionally over every candidate, so a booking's negative boluses sit on all the candidate delivery times rather than on the youngest few.

## Why insulin just given is no candidate

A correction the user has just delivered used to be the *first* thing a booking took, because the pool was emptied youngest first. That was wrong in both directions, and the field symptom was an estimate going from 3.1 U to 3.5 U across one reading after a 1 U correction, helped along by the active-insulin cap moving up by the same bolus.

Taken as evidence such a dose is worthless: a bolus five minutes old has shown about 1 % of its effect, so it explains almost nothing of the gap. Yet it still pushes the amount up. It adds its units to what the pool delivered while adding next to nothing to what the pool has shown, so under one share for the whole pool it raises the booked amount by the share times its own size — less than the old rule's near 1:1, but on no observation at all.

Taken as loss it is a guess: nothing has been observed about that insulin yet, either way. And booking it cancels part of it, so Loop no longer sees the correction that was just given and recommends it a second time. With a real leak that is right — the insulin went into the same leaking cannula. With a false alarm it is the stacking this design is most afraid of, and it is self-inflicted: the user's own correction triggers the larger number that erases it.

So a slice counts only once it has shown `minimumShownShare` of its effect. Below that it is neither evidence nor bookable; one or two cycles later it becomes an ordinary candidate. The cost is that a genuine leak's very youngest insulin goes unbooked for roughly half an hour — insulin whose loss cannot be seen yet anyway. An automatic bolus is no different: `input.doses` carries no mark of who ordered a dose, and a leak does not care either.

## Why the deduction is matched by time

Loss already booked used to be deducted as a single total, taken off the youngest end of the pool — on the reasoning that the earlier booking had taken the youngest insulin. That holds only until the next dose arrives. After a booking, any new delivery *is* the youngest, so the deduction came off that new dose instead of the one actually booked: the new insulin was quietly removed from the pool while the booked dose stayed fully bookable, and the same units could be booked twice.

Each negative bolus sits at the time of the portion it was booked for, so the deduction is matched by delivery time instead, within a second. What finds no portion at its time still comes off the leading portions, so what is left to lose is never overstated. That fallback is needed because the candidate window's start can cut a lasting dose's first slice at a different point than it did when the booking was made, which gives that one slice a different time.

## Consequences

- **If the candidates cannot account for the missing effect, there is no estimate at all.** Insulin that was never delivered cannot explain the rise, and the case where much rise meets little insulin is exactly the false alarm (carbs not entered, illness, sensor error). This replaces the former `minimumEffectShown` guard, which existed only to bound a division. `minimumShownShare` is not that guard returning: it decides which doses may be *booked*, not how a number is divided.
- A pure **basal** leak will practically never produce an estimate: the insulin delivered in the window is too small and too young to cover the gap. The feature is thereby aimed at leaked **boluses**, which is where insulin on board is genuinely wrong. This narrowing is deliberate.
- Only the part of the lost insulin still to act is taken out of insulin on board. The part that would already have acted shows in current glucose, and Loop corrects that as usual.
- Retrospective correction, the monitor and dynamic carb absorption see the corrected insulin effect history. Once the loss is booked, the monitor calms down, so it does not suggest the same loss twice.
- Lower insulin on board also raises the headroom under the maximum active insulin limit. This is intended and bounded: an entry gives back the headroom the lost insulin was holding, and no more.
- Booking never contacts the pod (ADR 0001). After a manual booking, the bolus screen opens, and a bolus the user delivers goes to the pod at once. The higher dose that follows an automatic booking waits for the next pod communication interval.
- **A false alarm means insulin stacking.** With a real leak, removing the phantom insulin on board is right. With unannounced carbs, illness or a sensor error the insulin on board is real, and removing it makes Loop dose a second time for the same rise while the first insulin is still coming. Hence the caps and the narrow gate on the automatic booking.
- An entry now carries one negative bolus per candidate slice rather than per emptied dose, so a booking that reaches back over basal as well as boluses produces many small negatives instead of a few large ones. They are cheap — they only ever enter dose math, never the pod — but the dose chart shows each of them, so a booking looks like a scatter of small points rather than one or two. The booking screen and an entry's detail therefore list them summed per half hour on the clock, with the time and the amount taken off.
- The booking screen's maximum is therefore smaller than what the pod's log shows for the same window, by the insulin of roughly the last half hour. The footer says so, because otherwise the screen looks as if it had lost a dose.
- Hard caps: an entry is at most the insulin the candidate doses delivered, at most the insulin still active, and at most the maximum bolus. The cap on active insulin is no longer what keeps insulin on board non-negative — the dating and the share's own ceiling of 1 do that — but it still binds the amount to insulin that a bolus now can make up for.
- In the booking screen the leak can be dated back at most **6 hours** (`LostInsulinBookingView.maximumAge`). Beyond that nothing is left to correct: the candidate window reaches three hours before the chosen time, and insulin that old has no effect remaining that a bolus now could replace. The limit bounds the date picker only; it is not a second cap on the amount.
- The estimate is offered from the first warning level ("Watch") on, and never with more than 5 g of active carbs. The carb limit is its own condition, not a by-product of the level: dynamic absorption is least reliable while carbs are still absorbing. The level still has to hold for two evaluations before it shows, and `persisting` drops the estimate while the level is held back.
- **The automatic booking needs the `correctionNotWorking` signal**: glucose above 180 mg/dL has fallen by at most a third of what the insulin of the last hour should have done. That is the most leak-specific signal the monitor has; the other combinations also fit an under-bolused meal, where the insulin on board is real. On top of that it is off by default, and limited per booking, per period, by a minimum interval and by a glucose threshold.
- When automatic booking is on but a limit blocks it, or the booking itself finds nothing left to book, the ordinary notification is sent instead of nothing: that is the moment the user has to step in and change the pod. Manual booking is not blocked by the per-period limit, only counted against it, so the notification stays actionable. Which level is notified about is a setting, defaulting to "Watch".
- Nightscout gets no note of an entry. It sees the net insulin on board through the dosing decisions. A note would need a change to NightscoutService, which is upstream.
- The watch computes nothing with lost insulin. It shows the phone's insulin on board.
- Entries are kept in UserDefaults only, so a backup restore or a reinstall loses them and insulin on board jumps back up. Accepted for now; a real store would mean Core Data and a migration.
