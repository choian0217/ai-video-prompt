# ai-video-prompt

A Claude Code skill (written in Korean) that assembles and fixes prompts for AI video and image generation models in a standard format.

- Video models: Seedance 2.0 / 2.5, Kling 3.0
- Image models (start frames, location plates, character sheets): Nano Banana Pro, GPT Image
- Templates for dialogue, group choreography, world transitions, 5-person group shots, emotional close-ups, lip-sync and partial edits
- A troubleshooting table: which prompt line to change for each failure (face drift, unwanted cuts, on-screen text, etc.)

The skill only writes and edits prompts. It does not call any generation service.

## Install

Copy this folder to `~/.claude/skills/ai-video-prompt/` (or `<project>/.claude/skills/`), then ask Claude Code something like "시댄스 프롬프트 써 줘".

## Files

| File | Contents |
|---|---|
| `SKILL.md` | Workflow and the 10 core rules |
| `references/prompt-standard.md` | The full prompt standard, block by block |
| `references/templates.md` | Copy-and-fill templates |
| `references/models.md` | Differences between models (dated) |
| `references/troubleshooting.md` | Symptom → fix table |
| `references/conflicts.md` | Where sources disagree and what we chose |

## License

MIT
