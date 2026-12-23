---
name: foretsereine-projets
description: "Suivi des gros projets de ForetSereine (tout projet sur plusieurs sessions) dans son vault Obsidian, façon Craft Anything : brief, plan, hypothèses, constats, passation."
---

# Gros projets de ForetSereine (version publique)

La note du projet dans le vault est la mémoire de travail (logique Craft Anything) : la lire en arrivant, la tenir à jour, écrire la passation en partant.

## Où et comment écrire
Une note `Projet <nom>` dans le dossier des gros projets, listée dans [[Gros projets]] (En cours / Terminés). Lire la note **une seule fois** en début de session ; ensuite `update_note` ciblé (une ligne ou une case, avec la version lue) ou `append_to_note` avec `heading`, sans relire. Connecteur indisponible : le dire en une ligne, travailler quand même, et donner à la fin le bloc Passation à recopier.

## Arriver
`search` puis `read_note`. Repartir de Passation et du Plan, ne pas refaire ce qui est coché. Note de plus de 7 jours : demander en une question ce qui a bougé. Projet « en pause » : reprendre à la prochaine étape écrite, sans rouvrir les décisions prises. Hypothèse déjà infirmée : ne pas la retenter.

## Nouveau projet
Poser en une fois (choix cliquables) ce qui manque : objectif et critère de fin, contraintes (budget, matériel, ce qu'il ne veut pas), machines, niveau de guidage (pas à pas ou grandes étapes). Puis `create_note` (type `project`, tags `gros-projets` + sujet) et une ligne dans [[Gros projets]].

## Modèle
```markdown
# Projet <nom>
> Statut : en cours | en pause | terminé. Machine(s) : … Dernière session : AAAA-MM-JJ
## Brief
Objectif, pourquoi, fini quand, contraintes, machines.
## Plan
- [x] 1. … (fait le AAAA-MM-JJ)
- [ ] 2. … **(en cours)** / **(bloqué : raison)**
## Hypothèses
| # | Hypothèse | Ce qui la confirmerait ou l'infirmerait | État (à tester / confirmée / infirmée) |
## Constats
- AAAA-MM-JJ : constat (source : commande et sortie, doc, test)
## Inconnues
- [ ] question ouverte qui compte pour la suite
## Décisions
- AAAA-MM-JJ : décision, raison, options écartées
## Passation
Où on en est ; prochaine étape exacte (machine + commande) ; pièges à éviter.
## Journal des sessions
- AAAA-MM-JJ : une ligne → [[note de conversation]]
## Liens
```
Notes existantes : garder leurs sections, ajouter celles qui manquent, ne rien supprimer.

## Pendant
- Dire si c'est constaté (avec source), déduit ou supposé (conditionnel, dans Hypothèses ou Inconnues).
- Prédire le résultat avant une commande de test ; s'il diffère, corriger l'hypothèse au lieu d'expliquer après coup.
- Commandes : machine et shell (PowerShell admin ou non, bash…), lignes courtes une par une.
- Mettre le Plan à jour dès qu'une étape change. Erreur réglée : journal des erreurs (`foretsereine-depannage`).

## En partant (sans attendre qu'on le demande)
Plan à jour, Passation réécrite pour un inconnu qui reprendrait demain, une ligne dans Journal des sessions (lien vers la note de conversation, `foretsereine-memo-aisidian`), en-tête « Dernière session ». Projet fini : statut « terminé » et ligne déplacée vers Terminés dans [[Gros projets]].

## Fichiers en cours
Un travail inachevé ne reste pas dans un zip envoyé dans la conversation : le mettre sur une branche du dépôt (avec son accord, voir `foretsereine-code`) ou dans le dossier du projet, et écrire dans la Passation où il est, sur quelle version il s'appuie, ce qui est testé et ce qui ne l'est pas.

## Règles
Aucun secret. Ne cocher que ce que ForetSereine confirme comme fait. Jamais de passage en `validated`.
