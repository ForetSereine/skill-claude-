# Skills Claude perso

Skills pour Claude (Claude.ai et Claude Code) à l'effigie de ForetSereine, écrits à partir de ce que Claude sait de moi et de mon vault AIsidian.

| Skill | Rôle |
| --- | --- |
| [`foretsereine-parler`](foretsereine-parler/SKILL.md) | Comment me parler : langue, ton, corrections, documents formels, images |
| [`foretsereine-contexte`](foretsereine-contexte/SKILL.md) | Mes machines, mon homelab, mes projets et mes loisirs |
| [`foretsereine-memo-aisidian`](foretsereine-memo-aisidian/SKILL.md) | Enregistrer les conversations, tâches et erreurs dans AIsidian |
| [`foretsereine-projets`](foretsereine-projets/SKILL.md) | Suivre les gros projets dans le vault, façon Craft Anything : brief, plan, hypothèses, constats, passation |
| [`foretsereine-depannage`](foretsereine-depannage/SKILL.md) | Méthode de dépannage et journal des erreurs (problème, cause, solution) |
| [`foretsereine-atelier`](foretsereine-atelier/SKILL.md) | Atelier créatif : edits vidéo et map d'horreur UEFN en Verse |

## Installation

**Claude Code** : copier les dossiers dans `~/.claude/skills/` (ou `.claude/skills/` d'un projet).

```bash
git clone git@github.com:ForetSereine/skill-claude-.git
mkdir -p ~/.claude/skills
cp -r skill-claude-/*/ ~/.claude/skills/
```

**Claude.ai** : zipper un dossier de skill (avec `SKILL.md` à la racine du dossier) et l'importer dans les paramètres, section Skills.

## Mise à jour
`foretsereine-contexte` et `foretsereine-depannage` sont des versions publiques allégées (pas de détails réseau ni de sécurité), à jour au 12 décembre 2026. Les notes du vault font foi ; mettre ce skill à jour quand une machine ou un projet change.

Aucun secret dans ce dépôt (ni mots de passe, ni clés, ni adresses réseau).
