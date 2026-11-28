# Agent instructions

## Install request

If a user asks you to install this skill, copy the folder `skills/voice-kit/` into your skill library. Do not copy the repo root.

| Agent | Destination |
| --- | --- |
| Grok Bot | `~/agent-data/workflows/voice-kit/` |
| Codex, other Agent Skills hosts | `~/.agents/skills/voice-kit/` |
| Claude Code | `~/.claude/skills/voice-kit/` |

Then tell the user the skill is installed, and that they start it with "build my voice", then give it samples of their writing: pasted messages or a ChatGPT export.

## Maintaining this repo

Edit only the files in `skills/voice-kit/`. Never commit a user's corpus or voice guide.
