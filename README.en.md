# Personal Claude skills

🇫🇷 [Version française](README.md)

Skills for Claude (Claude.ai, Claude Desktop and Claude Code) tailored to ForetSereine, written from what Claude knows about me and from my AIsidian Obsidian vault. They are designed to use few tokens: short instructions, and rules that avoid re-reading vault notes for nothing.

| Skill | Purpose |
| --- | --- |
| [`foretsereine-parler`](foretsereine-parler/SKILL.md) | How to talk to me: language, tone, corrections, token economy, formal documents, images |
| [`foretsereine-contexte`](foretsereine-contexte/SKILL.md) | My setup in broad strokes and my public projects; a template to adapt |
| [`foretsereine-memo-aisidian`](foretsereine-memo-aisidian/SKILL.md) | Save what is worth keeping to the vault, without re-reading notes |
| [`foretsereine-mise-a-jour`](foretsereine-mise-a-jour/SKILL.md) | Find and fix outdated information in the vault, memory and skills |
| [`foretsereine-projets`](foretsereine-projets/SKILL.md) | Track long projects, Craft Anything style: brief, plan, hypotheses, findings, handoff |
| [`foretsereine-depannage`](foretsereine-depannage/SKILL.md) | Troubleshooting method and error log (problem, cause, fix) |
| [`foretsereine-code`](foretsereine-code/SKILL.md) | Write, test, publish and deliver code: GitHub, Windows, MCP servers, skills |
| [`foretsereine-homelab`](foretsereine-homelab/SKILL.md) | Run servers with the foret-homelab MCP server, without taking risks |
| [`foretsereine-montage`](foretsereine-montage/SKILL.md) | Edit videos with Claude in FilmCraft, EffectCraft and DaVinci |
| [`foretsereine-edit-amv`](foretsereine-edit-amv/SKILL.md) | Build a lyric AMV: word-by-word breakdown, shot choice, text, effects |
| [`foretsereine-edit-normal`](foretsereine-edit-normal/SKILL.md) | Build a character edit on a drop: intro, 8-shot loop, motion, effects |
| [`foretsereine-atelier`](foretsereine-atelier/SKILL.md) | Fortnite maps in UEFN with Verse, and transparent PNG artwork |

The MCP servers these skills rely on (homelab and editing studio) live in [ForetSereine/foret-homelab](https://github.com/ForetSereine/foret-homelab).

## Installation

**Claude Code**: copy the folders into `~/.claude/skills/` (or a project's `.claude/skills/`).

```bash
git clone https://github.com/ForetSereine/skill-claude-.git
mkdir -p ~/.claude/skills
cp -r skill-claude-/*/ ~/.claude/skills/
```

**Claude.ai / Claude Desktop**: zip one skill folder (with `SKILL.md` at the root of the folder) and upload it in Settings, Skills section.

## Notes
- The skills themselves are written in French: they tell Claude how to work with me.
- These are **deliberately censored public versions**, up to date as of 23 December 2026: no hardware, machine names, addresses, exposed services, personal paths or relatives. The full versions stay private.
- To reuse them: replace "ForetSereine" with your own name and adapt `foretsereine-contexte`.
