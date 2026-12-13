# Skills Claude perso

🇬🇧 [English version](README.en.md)

Skills pour Claude (Claude.ai, Claude Desktop et Claude Code) à l'effigie de ForetSereine, écrits à partir de ce que Claude sait de moi et de mon vault Obsidian AIsidian. Ils sont pensés pour consommer peu de tokens : textes courts, et règles pour ne pas relire inutilement les notes du vault.

| Skill | Rôle |
| --- | --- |
| [`foretsereine-parler`](foretsereine-parler/SKILL.md) | Comment me parler : langue, ton, corrections, économie de tokens, documents formels, images |
| [`foretsereine-contexte`](foretsereine-contexte/SKILL.md) | Mes machines, mon homelab, mes projets et mes loisirs |
| [`foretsereine-memo-aisidian`](foretsereine-memo-aisidian/SKILL.md) | Enregistrer conversations, tâches et erreurs dans AIsidian sans relire les notes |
| [`foretsereine-projets`](foretsereine-projets/SKILL.md) | Suivre les gros projets dans le vault, façon Craft Anything : brief, plan, hypothèses, constats, passation |
| [`foretsereine-depannage`](foretsereine-depannage/SKILL.md) | Méthode de dépannage et journal des erreurs (problème, cause, solution) |
| [`foretsereine-atelier`](foretsereine-atelier/SKILL.md) | Atelier créatif : edits vidéo et map d'horreur UEFN en Verse |

Le serveur MCP du homelab utilisé par ces skills est dans [ForetSereine/foret-homelab](https://github.com/ForetSereine/foret-homelab).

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
- `foretsereine-contexte` et `foretsereine-depannage` sont des versions publiques allégées (pas de détails réseau ni de sécurité), à jour au 13 décembre 2026. Les notes du vault font foi.
- Aucun secret dans ce dépôt (ni mots de passe, ni clés, ni adresses réseau).
