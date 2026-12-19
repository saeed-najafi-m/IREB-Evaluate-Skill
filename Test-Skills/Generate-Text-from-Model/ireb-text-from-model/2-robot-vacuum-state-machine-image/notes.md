# Notes: test 2, robot vacuum state machine (image)

- Model: `claude-opus-5-5`, effort `medium`; harness: Claude Code CLI 2.1.337, headless, one turn, `--permission-mode bypassPermissions`; skill `ireb-text-from-model` 1.0.0; date 2026-12-09.
- Planted defects: D1 → OP 2; D2 → OP 3, no meaning guessed; D3 → OP 1. All found.
- Semantic details: all read correctly from the image and kept, with the original in parentheses; no misreadings.
- The unlabeled diamond was named "Battery check" and the choice recorded under Assumptions and Limitations.
- Structure: 23 elements (1 initial, 7 states, 1 choice, 14 transitions), walk-through one step per state, image warning present.
- Time and change events both marked Interpreted, as expected.
- Additional open point not planted but correct: a docked robot never charges (OP 7). OP 8–10 are domain questions, as in test 1.
