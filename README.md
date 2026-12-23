# Skills Claude perso

🇬🇧 [English version](README.en.md)

Skills pour Claude (Claude.ai, Claude Desktop et Claude Code) à l'effigie de ForetSereine, écrits à partir de ce que Claude sait de moi et de mon vault Obsidian AIsidian. Ils sont pensés pour consommer peu de tokens : textes courts, et règles pour ne pas relire inutilement les notes du vault.

| Skill | Rôle |
| --- | --- |
| [`foretsereine-parler`](foretsereine-parler/SKILL.md) | Comment me parler : langue, ton, corrections, économie de tokens, documents formels, images |
| [`foretsereine-contexte`](foretsereine-contexte/SKILL.md) | Mon environnement en gros, mes projets publics ; modèle à adapter |
| [`foretsereine-memo-aisidian`](foretsereine-memo-aisidian/SKILL.md) | Noter dans le vault ce qui mérite d'être gardé, sans relire les notes |
| [`foretsereine-mise-a-jour`](foretsereine-mise-a-jour/SKILL.md) | Repérer et corriger l'info périmée dans le vault, la mémoire et les skills |
| [`foretsereine-projets`](foretsereine-projets/SKILL.md) | Suivre les gros projets, façon Craft Anything : brief, plan, hypothèses, constats, passation |
| [`foretsereine-depannage`](foretsereine-depannage/SKILL.md) | Méthode de dépannage et journal des erreurs (problème, cause, solution) |
| [`foretsereine-code`](foretsereine-code/SKILL.md) | Coder, tester, publier et livrer : GitHub, Windows, MCP, skills |
| [`foretsereine-homelab`](foretsereine-homelab/SKILL.md) | Piloter des serveurs avec le MCP foret-homelab, sans prendre de risque |
| [`foretsereine-montage`](foretsereine-montage/SKILL.md) | Monter des edits avec Claude dans FilmCraft, EffectCraft et DaVinci |
| [`foretsereine-edit-amv`](foretsereine-edit-amv/SKILL.md) | Construire un AMV à paroles : découpage mot par mot, choix des plans, textes, effets |
| [`foretsereine-edit-normal`](foretsereine-edit-normal/SKILL.md) | Construire un edit de perso sur un drop : intro, boucle de 8 plans, mouvement, effets |
| [`foretsereine-atelier`](foretsereine-atelier/SKILL.md) | Maps Fortnite dans UEFN en Verse, et visuels en PNG transparent |

Les serveurs MCP utilisés par ces skills (homelab et atelier de montage) sont dans [ForetSereine/foret-homelab](https://github.com/ForetSereine/foret-homelab).

## Installation

**Claude Code** : copier les dossiers dans `~/.claude/skills/` (ou `.claude/skills/` d'un projet).

```bash
git clone https://github.com/ForetSereine/skill-claude-.git
mkdir -p ~/.claude/skills
cp -r skill-claude-/*/ ~/.claude/skills/
```

**Claude.ai / Claude Desktop** : zipper un dossier de skill (avec `SKILL.md` à la racine du dossier) et l'importer dans les paramètres, section Skills.

## Remarques
- Les skills sont en français : ils décrivent comment Claude doit travailler avec moi.
- Ce sont des **versions publiques volontairement censurées**, à jour au 23 décembre 2026 : pas de matériel, de noms de machines, d'adresses, de services exposés, de chemins personnels ni de proches. Les versions complètes restent privées.
- Pour les réutiliser : remplace « ForetSereine » par ton nom et adapte `foretsereine-contexte`.
