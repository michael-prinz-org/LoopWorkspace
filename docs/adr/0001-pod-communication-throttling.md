# Pod communication throttling takes priority

Upstream Loop talks to the pod on every loop cycle, about every 5 minutes, which drains the pod battery and adds Bluetooth traffic. This fork limits non-urgent pod communication to a user-set pod communication interval (5 to 60 minutes), and this goal takes priority over every other change: a new feature or fix must not add pod communication outside the interval. The loop cycle itself still runs on every CGM reading, as a display-only cycle when no pod communication is due. Only urgent doses, which reduce insulin (a suspend, stopping a temp basal above scheduled basal), bypass the interval; a dose that can wait is sent once the interval has passed.

## Consequences

- Display-only cycles do not fail on old pump data, or they would mark the loop as failing between intervals. Pump data age is enforced again whenever a dose is enacted.
- The loop ring shows the last loop completion, not the last pod communication: a cycle that needs no pod communication is a success, not a warning. A dose that fails to reach the pod still ages the ring, and so does a failed pod communication: in closed loop, until a pod communication succeeds again, only a cycle that enacts a dose is a loop completion, so the Loop Failure notification fires while the pod is unreachable.
- A pump that cannot take automatic doses (suspended, inoperable, or running a manual temp basal) fails display-only cycles too, as upstream fails every closed-loop cycle. The check reads the pump manager's cached state, so it adds no pod communication.
- A failed pod communication does not consume the interval; the next cycle retries.
- Automatic Bolus applies its partial dose once per interval, so it responds more slowly than upstream.
