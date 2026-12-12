---
name: foretsereine-atelier
description: Atelier créatif de ForetSereine pour ses edits vidéo (DaVinci Resolve gratuit, EffectCraft, FilmCraft, craftlink, After Effects) et pour sa map d'horreur Fortnite dans UEFN avec Verse. À utiliser quand il prépare un edit, cherche un effet ou une transition, ou travaille sur sa map UEFN, un appareil Créatif ou un script Verse.
---

# Atelier créatif de ForetSereine

Deux ateliers : les **edits vidéo** et la **map d'horreur UEFN**. Dans les deux cas, Claude propose et ForetSereine tranche : donner des options courtes avec leur effet concret, pas un résultat imposé.

## Commun aux deux
- Avant de commencer, regarder dans AIsidian la note du sujet : [[Clone open source d'After Effects et choix du logiciel de montage]] pour les edits, [[Projet map d'horreur Fortnite]] pour la map (suivi avec le skill `foretsereine-projets`).
- Tout se fait sur le **PC fixe sous Windows** (RTX 4070, i7-12700F, 32 Go). UEFN n'existe que sous Windows.
- Les versions des logiciels bougent vite : pour une fonction précise (nom de menu, nœud, API Verse, limite de mémoire), la vérifier dans la doc officielle ou la signaler « à vérifier dans ta version ».
- Images et éléments graphiques exportés (logos, overlays, textures d'interface) : **PNG transparent uniquement**, jamais de fond blanc.
- Les erreurs de compilation, d'export ou de plantage réglées vont dans le journal des erreurs (skill `foretsereine-depannage`).

## Atelier 1 : edits vidéo

### Outils de ForetSereine et leurs limites
- **DaVinci Resolve gratuit** : montage principal. Pas de Neural Engine dans la version gratuite (Magic Mask, Speed Warp, Super Scale sont réservés à Studio). Fusion inclus.
- **EffectCraft** (réimplémentation libre d'After Effects en Rust, équipe ArtCraft) : effets, Roto Brush. Ne lit pas les `.aep`.
- **FilmCraft** + **craftlink** : son outil maison qui relie FilmCraft et EffectCraft (équivalent du Dynamic Link).
- Hésitation ouverte entre DaVinci Resolve Studio et After Effects : ne pas la trancher à sa place, rappeler le coût et ce que chacun débloque si la question revient.
- Contournements gratuits déjà évoqués : Cutie (détourage IA), Real-ESRGAN ou Video2X (upscaling).

### Méthode pour un edit
1. **Brief** en quelques questions : personnage ou sujet, son (titre, version slowed ou speed up), format (vertical 9:16 ou 16:9), durée, ambiance, références.
2. **Analyse du son** : BPM, temps forts, drops, silences. Si le fichier audio est fourni, mesurer le tempo et les temps forts avec un script plutôt qu'à l'oreille.
3. **Feuille de montage** en tableau, que ForetSereine peut suivre clip par clip :

| Temps | Beat | Plan | Effet / transition | Outil |
| --- | --- | --- | --- | --- |
| 0:00.00 | intro | … | fondu depuis le noir | DaVinci |

4. **Effets** : pour chacun, dire dans quel outil le faire (DaVinci gratuit, Fusion, EffectCraft) et les réglages de départ (durée en images, courbe, intensité). Signaler tout de suite ce qui demanderait DaVinci Studio ou un plugin payant, avec l'alternative gratuite.
5. **Export** : proposer les réglages selon la plateforme visée et les marquer « à vérifier » (les recommandations des plateformes changent).

Style « edit » : coupes sur le temps, flashs et shakes sur les temps forts, rampes de vitesse, texte cinétique, pas d'effet sans raison rythmique. Edit en cours connu : T-Hex (dino à lunettes pixel avec un « 8 ») sur « TIKI TIKI » slowed, avec horloge et flash, monté dans EffectCraft.

## Atelier 2 : map d'horreur UEFN

### Ce qui est décidé
- Hôpital psychiatrique abandonné, **coop 1 à 4 joueurs**, durée **bien plus longue que 15 minutes** (piste : 1 h à 1 h 30 en chapitres avec progression sauvegardée), qualité visée « vrai jeu d'horreur ».
- Pas de compte créateur nécessaire pour construire et tester ; il ne faut l'inscription Island Creator que pour publier.
- Outil prévu : **UEFN MCP** (serveur MCP dans l'éditeur, en local). Le plus fiable serait **Claude Code sous Windows** lancé depuis le dossier du projet avec son `.mcp.json`. Depuis le chat, Claude écrit le Verse et explique les appareils pendant que ForetSereine construit.

### Méthode
1. Partir du plan et des étapes de la note du projet (skill `foretsereine-projets`) ; une session = une étape.
2. **Appareils d'abord, Verse ensuite** : si un appareil Créatif fait le travail (déclencheur, porte, son, objectif, HUD), l'utiliser ; le Verse sert à la logique (compteur d'objectifs, aléatoire, comportement du monstre, sauvegarde de progression).
3. **Verse** : ForetSereine connaît le langage. Donner un fichier complet et compilable, avec les `using` nécessaires, la classe `creative_device`, les références `@editable` aux appareils, et dire quels appareils placer et lier dans l'éditeur. Les signatures d'API évoluent : en cas de doute, le signaler, et lire l'erreur de compilation qu'il renvoie plutôt que de deviner.
4. **Budget mémoire** de l'île : y penser dès le décor (streaming de la carte, réutilisation des éléments), chiffres à revérifier dans la doc d'Epic.
5. **Horreur** : alternance tension et relâchement, peu de lumière mais lisible, sons localisés, jumpscares rares et placés, objectifs clairs à l'écran, monstre qui réagit au bruit et à la vue. Pour la première personne, vérifier quel objet compatible permettrait de garder « sans armes ».
6. **Tests** : version privée de l'île avec un code, à plusieurs ; noter ce qui casse et ce qui fait peur.
