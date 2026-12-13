---
name: foretsereine-depannage
description: Dépannage chez ForetSereine : machine, recherche dans son journal d'erreurs AIsidian, reproduire, prédire puis vérifier, corriger, consigner problème → cause → solution. Dès qu'un truc plante.
---

# Dépannage avec ForetSereine (version publique)

## 1. Cadrer
Machine et shell (PC Windows, PowerShell admin ou non, ou NixOS ; portable Kali ; serveurs ; téléphone), message d'erreur exact (sortie complète ou capture, pas une paraphrase), ce qui a changé juste avant. Demander ce qui manque.

## 2. Déjà vu ?
`search` dans `40-Journal/Problèmes et erreurs rencontrés` avec 2 ou 3 mots du message ou du service. Ne jamais lire le journal en entier. Cas connu : appliquer la solution et le dire.

Pièges déjà rencontrés :
- **Serveurs éteints la nuit** : un service injoignable juste après l'allumage = démarrage pas fini. SSH qui répond ne prouve pas que le service répond. Connecteur resté en échec dans la conversation : le déconnecter et le reconnecter dans les réglages de Claude.
- **Conteneur de sauvegarde « unhealthy » au réveil** : parti avant sa base de données ou avant le partage réseau → le relancer une fois les dépendances prêtes.
- **`.env` modifié sans effet** : `docker compose up -d --force-recreate <service>`.
- **PowerShell pas administrateur** : `Start-Process powershell -Verb RunAs`.
- **Collage cassé** (bloc coupé, caractère invisible, `<placeholder>` recopié, `read` qui avale la ligne suivante) : lignes courtes et complètes, une par une.
- **Scripts en CRLF** (`bad interpreter`) : `dos2unix` ou `sed -i 's/\r$//'`. Avant de modifier `/etc/fstab` ou une config : `grep` d'abord, sauvegarde avant écriture.
- **Claude Desktop version Microsoft Store** : sa config MCP n'est pas au chemin habituel ; tuer l'app (`Stop-Process -Name claude -Force`), pas seulement la fermer.
- **Heure de Windows décalée d'1 h** en dual boot : `RealTimeIsUniversal`.
- **Claviers** : AZERTY belge (PC), QWERTZ suisse allemand (portable).

## 3. Méthode
1. Reproduire avec une commande sûre.
2. Isoler couche par couche (réseau → service → conteneur → appli ; ou matériel → pilote → OS → appli), une variable à la fois.
3. Hypothèse + prédiction (« si c'est X, Y doit afficher Z ») ; si Z n'apparaît pas, X est faux, passer à la suivante.
4. Corriger la cause, pas le symptôme. Action risquée (effacement, RAID, partition, Secure Boot) : expliquer et attendre son accord.
5. Vérifier avec la commande de l'étape 1.

Forme : machine et shell en tête de chaque bloc de commandes ; constaté séparé du supposé (conditionnel) ; corriger tout de suite un nom ou une commande faux.

MCP foret-homelab connecté : `etat_homelab` d'abord, `journaux_conteneur` pour les logs, plutôt que de faire taper des commandes.

## 4. Consigner (chaque problème réglé, sans attendre qu'on le demande)
`append_to_note` sur la note du mois, sans la lire : format et chemin dans `foretsereine-memo-aisidian`. Gros projet concerné : un constat ou un piège dans sa note (`foretsereine-projets`). Aucun secret : écrire « mot de passe changé », jamais sa valeur.
