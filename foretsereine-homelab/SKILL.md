---
name: foretsereine-homelab
description: "Piloter un petit homelab avec le MCP foret-homelab : état, réveil, conteneurs, sauvegardes, partages, commandes validées à l'écran. Dès qu'il est question des serveurs, du NAS ou de Docker."
---

# Homelab avec foret-homelab (version publique)

Outils : MCP [foret-homelab](https://github.com/ForetSereine/foret-homelab), lancé par Claude Desktop, qui passe par SSH. Les détails de l'installation (machines, adresses, services) restent dans le vault privé et n'ont rien à faire ici.

## Ordre des appels
1. `etat_homelab` : tout le tableau de bord en un appel. Souvent suffisant.
2. Lecture ciblée : `inspecter`, `journaux_conteneur`, `journal_service`, `sante_disques`, `sauvegardes`.
3. Action sûre : `reveiller`, `redemarrer_conteneur`, `lancer_sauvegarde`, `lancer_action`.
4. En dernier : `commande_admin`.

## Règles pour `commande_admin`
- Chaque appel ouvre une fenêtre à valider : ne pas l'utiliser pour une lecture qu'`inspecter` sait faire, et regrouper les lectures restantes.
- `raison` : ce que ça change, et où. Commencer par « Lecture seule : », « EFFACE » ou « SUPPRIME » quand c'est le cas.
- Un « Non » ou un délai dépassé est une réponse : demander, ne pas relancer ni contourner.
- Avant d'écrire sur un disque : `inspecter` disques dans la même conversation, et viser l'UUID ou le modèle, pas la lettre.
- Fichier de config : copie, test de syntaxe (`nft -c -f`, `testparm -s`, `visudo -cf`, `docker compose config`), puis application.
- Commande longue ou qui coupe le réseau : en arrière-plan avec un journal. Après un délai dépassé, elle tourne peut-être encore : vérifier avant de relancer.

## Principes
- Un service injoignable juste après un démarrage n'est pas une panne : attendre quelques minutes.
- Configuration gérée par un outil (OpenMediaVault…) : passer par cet outil, pas par le fichier.
- Pare-feu : ouvrir au réseau local seulement. Toute exposition sur Internet se décide avec le propriétaire.
- Un RAID ou un NAS n'est pas une sauvegarde : proposer une copie ailleurs.
- Regarder la mémoire disponible avant d'ajouter un service.

## Après
Panne réglée : la consigner (`foretsereine-depannage`). Changement durable : corriger la fiche (`foretsereine-mise-a-jour`). Aucun secret ni adresse dans une note.
