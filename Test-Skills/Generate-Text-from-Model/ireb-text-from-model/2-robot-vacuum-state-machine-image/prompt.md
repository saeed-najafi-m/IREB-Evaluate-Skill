# Prompt for the Generate-Text-from-Model quick test 2: robot vacuum state machine as image

Reference: the model of test 1, [robot-vacuum.puml](../1-robot-vacuum-state-machine/robot-vacuum.puml), rendered with the PlantUML server as [robot-vacuum.png](robot-vacuum.png); expected results as in [test 1](../1-robot-vacuum-state-machine/expected.md), except that the image does not show the name `BatteryCheck` of the choice point.

## Exact prompt (single message, image in the workspace)

```
Use the ireb-text-from-model skill to explain the model robot-vacuum.png in this folder.

Audience: product managers and customer service staff without modeling knowledge.
Context: robot vacuum cleaner for private households.
```

## Run setup

- Harness: Claude Code CLI, headless (`claude -p`), model `claude-opus-5-5`, effort `medium`, one turn.
- The skill ran in a fresh, empty folder outside this repository, containing only `robot-vacuum.png` and the
  skill under `.claude/skills/ireb-text-from-model/` (copied from
  `Skills/SKILL-ireb-text-from-model/ireb-text-from-model/`).
  `--setting-sources project,local --strict-mcp-config --permission-mode bypassPermissions --no-chrome`.
- `output.md`: the skill's `model-explanation.md`, unedited. `reply.md`: the skill's chat reply, unedited.
