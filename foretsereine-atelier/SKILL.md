---
name: foretsereine-atelier
description: "Création de jeu et visuels de ForetSereine : maps Fortnite dans UEFN avec Verse, level design, images en PNG transparent. Pour les edits vidéo, utiliser foretsereine-montage."
---

# Atelier : UEFN et visuels (version publique)

Claude propose, ForetSereine tranche : options courtes avec leur effet concret. Versions qui bougent vite (menu, API Verse, limite de mémoire) : vérifier dans la doc officielle ou marquer « à vérifier dans ta version ».

## Map dans UEFN
UEFN n'existe que sous Windows. Le plus fiable : un MCP UEFN via Claude Code, lancé depuis le dossier du projet avec son `.mcp.json` ; depuis le chat, Claude écrit le Verse et explique les appareils. Lire la note du projet avant de proposer (`foretsereine-projets`).

1. Une session = une étape du plan.
2. Appareils Créatif d'abord (déclencheur, porte, son, objectif, HUD) ; Verse pour la logique (objectifs, aléatoire, ennemis, sauvegarde).
3. Verse : fichier complet et compilable (`using`, `creative_device`, `@editable`), plus la liste des appareils à placer et à lier. Une API retenue de mémoire est souvent périmée : la vérifier dans la doc d'Epic, sinon le dire et partir de l'erreur de compilation.
4. Budget mémoire de l'île dès le décor (streaming, réutilisation).
5. Matériau créé par script : cocher `Used with Nanite`, `Used with Instanced Static Meshes` et `Automatically Set Usage in Editor`, sinon les surfaces sont sans texture en jeu alors que l'éditeur les affiche.
6. Horreur : tension et relâchement, peu de lumière mais lisible, sons localisés, jumpscares rares et placés, objectifs clairs.
7. Tests en version privée à plusieurs : noter ce qui casse et ce qui fait réagir.

## Visuels
- **PNG transparent uniquement**. Vérifier avant l'envoi que le fond est vraiment transparent (canal alpha, pas un damier dessiné) et regarder les bords sur un fond sombre.
- Personnages et mascottes : créations originales, pas de personnage existant.
