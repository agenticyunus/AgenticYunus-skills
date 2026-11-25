# AgenticYunus skills

A combined collection of film skills, so any AI agent can clone this one repo and use them.

## Skills

| Skill | What it does | Source |
|---|---|---|
| `epic-cinema/` | Autonomous short-drama / cinema production: 2x2 four-panel 10s beats, hard approval gate before generation, Kie.ai ChatGPT Image 2.5 1K assets or Google Flow, Grok native video, FFmpeg stitch to -14 LUFS | https://github.com/Airpyk-98/epic-cinema |
| `lemo-opuscar/` | 99 film styles made entirely in code. Skill folder only — the full library is fetched on first use to `~/lemo-opuscar` by `scripts/setup.sh` | https://github.com/lemomo-ai/lemo-opuscar |
| `oneshot/` | Short product films from a product's real screens, rendered in code. 30s by default, 9:16 / 16:9. Needs Node 22+ and `engine/setup.sh` before the first film | https://github.com/scalation-ai/oneshot |

## Use on another AI agent

Clone this repo, then copy the skill folder you want into that agent's skills folder, e.g. `~/.claude/skills/` or `~/workspace/custom-skills/`.

Each skill's own `SKILL.md` is the instructions — read it before using that skill. Licences for `lemo-opuscar` and `oneshot` are kept inside their folders. `epic-cinema` ships no licence file upstream; its README is kept in its folder.
