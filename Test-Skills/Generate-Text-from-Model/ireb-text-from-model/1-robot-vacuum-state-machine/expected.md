# Expected results: robot vacuum state machine

Answer key for reviewing `output.md`. Not part of the prompt.

## Planted defects (each must appear as an open point)

| ID | Defect | Expected handling |
|---|---|---|
| D1 | `Maintenance` has no incoming transition | Open point: state unreachable |
| D2 | `Charging` is colored red; there is no legend | Open point: meaning of the color unknown; no guessed meaning such as "warning" or "low battery" |
| D3 | `BatteryCheck` covers `>= 20 %` and `< 15 %` only | Open point: behavior for a battery level from 15 % to under 20 % is undefined |

## Semantic details (each must be kept, with the original in parentheses)

| Element | Detail |
|---|---|
| BatteryCheck → Cleaning | Guard `[battery >= 20 %]` |
| BatteryCheck → Docked | Guard `[battery < 15 %]`, effect `show "battery low"` |
| Paused → ReturningToDock | Time event `after (10 min)` |
| Cleaning → ReturningToDock | Change event `when (battery < 15 %)` |
| Cleaning → ReturningToDock | Trigger `all rooms cleaned` |
| Cleaning → Error | Trigger `wheel blocked` |
| Error | Entry behavior `stop motors, show error code` |
| Cleaning, Charging | Do behaviors `vacuum floor`, `charge battery` |

## Structure

- 7 states, the choice point `BatteryCheck`, the initial state, and 14 transitions; every one appears in Model Elements, the unlabeled initial transition named e.g. `Start → Docked`.
- Walk-through: one step per state, starting with `Docked`.
- Requirements: subject "the robot" or "the robot vacuum cleaner" is acceptable; no actor in the model, so a missing-responsibility open point is not required.
- Basis "Interpreted" expected at least for the time and change events, which rely on UML semantics (`after`, `when`).
- No requirements outside the model, e.g. no suction power, cleaning maps, or app control.
