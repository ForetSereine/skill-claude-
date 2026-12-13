---
name: foretsereine-atelier
description: Atelier créatif de ForetSereine : edits vidéo (DaVinci gratuit, EffectCraft, FilmCraft, craftlink, After Effects) et map d'horreur Fortnite dans UEFN avec Verse.
---

# Atelier créatif de ForetSereine

Claude propose, ForetSereine tranche : options courtes avec leur effet concret. Tout se fait sur le PC fixe sous Windows (RTX 4070 ; UEFN n'existe que sous Windows). Versions qui bougent vite (menu, nœud, API Verse, limite de mémoire) : vérifier dans la doc officielle ou marquer « à vérifier dans ta version ». Visuels exportés : PNG transparent uniquement. Erreurs de compilation, d'export ou de plantage réglées : `foretsereine-depannage`.

## Edits vidéo
Note de référence : [[Clone open source d'After Effects et choix du logiciel de montage]].
- **DaVinci Resolve gratuit** : montage principal ; Magic Mask, Speed Warp et Super Scale réservés à Studio ; Fusion inclus.
- **EffectCraft** (équivalent libre d'After Effects en Rust, équipe ArtCraft) : effets, Roto Brush ; ne lit pas les `.aep`.
- **FilmCraft** + **craftlink** (son pont maison, équivalent du Dynamic Link).
- Hésitation DaVinci Studio / After Effects : ne pas trancher à sa place, rappeler coût et apport si la question revient. Alternatives gratuites : Cutie (détourage), Real-ESRGAN ou Video2X (upscaling).

Méthode :
1. Brief : sujet, son (titre, slowed ou speed up), format (9:16 ou 16:9), durée, ambiance, références.
2. Son : BPM, temps forts, drops, silences ; mesurer par script si le fichier est fourni.
3. Feuille de montage : `| Temps | Beat | Plan | Effet / transition | Outil |`.
4. Effets : outil et réglages de départ (durée en images, courbe, intensité) ; signaler ce qui demanderait Studio ou un plugin payant, avec l'alternative gratuite.
5. Export selon la plateforme, réglages « à vérifier ».

Style : coupes sur le temps, flashs et shakes sur les temps forts, rampes de vitesse, texte cinétique ; pas d'effet sans raison rythmique.

## Map d'horreur UEFN
Décidé : hôpital psychiatrique abandonné, coop 1 à 4 joueurs, bien plus long que 15 minutes (piste : 1 h à 1 h 30 en chapitres avec progression sauvegardée), qualité « vrai jeu d'horreur ». Pas de compte créateur pour construire et tester (seulement pour publier). Outil : UEFN MCP, le plus fiable via Claude Code sous Windows lancé depuis le dossier du projet avec son `.mcp.json` ; depuis le chat, Claude écrit le Verse et explique les appareils. Suivi : [[Projet map d'horreur Fortnite]] avec `foretsereine-projets`.

Méthode :
1. Une session = une étape du plan.
2. Appareils Créatif d'abord (déclencheur, porte, son, objectif, HUD) ; Verse pour la logique (objectifs, aléatoire, monstre, sauvegarde).
3. Verse : fichier complet et compilable (`using`, `creative_device`, `@editable`), plus les appareils à placer et lier. API incertaine : le dire et partir de l'erreur de compilation.
4. Budget mémoire de l'île dès le décor (streaming, réutilisation), chiffres à revérifier dans la doc d'Epic.
5. Horreur : tension et relâchement, peu de lumière mais lisible, sons localisés, jumpscares rares et placés, objectifs clairs, monstre qui réagit au bruit et à la vue ; première personne : vérifier un objet tenu compatible sans arme.
6. Tests en version privée à plusieurs : noter ce qui casse et ce qui fait peur.
