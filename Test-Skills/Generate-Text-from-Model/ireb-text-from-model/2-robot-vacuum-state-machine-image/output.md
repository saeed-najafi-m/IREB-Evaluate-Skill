# Model Explanation: Robot Vacuum Cleaner - Operating States

This model is a UML state machine diagram. It shows the operating states of a robot vacuum cleaner for private households: the conditions the robot can be in (for example docked, cleaning, paused, or charging) and which events or conditions make it change from one state to another. Its scope is the robot's operating behavior from switching on through cleaning, pausing, errors, returning to the dock, charging, and maintenance.

## Model Elements

A **state** is a situation the robot is in for some time. A **transition** is a change from one state to another; its label can name a trigger (the event that causes the change), a guard in square brackets (a condition that must be true), and an effect after a "/" (an action carried out during the change).

| ID | Name | Type | Explanation |
|---|---|---|---|
| E 1 | Initial point | Starting point (initial pseudostate) | The black dot. Marks where the robot's behavior starts. |
| E 2 | Initial point → Docked | Transition | Without any trigger, the robot starts in the state Docked. |
| E 3 | Docked | State | The robot sits in its docking station and waits. |
| E 4 | start button pressed (Docked → Battery check) | Transition | When the start button is pressed in Docked, the robot checks its battery level. |
| E 5 | Battery check | Decision point (choice pseudostate) | The diamond, unlabeled in the model (name chosen for this explanation). The robot chooses the next state based on the battery level. |
| E 6 | [battery < 15 %] / show "battery low" (Battery check → Docked) | Transition | If the battery level is below 15 %, the robot shows "battery low" and stays in Docked. |
| E 7 | [battery >= 20 %] (Battery check → Cleaning) | Transition | If the battery level is at least 20 %, the robot starts cleaning. |
| E 8 | Cleaning | State with ongoing activity ("do / vacuum floor") | The robot vacuums the floor for as long as it is in this state. |
| E 9 | wheel blocked (Cleaning → Error) | Transition | If a wheel is blocked during cleaning, the robot changes to Error. |
| E 10 | pause button pressed (Cleaning → Paused) | Transition | If the pause button is pressed during cleaning, the robot pauses. |
| E 11 | all rooms cleaned (Cleaning → ReturningToDock) | Transition | When all rooms are cleaned, the robot drives back to the dock. |
| E 12 | when (battery < 15 %) (Cleaning → ReturningToDock) | Transition (change event) | As soon as the battery level drops below 15 % during cleaning, the robot drives back to the dock. |
| E 13 | Error | State with entry actions ("entry / stop motors, show error code") | When entering this state, the robot stops its motors and shows an error code. |
| E 14 | error cleared by user (Error → Paused) | Transition | When the user clears the error, the robot changes to Paused. |
| E 15 | Paused | State | The robot has interrupted its cleaning and waits. |
| E 16 | start button pressed (Paused → Cleaning) | Transition | When the start button is pressed in Paused, the robot continues cleaning. |
| E 17 | after (10 min) (Paused → ReturningToDock) | Transition (time event) | After 10 minutes in Paused, the robot drives back to the dock. |
| E 18 | ReturningToDock | State | The robot drives back to its docking station. |
| E 19 | dock reached (ReturningToDock → Charging) | Transition | When the robot reaches the dock, it starts charging. |
| E 20 | Charging | State with ongoing activity ("do / charge battery"), shown in red | The robot charges its battery for as long as it is in this state. The red color is not explained in the model. |
| E 21 | battery full (Charging → Docked) | Transition | When the battery is full, the robot changes to Docked. |
| E 22 | Maintenance | State | The robot is in maintenance. The model shows no way into this state. |
| E 23 | maintenance completed (Maintenance → Docked) | Transition | When maintenance is completed, the robot changes to Docked. |

## Walk-through

1. **Initial point (E 1)**: The robot's behavior starts here and moves immediately, without a trigger, to Docked (E 2 → E 3).
2. **Docked (E 3)**: The robot waits in its docking station. When the start button is pressed (E 4), it goes to the battery check (E 5). Other events, such as the pause button, have no effect here.
3. **Battery check (E 5)**: This is a decision point, not a state the robot stays in.
   - 3a. If the battery level is below 15 % ([battery < 15 %]), the robot shows "battery low" and returns to Docked (E 6 → E 3).
   - 3b. If the battery level is at least 20 % ([battery >= 20 %]), the robot changes to Cleaning (E 7 → E 8).
   - 3c. For a battery level from 15 % up to below 20 %, the model defines no path (see OP 1).
4. **Cleaning (E 8)**: The robot vacuums the floor for as long as it is in this state. It leaves Cleaning in four ways:
   - 4a. If a wheel is blocked (wheel blocked), it changes to Error (E 9 → E 13).
   - 4b. If the pause button is pressed (pause button pressed), it changes to Paused (E 10 → E 15).
   - 4c. When all rooms are cleaned (all rooms cleaned), it changes to ReturningToDock (E 11 → E 18).
   - 4d. As soon as the battery level drops below 15 % (when (battery < 15 %)), it changes to ReturningToDock (E 12 → E 18).
5. **Error (E 13)**: On entering, the robot stops its motors and shows an error code. When the user clears the error (error cleared by user), it changes to Paused (E 14 → E 15). There is no other way out of Error.
6. **Paused (E 15)**: The robot waits.
   - 6a. If the start button is pressed (start button pressed), it returns to Cleaning (E 16 → E 8). There is no battery check at this point.
   - 6b. If 10 minutes pass in Paused without the start button being pressed (after (10 min)), it changes to ReturningToDock (E 17 → E 18).
7. **ReturningToDock (E 18)**: The robot drives back to the dock. When it reaches the dock (dock reached), it changes to Charging (E 19 → E 20).
8. **Charging (E 20)**: The robot charges its battery for as long as it is in this state. When the battery is full (battery full), it changes to Docked (E 21 → E 3), and the cycle can start again at step 2.
9. **Maintenance (E 22)**: When maintenance is completed (maintenance completed), the robot changes to Docked (E 23 → E 3). The model does not show how the robot gets into Maintenance (see OP 2).

## Requirements

| ID | Requirement | Type | Elements | Basis |
|---|---|---|---|---|
| REQ 1 | When it starts operating, the robot vacuum cleaner shall be in the state Docked. | Functional requirement | E 1, E 2, E 3 | Stated |
| REQ 2 | If the start button is pressed while the robot vacuum cleaner is Docked, the robot vacuum cleaner shall check its battery level. | Functional requirement | E 3, E 4, E 5 | Stated |
| REQ 3 | If the start button is pressed while Docked and the battery level is below 15 % ([battery < 15 %]), the robot vacuum cleaner shall show the message "battery low". | Functional requirement | E 4, E 5, E 6 | Stated |
| REQ 4 | If the start button is pressed while Docked and the battery level is below 15 % ([battery < 15 %]), the robot vacuum cleaner shall remain in the state Docked. | Functional requirement | E 4, E 5, E 6, E 3 | Stated |
| REQ 5 | If the start button is pressed while Docked and the battery level is at least 20 % ([battery >= 20 %]), the robot vacuum cleaner shall start cleaning. | Functional requirement | E 4, E 5, E 7, E 8 | Stated |
| REQ 6 | While in the state Cleaning, the robot vacuum cleaner shall vacuum the floor. | Functional requirement | E 8 | Stated |
| REQ 7 | When the robot vacuum cleaner leaves the state Cleaning, it shall stop vacuuming the floor. | Functional requirement | E 8 | Interpreted |
| REQ 8 | If a wheel is blocked while cleaning (wheel blocked), the robot vacuum cleaner shall change to the state Error. | Functional requirement | E 8, E 9, E 13 | Stated |
| REQ 9 | When entering the state Error, the robot vacuum cleaner shall stop its motors. | Functional requirement | E 13 | Stated |
| REQ 10 | When entering the state Error, the robot vacuum cleaner shall show an error code. | Functional requirement | E 13 | Stated |
| REQ 11 | While in the state Error, the robot vacuum cleaner shall remain in this state until the user clears the error. | Functional requirement | E 13, E 14 | Interpreted |
| REQ 12 | If the user clears the error (error cleared by user), the robot vacuum cleaner shall change to the state Paused. | Functional requirement | E 13, E 14, E 15 | Stated |
| REQ 13 | If the pause button is pressed while cleaning (pause button pressed), the robot vacuum cleaner shall change to the state Paused. | Functional requirement | E 8, E 10, E 15 | Stated |
| REQ 14 | If the start button is pressed while Paused, the robot vacuum cleaner shall continue cleaning. | Functional requirement | E 15, E 16, E 8 | Stated |
| REQ 15 | If the robot vacuum cleaner has been in the state Paused for 10 minutes without the start button being pressed (after (10 min)), it shall return to the dock. | Functional requirement | E 15, E 17, E 18 | Interpreted |
| REQ 16 | When all rooms are cleaned (all rooms cleaned), the robot vacuum cleaner shall return to the dock. | Functional requirement | E 8, E 11, E 18 | Stated |
| REQ 17 | As soon as the battery level drops below 15 % while cleaning (when (battery < 15 %)), the robot vacuum cleaner shall return to the dock. | Functional requirement | E 8, E 12, E 18 | Interpreted |
| REQ 18 | When the robot vacuum cleaner reaches the dock while returning (dock reached), it shall start charging. | Functional requirement | E 18, E 19, E 20 | Stated |
| REQ 19 | While in the state Charging, the robot vacuum cleaner shall charge its battery. | Functional requirement | E 20 | Stated |
| REQ 20 | When the battery is full (battery full), the robot vacuum cleaner shall change to the state Docked. | Functional requirement | E 20, E 21, E 3 | Stated |
| REQ 21 | When maintenance is completed (maintenance completed), the robot vacuum cleaner shall change to the state Docked. | Functional requirement | E 22, E 23, E 3 | Stated |
| REQ 22 | If the start button or the pause button is pressed while the robot vacuum cleaner is Returning to dock or Charging, the robot vacuum cleaner shall ignore the button. | Functional requirement | E 18, E 20 | Interpreted |
| REQ 23 | If the pause button is pressed while the robot vacuum cleaner is Docked or Paused, the robot vacuum cleaner shall ignore the button. | Functional requirement | E 3, E 15 | Interpreted |

## Open Points

| ID | Open point | Elements |
|---|---|---|
| OP 1 | If the start button is pressed while Docked and the battery level is 15 % or more but below 20 %, neither condition at the battery check applies ([battery < 15 %] and [battery >= 20 %]). Under UML rules, such a model is incomplete. What should the robot do in this case: start cleaning, show "battery low", or something else? | E 5, E 6, E 7 |
| OP 2 | The state Maintenance has no incoming transition, so the robot can never get into it according to the model. How and when does the robot enter Maintenance (e.g. via the app, a button, or a service technician)? | E 22, E 23 |
| OP 3 | The state Charging is shown in red. The model has no legend, and UML does not define a meaning for colors. What does the red color mean? | E 20 |
| OP 4 | A blocked wheel leads to Error only during Cleaning. Under UML rules, a blocked wheel in any other state, e.g. while ReturningToDock, is ignored. Is that intended? | E 9, E 13, E 18 |
| OP 5 | The battery level is checked only when starting from Docked. When resuming from Paused (start button pressed), there is no battery check. Is that intended? (During Cleaning, a battery level below 15 % then leads straight back to the dock.) | E 16, E 12 |
| OP 6 | The model does not show what happens if the robot cannot reach the dock while ReturningToDock, e.g. because it is stuck or the battery runs empty. The robot would stay in ReturningToDock indefinitely. | E 18, E 19 |
| OP 7 | When the robot is Docked with a battery level below 15 %, it only shows "battery low" and stays Docked; the model shows no transition to Charging from Docked. Does the robot charge while Docked? | E 3, E 6, E 20 |
| OP 8 | The model does not say where the message "battery low" and the error code are shown (on the robot, in an app, or both), and which error codes exist. | E 6, E 13 |
| OP 9 | The model does not define when the battery counts as "full", how the robot knows that "all rooms" are cleaned, or how the user clears an error ("error cleared by user"). | E 11, E 14, E 21 |
| OP 10 | The model has no final state and no state for switching the robot off. Is switching off out of scope? | – |

## Assumptions and Limitations

- The audience is product managers and customer service staff without modeling knowledge; the wording is chosen for them.
- The modeling language (UML) and the diagram type (state machine diagram) were determined from the diagram itself; the diagram appears to have been drawn with PlantUML.
- The model names no responsible system; based on the diagram title, "the robot vacuum cleaner" is used as the subject of all requirements.
- The unlabeled diamond was given the name "Battery check" (E 5) for readability, because both of its outgoing conditions refer to the battery level.
- "when (battery < 15 %)" was read as a UML change event, which fires as soon as the condition becomes true; "after (10 min)" was read as a UML time event, counted from entering Paused.
- "do / ..." activities were read as running for as long as the robot is in the state and stopping when it leaves the state; "entry / ..." actions as carried out once when entering the state.
- Requirements about ignored events (REQ 22, REQ 23) follow the UML rule that an event without a matching transition in the current state has no effect. Only button events were covered; for a blocked wheel outside Cleaning, see OP 4.
- The model was provided as an image (robot-vacuum.png). Details may have been misread; a machine-readable format such as the PlantUML source or XMI is recommended for future reviews.
