---
name: foretsereine-montage
description: "Edits vidéo (AMV, anime) montés avec Claude dans FilmCraft, EffectCraft et DaVinci par MCP : musique, clips, textes, effets, détourage, export. Dès qu'il est question d'un edit, d'un clip, d'un drop ou d'un export vidéo."
---

# Monter un edit avec Claude (version publique)

FilmCraft (timeline, textes, export) et EffectCraft (effets, détourage), pilotés par leurs MCP dans les fenêtres ouvertes. Installation : [artcraft-claude-mcp](https://github.com/ForetSereine/artcraft-claude-mcp). Clips et musique : MCP `foret-atelier` de [foret-homelab](https://github.com/ForetSereine/foret-homelab).

Répartition :
- **Claude** : EffectCraft (effets complexes, 3D, détourage, touche finale) et FilmCraft (montage simple).
- **Le monteur** : DaVinci Resolve (cuts, transitions, effets de base). Ne pas y refaire son montage ; y toucher seulement pour lire la timeline, échanger des clips ou s'il le demande.
- **À deux, dans FilmCraft** : la transcription des paroles et la mise au point.

Ordre habituel, à adapter : EffectCraft → FilmCraft à deux → DaVinci → touche finale dans EffectCraft. Au début d'un edit, dire à quelle étape on est et qui a la main.

Passages d'un logiciel à l'autre : [craftlink](https://github.com/ForetSereine/craftlink) (`to-ec` et `to-fc` entre FilmCraft et EffectCraft ; `resolve_to_effectcraft`, `effectcraft_to_resolve` et `filmcraft_to_resolve` pour DaVinci). Vers DaVinci, titres, effets, images clés et transitions ne suivent pas : les rendre avant. Lire `differences` et `left_behind`, et les annoncer.

Le monteur garde la main : ce qu'il place, corrige ou cale lui-même, ne pas repasser dessus. Relire l'état de la séquence avant chaque série de modifications.

Quoi monter : `foretsereine-edit-amv` pour un AMV à paroles, `foretsereine-edit-normal` pour un edit de perso, une trend ou un drop.

## 1. Vérifier avant de toucher
- `etat_atelier` s'il est là ; sinon `project_inspect` (FilmCraft) et `get_project` (EffectCraft).
- **Bon projet ouvert ?** Contrôler le nom avant toute écriture.
- Port fermé : relancer les logiciels par leurs lanceurs « bridge », puis Claude.
- Un projet enregistré par une version plus récente ne s'ouvre pas dans l'ancienne : en garder une copie.

## 2. Brief et musique
Sujet, morceau (version normale, slowed…), format, durée, ambiance, référence.

`analyser_musique` donne tempo, premier temps, drops, silences ; analyser l'extrait utilisé plutôt que le morceau entier. Annoncer « mesuré, à vérifier à l'oreille ». Puis marqueurs : structure en couleur (intro, montée, drop, fin), un marqueur par temps.

## 3. Clips
- Chercher (`chercher_clips`), regarder (`planche`), découper les packs (`plans`). Reconnaître un personnage à l'image, pas au nom du fichier.
- Médias sur un NAS : importer par une **lettre de lecteur**, pas par `\\serveur\…` (FilmCraft importe mais rend « MEDIA SET OFFLINE »). Edit long : copier les médias à côté du projet.
- Vitesse : clip interpolé à 240 i/s → **25 %** dans une séquence à 60 i/s ; packs twixtor à 100 %.
- 4K importé zoomé : `clip.scaleToFrameSize`. « Fichier introuvable » à l'import : caractère invisible probable dans le nom.

## 4. Structure
Intro calme (un plan par mesure) → montée (2 temps, 1 temps, demi-temps) → drop (un plan par temps) → fin sur un plan fort. Présenter la feuille `| Temps | Beat | Plan | Effet | Outil |` avant de remplir un long passage. Chaque effet (flash, shake, zoom, split RVB) tombe sur un son ; le reste du temps, laisser respirer.

## 5. Textes et effets
- Un calque par mot, apparition au moment chanté (fondu + échelle 82 → 100 % en 5 images). Une transcription automatique contient des erreurs : les corrections du monteur sont définitives.
- **Transcription dans FilmCraft** : poser la chanson seule sur une piste, calée sur l'edit (sans bruitages), puis `sequence.transcribe` avec `whisper-small`, langue précisée. L'appel dépasse le délai de 60 s mais continue : attendre, puis `transcript.inspect`, ne pas relancer. Les temps sont bons, les mots souvent faux. Ensuite `transcript.createCaptions`, et donner la liste courte des passages douteux.
- **Scripts EffectCraft** : vérifier le chemin du projet ouvert en tête de chaque script ; désigner les calques par leur nom, car les identifiants changent ; police par nom PostScript (`BebasNeue-Regular`) ; rotation 2D = `ADBE Rotate Z` ; régler `outPoint` avant `inPoint`. Activer le remappage temporel crée une clé à 0 : si le plan commence à 0, corriger sa valeur, sinon une mauvaise image apparaît pendant une image.
- FilmCraft ne voit que les polices installées pour tous les utilisateurs, et après redémarrage.
- Texte avec lueur ou RGB Split sur du vide : traînées. Mettre une image ou un rectangle noir dessous.
- EffectCraft : effets par expressions sur un calque dédié ; deux clés à moins d'une image d'écart fusionnent ; flou de bougé de l'effet Transform à 0 (rectangle parasite).
- Détourage : modèle SAM 2.1 Tiny, meilleur que le Roto Brush classique. Dupliquer le calque, détourer la copie, texte entre les deux. Autre méthode : `isnet-anime`, qui produit un cache vidéo utilisé en luma ; très propre sur fond simple, lent. Tester 3 images d'abord : sur un décor chargé il échoue, mettre alors le texte à côté du perso.

## 6. Contrôler puis exporter
1. Regarder des images rendues aux moments clés avant de dire que c'est bon.
2. **Enregistrer le projet** avant chaque export.
3. Windows : `powercfg /setactive SCHEME_MIN`, fenêtre au premier plan.
4. H.264 1080p60, environ 25 Mb/s, AAC 320. Depuis EffectCraft : ProRes 422 HQ, puis FilmCraft pour le MP4 final.
5. Vérifier le fichier (durée, son, lisible) et ne jamais écraser une version précédente.
6. EffectCraft : `renderQueue.add`, puis `renderQueue.render` avec `wait: false`, puis `renderQueue.progress`. Ne pas lire le fichier avant le statut « Done ».
7. Regarder les images autour de chaque coupe du rendu : une image parasite d'une seule image ne se voit pas dans l'aperçu.

## 7. Corrections avec le monteur
- Mettre le rendu dans une séquence FilmCraft avec **un repère numéroté par plan** : il répond « plan 12 » ou donne le temps du lecteur, en secondes:images (20:37 = 20 s et 37 images, pas 20,37 s).
- Plusieurs messages d'affilée : les réunir dans une seule version.
- Relire la timeline avant de remplacer la vidéo par la nouvelle version, au même endroit.
- Un texte, un effet ou un clip se change dans EffectCraft, pas sur la vidéo déjà rendue.
