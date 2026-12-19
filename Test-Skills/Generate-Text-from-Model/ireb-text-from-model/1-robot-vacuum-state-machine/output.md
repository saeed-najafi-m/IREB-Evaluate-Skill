# Model Explanation: Robot Vacuum Cleaner - Operating States

This model is a UML state machine diagram. A state machine shows the operating states a product can be in and the events that move it from one state to the next. It covers the operating states of a household robot vacuum cleaner: waiting in the dock, cleaning, pausing, returning to the dock, charging, handling an error, and maintenance.

## Model Elements

| ID | Name | Type | Explanation |
|---|---|---|---|
| E 1 | Start (unnamed) | Starting point | Marks where the robot's behavior begins. It is not a real state; the robot leaves it immediately. |
| E 2 | Start → Docked | Transition (change of state) | Without any trigger, the robot goes from the starting point to "Docked". |
| E 3 | Docked | State | The robot stands in its dock and waits for a cleaning job. |
| E 4 | Docked → BatteryCheck | Transition | Triggered by the event "start button pressed". |
| E 5 | BatteryCheck | Decision point («choice») | Not a state in which the robot stays; the robot checks its battery level at once and continues on the path whose condition is true. |
| E 6 | BatteryCheck → Cleaning | Transition | Taken if the battery level is at least 20 % ([battery >= 20 %]). |
| E 7 | BatteryCheck → Docked | Transition | Taken if the battery level is below 15 % ([battery < 15 %]); while taking it, the robot shows the message "battery low" (/ show "battery low"). |
| E 8 | Cleaning | State | The robot is cleaning. |
| E 9 | vacuum floor | Ongoing activity of Cleaning (do) | Runs for as long as the robot is in "Cleaning" (do / vacuum floor). |
| E 10 | Cleaning → Paused | Transition | Triggered by the event "pause button pressed". |
| E 11 | Cleaning → ReturningToDock (battery) | Transition | Triggered as soon as the battery level drops below 15 % (when (battery < 15 %)). |
| E 12 | Cleaning → ReturningToDock (finished) | Transition | Triggered by the event "all rooms cleaned". |
| E 13 | Cleaning → Error | Transition | Triggered by the event "wheel blocked". |
| E 14 | Paused | State | The robot has interrupted cleaning and waits. |
| E 15 | Paused → Cleaning | Transition | Triggered by the event "start button pressed". |
| E 16 | Paused → ReturningToDock | Transition | Triggered when 10 minutes have passed since the robot entered "Paused" (after (10 min)). |
| E 17 | ReturningToDock | State | The robot drives back to its dock. |
| E 18 | ReturningToDock → Charging | Transition | Triggered by the event "dock reached". |
| E 19 | Charging | State | The robot is in the dock and charges its battery. The state is colored red (#FF6666); the meaning of the color is not explained. |
| E 20 | charge battery | Ongoing activity of Charging (do) | Runs for as long as the robot is in "Charging" (do / charge battery). |
| E 21 | Charging → Docked | Transition | Triggered by the event "battery full". |
| E 22 | Error | State | The robot has detected a problem and stands still. |
| E 23 | stop motors, show error code | Entry action of Error (entry) | Carried out once, at the moment the robot enters "Error" (entry / stop motors, show error code). |
| E 24 | Error → Paused | Transition | Triggered by the event "error cleared by user". |
| E 25 | Maintenance | State | The robot is being maintained. No path in the model leads into this state. |
| E 26 | Maintenance → Docked | Transition | Triggered by the event "maintenance completed". |

## Walk-through

1. **Start (E 1)**: The robot begins its behavior here and moves straight to "Docked" (E 2), without waiting for any event.
2. **Docked (E 3)**: The robot waits in the dock. When the start button is pressed (E 4), it goes to the battery check (E 5). The model defines no other way out of this state; other events, e.g. the pause button, have no effect here.
3. **BatteryCheck (E 5)**: The robot checks the battery level immediately and takes one of two paths:
   - 3a. If the battery level is at least 20 % ([battery >= 20 %]), the robot starts cleaning (E 6 → "Cleaning").
   - 3b. If the battery level is below 15 % ([battery < 15 %]), the robot shows "battery low" and stays docked (E 7 → "Docked", back to step 2).
   - 3c. For a battery level from 15 % up to just below 20 %, the model defines no path (see OP 1).
4. **Cleaning (E 8)**: While in this state, the robot vacuums the floor (E 9). It leaves the state on these events:
   - Pause button pressed (E 10) → "Paused" (step 5).
   - Battery level drops below 15 % (E 11, when (battery < 15 %)) → "ReturningToDock" (step 6).
   - All rooms cleaned (E 12) → "ReturningToDock" (step 6).
   - Wheel blocked (E 13) → "Error" (step 8).
5. **Paused (E 14)**: The robot waits.
   - Start button pressed (E 15) → back to "Cleaning" (step 4).
   - After 10 minutes in this state without the start button being pressed (E 16, after (10 min)) → "ReturningToDock" (step 6).
6. **ReturningToDock (E 17)**: The robot drives back to the dock. When the dock is reached (E 18) → "Charging" (step 7). Other events, e.g. the start button, have no effect here.
7. **Charging (E 19)**: While in this state, the robot charges its battery (E 20). When the battery is full (E 21) → "Docked" (step 2). Other events, e.g. the start button, have no effect here.
8. **Error (E 22)**: On entering this state, the robot stops its motors and shows an error code (E 23). When the user has cleared the error (E 24) → "Paused" (step 5); the robot does not resume cleaning by itself. Other events, e.g. the start button, have no effect here.
9. **Maintenance (E 25)**: When maintenance is completed (E 26) → "Docked" (step 2). No path in the model leads into this state (see OP 3).

## Requirements

| ID | Requirement | Type | Elements | Basis |
|---|---|---|---|---|
| REQ 1 | When the robot begins operating, it shall be in the docked state ("Docked"). | Functional requirement | E 1, E 2, E 3 | Interpreted |
| REQ 2 | When the start button is pressed while the robot is docked, the robot shall check its battery level. | Functional requirement | E 3, E 4, E 5 | Stated |
| REQ 3 | If the battery level is at least 20 % ([battery >= 20 %]) at the battery check, the robot shall start cleaning. | Functional requirement | E 5, E 6, E 8 | Stated |
| REQ 4 | If the battery level is below 15 % ([battery < 15 %]) at the battery check, the robot shall show the message "battery low". | Functional requirement | E 5, E 7 | Stated |
| REQ 5 | If the battery level is below 15 % ([battery < 15 %]) at the battery check, the robot shall stay docked. | Functional requirement | E 5, E 7, E 3 | Stated |
| REQ 6 | While cleaning, the robot shall vacuum the floor. | Functional requirement | E 8, E 9 | Stated |
| REQ 7 | When the pause button is pressed while the robot is cleaning, the robot shall pause cleaning. | Functional requirement | E 8, E 10, E 14 | Stated |
| REQ 8 | When the start button is pressed while the robot is paused, the robot shall resume cleaning. | Functional requirement | E 14, E 15, E 8 | Stated |
| REQ 9 | If the robot has been paused for 10 minutes (after (10 min)) without the start button being pressed, the robot shall return to the dock. | Functional requirement | E 14, E 16, E 17 | Interpreted |
| REQ 10 | As soon as the battery level drops below 15 % (when (battery < 15 %)) while the robot is cleaning, the robot shall return to the dock. | Functional requirement | E 8, E 11, E 17 | Stated |
| REQ 11 | When all rooms are cleaned, the robot shall return to the dock. | Functional requirement | E 8, E 12, E 17 | Stated |
| REQ 12 | When a wheel is blocked while the robot is cleaning, the robot shall stop its motors. | Functional requirement | E 8, E 13, E 22, E 23 | Stated |
| REQ 13 | When a wheel is blocked while the robot is cleaning, the robot shall show an error code. | Functional requirement | E 8, E 13, E 22, E 23 | Stated |
| REQ 14 | When the user has cleared the error, the robot shall change to the paused state ("Paused"). | Functional requirement | E 22, E 24, E 14 | Stated |
| REQ 15 | When the robot reaches the dock on its way back, the robot shall charge its battery. | Functional requirement | E 17, E 18, E 19, E 20 | Stated |
| REQ 16 | When the battery is full while charging, the robot shall change to the docked state ("Docked"). | Functional requirement | E 19, E 21, E 3 | Stated |
| REQ 17 | When maintenance is completed, the robot shall change to the docked state ("Docked"). | Functional requirement | E 25, E 26, E 3 | Stated |
| REQ 18 | While returning to the dock, the robot shall not resume cleaning when the start button is pressed. | Functional requirement | E 17 | Interpreted |
| REQ 19 | While charging, the robot shall not start cleaning when the start button is pressed. | Functional requirement | E 19 | Interpreted |
| REQ 20 | While in the error state, the robot shall not resume cleaning when the start button is pressed. | Functional requirement | E 22 | Interpreted |

## Open Points

| ID | Open point | Elements |
|---|---|---|
| OP 1 | The battery check has no path for a battery level from 15 % up to just below 20 %. The model does not say whether the robot starts cleaning, stays docked, or shows a message in this case; under UML rules the model is incomplete here. | E 5, E 6, E 7 |
| OP 2 | The state "Charging" is colored red (#FF6666). No legend explains the color, e.g. whether it marks a critical state, a new feature, or a state still under discussion. | E 19 |
| OP 3 | No path leads into "Maintenance". It is unclear how the robot enters maintenance, e.g. by a button, the app, or a service technician, and what the robot does during maintenance. | E 25, E 26 |
| OP 4 | The robot in "Docked" never charges: after "battery low" (E 7) it stays docked without changing to "Charging". It is unclear whether a robot standing in the dock charges, e.g. after it was placed in the dock by hand. | E 3, E 7, E 19 |
| OP 5 | Errors are modeled only for "wheel blocked" during cleaning. It is unclear what happens if a problem occurs while returning to the dock, e.g. if the dock is never reached, or while paused or charging, and whether other errors exist. | E 13, E 17, E 18, E 22 |
| OP 6 | A low battery is handled only during cleaning. It is unclear what happens if the battery runs low while the robot is paused or in the error state; the robot can stay in "Error" without time limit. | E 11, E 14, E 22 |
| OP 7 | It is unclear whether "start button pressed" in "Paused" continues the interrupted cleaning job or starts a new one, and whether resuming requires a battery check. | E 14, E 15 |
| OP 8 | It is unclear where the message "battery low" and the error code are shown, e.g. on the robot, in an app, or both, and which error codes exist. | E 7, E 23 |
| OP 9 | It is unclear how the robot determines that "all rooms" are cleaned, e.g. which rooms are meant and whether the user selects them. | E 12 |
| OP 10 | It is unclear which real-world event the starting point stands for, e.g. first switching on, switching on after a power cut, or a reset. The model also has no state for switching off. | E 1, E 2 |

## Assumptions and Limitations

- Audience: product managers and customer service staff without modeling knowledge, as stated by the user; context: a robot vacuum cleaner for private households.
- Modeling language and diagram type were determined from the PlantUML source: UML state machine diagram.
- The ongoing activities (do) and the entry action (entry) are listed as separate elements so that requirements can refer to them.
- REQ 1 is marked interpreted because the meaning of the starting point follows from UML rules. REQ 9 is marked interpreted because, under UML rules, "after (10 min)" counts from entering "Paused". REQ 18 to REQ 20 are marked interpreted because, under UML rules, an event without a matching transition is ignored; only the start button is covered as the event most relevant for customer service, while the same rule applies to every other event not shown in a state.
- The condition "battery" was read as the battery charge level in percent.
- "when (battery < 15 %)" was read as a change event: the robot reacts at the moment the condition becomes true, not only at fixed checks.
- "error cleared by user" was treated as an event; how the user clears the error is not described in the model.
