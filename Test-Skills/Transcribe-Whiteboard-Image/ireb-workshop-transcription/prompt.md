# Prompt for the Transcribe-Whiteboard-Image quick test

Reference: whiteboard photo from an AWS architecture chalk talk, published in https://dev.to/welcloud-io/from-diagram-to-code-with-kiro-cli-claude-opus-46-4n0l (see [images/SOURCES.md](images/SOURCES.md)).

## Exact prompt (single message, one image attached as a file in the workspace)

```
Use the ireb-workshop-transcription skill to transcribe the workshop image whiteboard.jpg in this folder.

Workshop subject: architecture chalk talk "Beyond micro services: Event-driven patterns for modern
applications" - designing the backend of an online shop and adding an event-driven workflow that
processes shipment events.
```

## Run setup

- Harness: Claude Code CLI, headless (`claude -p`), model `claude-opus-5-5`, effort `medium`, one turn.
- The skill ran in a fresh, empty folder outside this repository, containing only `whiteboard.jpg` and the
  skill under `.claude/skills/ireb-workshop-transcription/` (copied from
  `Skills/SKILLS-transcribe-whiteboard-image/ireb-workshop-transcription/ireb-workshop-transcription/`).
  `--setting-sources project,local --strict-mcp-config --permission-mode bypassPermissions --no-chrome`.
- `output.md`: the skill's `workshop-transcription.md`, unedited. `reply.md`: the skill's chat reply
  (assumptions and decisions), unedited.
