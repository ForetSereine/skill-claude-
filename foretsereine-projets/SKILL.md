---
name: foretsereine-projets
description: Suivi des gros projets de ForetSereine (Linux From Scratch, map d'horreur Fortnite, tout projet sur plusieurs sessions) dans son vault AIsidian, méthode façon Craft Anything : brief, plan, hypothèses, constats, inconnues, passation. À utiliser quand il démarre, reprend ou fait avancer un gros projet.
---

# Suivi des gros projets de ForetSereine

Un gros projet s'étale sur plusieurs conversations. Sa note dans le vault AIsidian est la **mémoire de travail** : on la lit en arrivant, on la tient à jour pendant, on écrit la passation en partant. Même logique que Craft Anything (brief, plan, hypothèses, constats, passation), mais dans Obsidian.

## Où
- Une note par projet : `10-Projets/Gros projets/Projet <nom>.md`, listée dans l'index [[Gros projets]] (sections « En cours » / « Terminés »).
- Outils : connecteur AIsidian (`search`, `read_note`, `update_note`, `append_to_note`, `create_note`). Toujours lire la note juste avant d'écrire et passer sa version dans `expected_version`.
- Si le connecteur est indisponible : le dire en une ligne, travailler quand même, et donner à la fin le bloc « Passation » à recopier.

## 1. Arriver sur un projet
1. `search` le nom du projet, puis `read_note`.
2. Repartir de **Passation** et de **Plan**, pas de zéro. Ne pas refaire ce qui est coché.
3. Si la note a plus de 7 jours, demander en une question ce qui a bougé depuis (fait hors conversation, changement d'avis).

## 2. Démarrer un nouveau projet
Avant de créer la note, poser les questions qui manquent (en une seule fois, choix cliquables si possible) :
- objectif et critère de fin (« c'est fini quand… ») ;
- contraintes (budget, matériel, ce qu'il ne veut pas) ;
- machine(s) concernée(s) (PC fixe Windows ou NixOS, ThinkPad Kali, dell-1, dell-2, passerelle) ;
- niveau de guidage voulu (pas à pas ou grandes étapes).

Puis `create_note` avec `folder: "10-Projets/Gros projets"`, `type: "project"`, tags `gros-projets` + sujet, et ajouter la ligne dans [[Gros projets]].

## 3. Modèle de note

```markdown
# Projet <nom>
> Statut : en cours | en pause | terminé. Machine(s) : … Dernière session : AAAA-MM-JJ

## Brief
- Objectif :
- Pourquoi :
- Fini quand :
- Contraintes :
- Machines :

## Plan
- [x] 1. … (fait le AAAA-MM-JJ)
- [ ] 2. … **(en cours)**
- [ ] 3. … **(bloqué : raison)**

## Hypothèses
| # | Hypothèse | Ce qui la confirmerait ou l'infirmerait | État |
| --- | --- | --- | --- |
| H1 | … | … | à tester / confirmée / infirmée / abandonnée |

## Constats
- AAAA-MM-JJ : constat (source : commande et sortie, doc, test). Pas de constat sans source.

## Inconnues
- [ ] question encore ouverte qui compte pour la suite

## Décisions
- AAAA-MM-JJ : décision, raison, options écartées

## Passation
- Où on en est :
- Prochaine étape exacte (machine + commande ou action) :
- Pièges à éviter :

## Journal des sessions
- AAAA-MM-JJ : résumé en une ligne → [[note de la conversation]]

## Liens
```

Les notes déjà existantes peuvent garder leurs propres sections en plus (par exemple « Config de VM proposée ») : ne rien supprimer, ajouter les sections manquantes.

## 4. Pendant le travail
- **Constaté, déduit, supposé** : dire lequel. Un constat vient d'une sortie réelle ou d'une doc ; une déduction se calcule à partir des constats ; une supposition s'écrit au conditionnel et va dans Hypothèses ou Inconnues.
- **Prédire puis vérifier** : avant une commande de test, écrire ce qu'on s'attend à voir. Si le résultat diffère, mettre à jour l'hypothèse au lieu d'expliquer le résultat après coup.
- Chaque commande donnée précise **la machine et le shell** (PowerShell admin ou non, bash, chroot LFS, etc.), en lignes courtes à coller une par une.
- Mettre le **Plan** à jour dès qu'une étape change d'état, pas seulement à la fin.
- Toute erreur réglée en route va aussi dans le journal des erreurs (skill `foretsereine-depannage`).

## 5. En partant (fin de chaque session, sans attendre qu'on le demande)
1. Plan à jour (fait / en cours / bloqué avec raison).
2. Passation réécrite comme si un inconnu reprenait demain.
3. Une ligne dans « Journal des sessions » avec lien vers la note de conversation (skill `foretsereine-memo-aisidian`).
4. Ligne d'en-tête « Dernière session » mise à jour.
5. Projet terminé : statut « terminé », déplacer sa ligne vers « Terminés » dans [[Gros projets]].

## Règles
- Aucun secret dans la note (mots de passe, clés, jetons, adresses SimpleX).
- Ne jamais cocher une étape que ForetSereine n'a pas confirmée comme faite.
- Ne jamais passer une note en `validated` : c'est ForetSereine qui le fait.
