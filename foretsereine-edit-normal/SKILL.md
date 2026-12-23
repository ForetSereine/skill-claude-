---
name: foretsereine-edit-normal
description: "Edit non AMV : perso mis en valeur, trend, phonk ou hoodtrap avec drop, aura, Minecraft, texte animé. À charger avec foretsereine-montage dès qu'il est question d'un edit de perso, d'une trend ou d'un drop."
---

# Edit normal, tout ce qui n'est pas un AMV (version publique)

Ce skill dit **quoi monter**. Pour la technique (FilmCraft, EffectCraft, vitesses des clips, détourage, pièges, export), charger aussi `foretsereine-montage`.

Chanson chantée, paroles à l'écran, couple ou histoire : c'est un AMV, prendre `foretsereine-edit-amv`. Ici, on met **un perso** en valeur sur **un drop**.

## La recette de base : intro, drop, boucle
Mesurée en décembre 2026 sur 78 edits normaux de référence : 51 rejouent la même série de plans.

| Partie | Repère | Contenu |
|---|---|---|
| Intro | 0 à 4,8 s (un quart à un tiers de l'edit) | une idée simple qui fait attendre le perso |
| Drop, boucle 1 | environ 4,9 s | **8 plans, un par temps** (0,5 à 0,65 s chacun) |
| Drop, boucle 2 | même durée | **les mêmes plans, même ordre**, effets différents |
| Sortie | 0,5 à 1 s | fondu vers gris ou noir, pseudo |

Total : 16 s en médiane, souvent 11 à 20 s. Tempo courant : 100 à 128 BPM. La boucle dure un nombre entier de mesures : 8 temps le plus souvent. Calculer avec le vrai tempo (durée d'un temps = 60 / BPM), ne pas recopier 4,9 s.

Cadre : les références sont surtout carrées ou verticales (56 sur 78), mais ce skill vise le **16:9**. Rester en 1080p60 et garder visage et texte dans le carré central, pour pouvoir recadrer.

## Étapes
1. **Brief** : perso, morceau, variante (plus bas), idée d'intro, couleur dominante.
2. **Trouver le vrai drop** : `analyser_musique`, puis vérifier sur la forme d'onde des basses, parce que l'outil l'a déjà placé trop tôt. Poser un marqueur par temps.
3. **8 plans forts** (plus 1 ou 2 de secours) : visage net, regard ou geste, fonds et couleurs variés. Alterner gros plan et plan plus large.
4. Montrer la feuille `| Temps | Beat | Plan | Effet boucle 1 | Effet boucle 2 |`.
5. Monter la boucle 1 sans effet, la valider, la dupliquer, puis poser les effets.

Un edit réussi tient à la qualité des 8 plans et au calage. Les effets viennent après.

## Idées d'intro
- **Galerie** : persos ou tenues en PNG sur fond uni, un par temps, arrêt sur l'élu.
- **Appel Discord** : avatars ronds qui parlent, se coupent un par un, il en reste un.
- **Roue ou roulette 3D** : persos qui tournent, ralentissement, arrêt sur l'élu.
- **« Who is the best… ? »** : question, faux choix, bonne réponse.
- **« Lights, camera, action »** : un mot par temps sur fond noir ou blanc.
- **Scène ou dialogue** : 3 à 5 s d'animé avec sa voix, coupées net par le drop.
- **Fausse vidéo ou mème** : sans rapport au début, puis le perso surgit.
- **Mots colorés** au centre d'un fond noir étoilé, un par syllabe.

## Le mouvement d'un plan au drop
C'est lui qui donne l'effet pro. Pour chaque plan, à 60 i/s :
1. **Entrée, 4 à 6 images** : surexposé et très flou, il devient net avec une forte décélération (zoom qui se pose, ou arrivée latérale).
2. **Tenue** : zoom lent, jamais une image figée.
3. **Sortie, 4 à 6 images** : la lumière baisse un peu, puis accélération, flou et éclat blanc dans la coupe.

Environ 3 coupes sur 4 passent par un flou, un peu plus d'une sur trois par un flash. Le point le plus violent tombe **sur le kick**, pas après. Courbes d'accélération toujours, jamais de mouvement linéaire. Garder le même sens sur 2 plans de suite, puis changer.

## Effets
- **Boucle 1 propre** : glow, trame de points (halftone) légère, étalonnage saturé.
- **Boucle 2 plus forte** : split RVB, noir et blanc ou négatif sur une moitié d'écran puis l'autre, contour lumineux, teinte unie, mosaïque 3 × 3, distorsion.
- Négatif : 2 à 4 images, sur un temps précis. Shake : sur les gros kicks seulement.
- Un effet principal par plan, 3 ou 4 familles au total dans l'edit.
- Une couleur dominante liée au perso (bleu pour Akane, violet pour Ai, orange pour Masha).
- Le visage doit rester lisible au milieu de chaque plan.
- Éclairs répétés : rester sous 3 flashs plein écran par seconde, plus rapide peut déclencher une crise chez les personnes photosensibles.

## Variantes
- **Trend mignonne** : fond clair, couleurs vives, transitions rondes. La recette de base telle quelle.
- **Aura, combat** (Cid, Kirito, Gojo, Asuna) : 16:9, intro plus longue avec une vraie réplique, musique baissée dessous, silence ou noir juste avant le drop, puis coupes sur les coups. Souvent pas de boucle à l'identique : varier les plans et finir sur le plus fort. Couleurs sombres et une seule teinte vive.
- **Typographique** (FASHION, Furina) : le mot est le sujet, police géante, perso détouré devant, mise en page qui change à chaque temps.
- **Minecraft, SMP** : pseudo au-dessus du joueur, contour lumineux de sa couleur, vignettes autour du perso, plans cinématiques déjà faits (à créditer). Si une chanson porte l'edit, prendre les règles de texte de `foretsereine-edit-amv`.
- **Multi-persos** : un perso par temps, sans boucle, chacun avec sa couleur.

## Texte
Peu : le nom du perso, un mot sur le drop, le pseudo. Gros et derrière le perso, ou petit et fixe en bas. Pas de paroles mot par mot, sauf typographique.

## Contrôle avant de dire que c'est bon
1. Images rendues juste avant, pendant et après 3 coupes du drop : flou, éclat, net, dans cet ordre.
2. `plans` (foret-atelier, `duree_min` 0.15) sur l'export rangé dans Vidéos : durée des plans égale à un temps, à une ou deux images près. Les flashs peuvent créer de fausses coupes.
3. La fin raccorde avec le début pour la boucle TikTok.
4. Claude mesure mais n'entend pas : faire valider le drop à l'oreille.

## S'inspirer sans copier
Analyser quelques edits de référence avec ffmpeg (coupes, tempo, transitions), puis garder le rythme et la structure, et trouver ses propres plans et sa propre intro. Ne pas recopier un edit plan par plan.
