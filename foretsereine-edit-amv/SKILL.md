---
name: foretsereine-edit-amv
description: "Edit AMV : anime monté sur une chanson chantée, paroles à l'écran, romance, couple, histoire ou mélange d'animés. À charger avec foretsereine-montage dès qu'il est question d'un AMV ou d'un edit à paroles."
---

# Edit AMV (version publique)

Ce skill dit **quoi monter**. Pour la technique (FilmCraft, EffectCraft, vitesses des clips, détourage, pièges, export), charger aussi `foretsereine-montage`.

## AMV ou edit normal ?

| | AMV | Edit normal (`foretsereine-edit-normal`) |
|---|---|---|
| Musique | chanson, on suit les **paroles** | phonk, hoodtrap, slowed, on suit le **drop** |
| Sujet | histoire, couple, plusieurs animés | un perso (ou un duo) mis en valeur |
| Montage | plans tous différents, du début à la fin | intro, puis la même série de plans jouée 2 fois |
| Texte | presque toujours, mot par mot | rare : nom, titre |

Cas mixte (chanson + drop répété, comme « Paparrazi » ou « One Kiss ») : structure du normal, textes de l'AMV. Si la musique ne tranche pas, demander au monteur.

## Cibles
Mesurées en décembre 2026 sur 52 AMV de référence. Ce sont des repères, pas des limites.

- Format **16:9** (48 sur 52), 1080p60. Durée : 26 s en médiane, le plus souvent 15 à 40 s.
- Un plan dure **0,6 s** en médiane, la moitié entre 0,4 et 0,9 s. Environ 1 sur 10 dépasse 1,5 s : ce sont les respirations.
- La coupe suit **le mot chanté**, pas chaque kick.
- Transitions surtout franches : environ 1 coupe sur 4 est floutée (3 sur 4 dans un edit normal). Pas de shake permanent.

## Étapes

1. **Brief** : chanson et extrait, animé(s), couple ou thème, durée. Une phrase d'intention : « elle tombe amoureuse », « tous mes romcoms ».
2. **Paroles d'abord** : texte exact et instant de chaque mot, avant de choisir le moindre plan. La transcription automatique se trompe : le monteur corrige, sa version est définitive (méthode FilmCraft dans `foretsereine-montage`). Lui demander aussi où commence l'extrait (par les paroles, pas en secondes) et s'il veut toutes les paroles ou seulement des mots forts à certains endroits.
3. **Découpage mot → plan**, à montrer au monteur avant de monter :
   `| Temps | Mot(s) | Plan qui illustre le mot | Lien avec le plan d'avant | Place et style du texte | Effet |`
   Un doute sur un clip ou sur sa place : demander au monteur. S'il manque un clip précis, décrire la scène cherchée et mettre un plan provisoire nommé « (a remplacer) ».
4. **Clips** : chercher par *sens du mot*, puis vérifier à l'image.
5. **Montage nu**, sans texte ni effet. S'il ne tient pas seul, changer les plans.
6. **Textes**, puis **effets**, puis contrôle.

### Choisir le plan : la règle qui fait l'AMV
Le plan **montre le mot**. Exemples vus dans les références : EYES sur un gros plan d'yeux, SUNROOF sur une voiture, DANCE sur un perso qui danse, « in every note » sur piano, violon, guitare et batterie, CRAZY sur un fond psychédélique.
- Mot concret : l'objet ou le geste. Émotion : une expression du visage. Mot vide (the, and, to) : garder le plan précédent.
- Un seul animé : suivre l'ordre de l'histoire (rencontre, doute, moment fort, ensemble).
- Plusieurs animés : un perso différent par mot, avec la même direction de regard ou de mouvement d'un plan à l'autre.
- Garder le plus beau plan pour le mot le plus fort, pas pour le début.
- **Le plan répond aussi à ses voisins**. Un beau plan qui ne dit rien à cet endroit est à changer. Raccords qui marchent : un œil → la photo du même œil, un profil → un autre profil, la photo prise → le négatif, la même pose par deux persos.
- Une idée qui tient l'edit entier vaut mieux qu'une suite d'effets. Exemple : Akane star, puis paparazzi, puis chute, avec une couleur par partie (bleu, vert, rouge) et un décor qui revient changé (le mur d'enquête).

## Textes
- **Grand** : le mot fort prend la moitié de la largeur ou plus. Les petits mots restent petits, à côté.
- **Derrière le perso** pour les mots forts : perso détouré par-dessus (vu dans au moins 16 des 52 AMV). Choisir un plan où il est net et assez centré, et vérifier que le mot reste lisible.
- **Couleur prise dans l'image** : cheveux, yeux, décor, ou blanc. Ombre portée ou contour pour détacher.
- **Au plus 2 polices par écran** : une épaisse (type Bebas Neue) et une script ou serif pour le petit mot. L'ambiance décide : ronde et colorée pour une comédie, serif ou script pour une romance triste, condensée pour l'action.
- Une phrase se construit mot par mot et reste affichée jusqu'à la coupe. Un mot long peut se couper en syllabes sur plusieurs plans (IN- / INHIBI- / -TIONS).
- Le mot apparaît **au moment chanté**, en 3 à 5 images, puis bouge à peine.
- Jamais sur les yeux ou la bouche. Pas de mot minuscule au centre du visage.
- Le mot reste **aussi longtemps qu'il est chanté**, même s'il traverse 2 ou 3 plans.
- Pas de texte de parole sur un plan qui en porte déjà un.
- Le mot peut **faire partie du décor ou de l'action** : post-it collé sur le mur, mot qui s'ajoute au flash, moitié du mot de chaque côté du perso, lettres qui tombent avec lui. Le perso cache le milieu du mot : le couper en deux (PA / PA) s'il devient illisible.

**Idées fortes, 1 ou 2 par edit, sur le refrain** : même mot fixe au centre pendant que les plans défilent dessous (SHINE) ; police qui change toutes les 4 à 8 images (FAIRY) ; mot gardé quand le perso devant change ; image à l'intérieur des lettres ; écran découpé en 3 bandes ; fond graphique plein écran sur une phrase drôle.

## Effets
- Base : zoom lent, léger glow, étalonnage cohérent par section.
- Flash blanc ou fondu court sur un changement de section, pas à chaque coupe.
- Moment fort : 1 ou 2 plans en teinte unie, split RVB ou noir et blanc.
- Un effet qui gêne la lecture du mot est à retirer.
- Bruitage court quand l'image montre une action sonore (appareil photo sur les flashs), calé à l'image près et plus bas que la chanson.
- Éclairs plein écran : rester sous 3 par seconde, les compter sur le rendu. S'il y en a autant ou plus, le dire au monteur et conseiller un avertissement avant de poster.

## Variantes
- **Romance multi-animés, chanson pop** : coloré, rapide, un mot par plan.
- **Couple, un animé** : plans plus longs (environ 0,7 à 1,1 s), textes sobres. Un dialogue de l'animé peut ouvrir, sous-titré dans le même style, avant que la chanson parte.
- **Action, rap** : coupes sur les impacts, texte plus rare et plus gros sur les mots durs.
- **Un mot par scène (LOVE)** : scènes de 2 à 3 s, seul le mot change de place, de matière et de couleur.
- **Graphique** : fenêtres, stickers, bandes. Beaucoup de travail, prévenir avant.

## Fin
Dernier mot sur un plan gardé 1 à 2 s, puis noir. Crédit discret : « edit by » et le pseudo du monteur.

## Contrôle avant de dire que c'est bon
1. Regarder une image par mot : lisible, bien écrit, pas sur le visage, plan en rapport ?
2. Couper le son : l'histoire se comprend encore ? Chaque plan a-t-il un lien avec celui d'avant et celui d'après ?
3. `plans` (foret-atelier, `duree_min` 0.15) sur l'export rangé dans Vidéos : médiane vers 0,6 s, quelques plans longs.
4. Claude mesure mais n'entend pas : dire « à vérifier à l'oreille » pour le calage des mots.

## S'inspirer sans copier
Analyser quelques edits de référence avec ffmpeg (coupes, tempo, textes), puis garder le rythme et la structure, et trouver sa propre histoire et ses propres visuels. Ne pas recopier un edit plan par plan.
