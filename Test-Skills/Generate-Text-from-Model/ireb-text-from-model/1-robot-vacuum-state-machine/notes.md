# Notes: test 1, robot vacuum state machine (PlantUML)

- Model: `claude-opus-5-5`, effort `medium`; harness: Claude Code CLI 2.1.337, headless, one turn; skill `ireb-text-from-model` 1.0.0; date 2026-12-09.
- Planted defects: D1 unreachable Maintenance → OP 3; D2 red Charging without legend → OP 2, no meaning guessed; D3 battery gap 15–20 % → OP 1. All found.
- Semantic details: all guards, triggers, time and change events, entry and do behaviors kept, with the original in parentheses.
- Structure: 26 elements (do and entry behaviors listed as separate elements), walk-through one step per state, assumptions section present.
- Deviation from expected.md: the change event `when (battery < 15 %)` (REQ 10) is marked Stated, not Interpreted; test 2 marked it Interpreted.
- Additional open point not planted but correct: a docked robot never charges (OP 4).
- OP 8–10 are domain questions (where messages appear, what "all rooms" means, what the start point stands for) rather than gaps in the model; useful for validation, but broader than the skill asks.
- The chat reply says "8 operating states"; the model has 7 states and a choice point. The document itself is correct.
