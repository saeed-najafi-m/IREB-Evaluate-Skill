# Prompt for the Generate-Text-from-Model quick test 1: robot vacuum state machine

Reference: synthetic UML state machine in PlantUML, written for this test ([robot-vacuum.puml](robot-vacuum.puml), rendered as [robot-vacuum.png](robot-vacuum.png)); planted defects in [expected.md](expected.md).

## Exact prompt (single message, model file in the workspace)

```
Use the ireb-text-from-model skill to explain the model robot-vacuum.puml in this folder.

Audience: product managers and customer service staff without modeling knowledge.
Context: robot vacuum cleaner for private households.
```

## Run setup

- Harness: Claude Code CLI, headless (`claude -p`), model `claude-opus-5-5`, effort `medium`, one turn.
- The skill ran in a fresh, empty folder outside this repository, containing only `robot-vacuum.puml` and the
  skill under `.claude/skills/ireb-text-from-model/` (copied from
  `Skills/SKILL-ireb-text-from-model/ireb-text-from-model/`).
  `--setting-sources project,local --strict-mcp-config --allowedTools "Read,Write,Skill,Glob" --no-chrome`.
- `output.md`: the skill's `model-explanation.md`, unedited. `reply.md`: the skill's chat reply, unedited.
