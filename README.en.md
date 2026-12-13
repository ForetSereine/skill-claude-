# Personal Claude skills

🇫🇷 [Version française](README.md)

Skills for Claude (Claude.ai, Claude Desktop and Claude Code) tailored to ForetSereine, written from what Claude knows about me and from my AIsidian Obsidian vault. They are designed to use few tokens: short instructions, and rules that avoid re-reading vault notes for nothing.

| Skill | Purpose |
| --- | --- |
| [`foretsereine-parler`](foretsereine-parler/SKILL.md) | How to talk to me: language, tone, corrections, token economy, formal documents, images |
| [`foretsereine-contexte`](foretsereine-contexte/SKILL.md) | My machines, homelab, projects and hobbies |
| [`foretsereine-memo-aisidian`](foretsereine-memo-aisidian/SKILL.md) | Save conversations, tasks and fixed errors to AIsidian without re-reading notes |
| [`foretsereine-projets`](foretsereine-projets/SKILL.md) | Track long projects in the vault, Craft Anything style: brief, plan, hypotheses, findings, handoff |
| [`foretsereine-depannage`](foretsereine-depannage/SKILL.md) | Troubleshooting method and error log (problem, cause, fix) |
| [`foretsereine-atelier`](foretsereine-atelier/SKILL.md) | Creative workshop: video edits and a UEFN horror map in Verse |

The homelab MCP server these skills rely on lives in [ForetSereine/foret-homelab](https://github.com/ForetSereine/foret-homelab).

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
- `foretsereine-contexte` and `foretsereine-depannage` are trimmed public versions (no network or security details), up to date as of 13 December 2026. The vault notes are the source of truth.
- No secrets in this repository (no passwords, keys or network addresses).
