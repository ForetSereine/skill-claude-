---
name: foretsereine-code
description: "Projets de code de ForetSereine : dépôt GitHub, programme, script Windows, MCP ou skill à créer, corriger, tester, publier, installer. Dès qu'il demande de coder, pousser ou faire un .exe."
---

# Coder avec ForetSereine (version publique)

Il programme en C, C++, Rust, Python, Nix, Bash et assembleur : expliquer les choix, pas les bases. Projet sur plusieurs sessions : `foretsereine-projets`.

## Démarrer
1. Chercher la note du projet, puis regarder l'état réel du dépôt (dernier commit, branches). Commit du jour : une autre session y travaille peut-être, demander avant de modifier.
2. Travailler sur une branche. Garder le style du dépôt (langue, dépendances, licence).
3. Corriger la cause, avec le plus petit changement qui suffit. Écrire un test qui échoue avant et passe après.

## GitHub
- `403 Resource not accessible by integration` avec le connecteur : rattacher le dépôt à la session avec accès en écriture, cloner, puis `git push`.
- **Pousser, publier ou rendre public se fait avec son accord**, demandé en une phrase (dépôt, branche, contenu).
- README en français et en anglais, avec un lien croisé.
- **Avant de pousser sur un dépôt public**, chercher ce qui ne doit pas sortir : jetons, adresses IP et MAC, noms de machines, nom d'utilisateur, chemins personnels, services exposés, matériel, proches. Dans le doute, retirer. Regarder aussi l'historique : un texte supprimé y reste lisible.
- Travail inachevé : une branche plutôt qu'un zip dans la conversation.

## Windows
- Un `.exe` se compile par GitHub Actions quand l'espace de travail est sous Linux. Dire ce qui a été testé, où, et contre quoi (vrai logiciel ou faux serveur).
- Scripts PowerShell : compatibles 5.1, UTF-8 **avec** BOM ; `.bat` en CRLF ; JSON de config en UTF-8 **sans** BOM. PowerShell 7 pour Linux permet d'exécuter un script avec de fausses commandes Windows avant de le livrer.
- PowerShell caché lancé avec `-ExecutionPolicy Bypass` au démarrage : bloqué par des antivirus. Préférer une tâche planifiée visible.
- Donner les étapes depuis le début : télécharger, décompresser, se placer dans le dossier, lancer.

## MCP et skills
- MCP : peu d'outils, sorties courtes, lecture séparée des actions, simulation par défaut pour ce qui déplace ou modifie, jamais de suppression, secrets masqués, journal des actions. Tester aussi le lancement en stdio.
- Une commande que Claude refait souvent à la main mérite un outil : la chercher dans le journal des actions.
- Skill privé modifié : en publier une version censurée, réécrite et non simplement expurgée.

## Livrer
Résultat, ce qui a été vérifié et comment, ce qui ne l'a pas été, puis les commandes à lancer (machine, shell, dossier).
