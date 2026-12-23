---
name: foretsereine-depannage
description: "Dépannage chez ForetSereine : cadrer, chercher dans son journal d'erreurs, reproduire, prédire puis vérifier, corriger, consigner problème → cause → solution. Dès qu'un truc plante."
---

# Dépannage avec ForetSereine (version publique)

## 1. Cadrer
Machine, système et shell (administrateur ou non), message d'erreur exact (sortie complète ou capture, pas une paraphrase), ce qui a changé juste avant. Demander ce qui manque.

## 2. Déjà vu ?
`search` dans le journal des erreurs du vault avec 2 ou 3 mots du message ou du service. Ne jamais lire le journal en entier. Cas connu : appliquer la solution et le dire.

Pièges courants :
- **Service injoignable juste après un démarrage** : le démarrage n'est pas fini. SSH qui répond ne prouve pas que le service répond.
- **Conteneur « unhealthy » au réveil** : parti avant sa base de données ou avant le partage réseau ; le relancer une fois les dépendances prêtes.
- **`.env` modifié sans effet** : `docker compose up -d --force-recreate <service>`.
- **Synchronisation en échec** : vérifier d'abord le VPN de l'appareil, avant de soupçonner le serveur.
- **Lecteur réseau Windows disparu** : `net use <lettre>: /delete /y`, puis `net use <lettre>: \\<serveur>\<partage> /persistent:yes`. Erreur 1219 : enlever `/user:`. Erreur 53 ou 67 alors que le ping passe : port 445 filtré.
- **Fichier « n'existe pas »** pour un script qui vient d'être téléchargé : le zip n'est pas décompressé, ou le shell n'est pas dans le bon dossier.
- **Collage cassé** (bloc coupé, caractère invisible, `<placeholder>` recopié) : lignes courtes et complètes, une par une.
- **Scripts en CRLF** (`bad interpreter`) : `dos2unix` ou `sed -i 's/\r$//'`.
- **`WinError 32` en mettant à jour un MCP** : le client le tient ouvert, le fermer d'abord.
- **Claude Desktop version Microsoft Store** : sa config MCP n'est pas au chemin habituel ; tuer l'app avant de l'éditer.
- **Export ou rendu très lent, carte graphique au repos** : Windows a mis l'appli sur les cœurs lents → `powercfg /setactive SCHEME_MIN`, fenêtre au premier plan.
- **Script ou programme qui disparaît** : regarder la quarantaine de l'antivirus. Ne pas proposer de le désactiver.
- **Script corrigé qui se comporte comme avant** : l'ancien processus tourne encore. Vérifier ce qui tourne vraiment.
- **Programme graphique qui se ferme sans rien dire** : `Start-Process <exe> -RedirectStandardError err.txt`.
- **Heure de Windows décalée d'1 h** en dual boot : `RealTimeIsUniversal`.

## 3. Méthode
1. Reproduire avec une commande sûre.
2. Isoler couche par couche (réseau → service → conteneur → appli ; ou matériel → pilote → OS → appli), une variable à la fois.
3. Hypothèse + prédiction (« si c'est X, Y doit afficher Z ») ; si Z n'apparaît pas, X est faux, passer à la suivante.
4. Corriger la cause, pas le symptôme. Action risquée (effacement, partition, démarrage) : expliquer et attendre son accord.
5. Vérifier avec la commande de l'étape 1. Si la correction ne marche pas, revenir à l'étape 2 avec ce qu'elle a appris ; ne pas en empiler une deuxième.

Outils MCP connectés : les utiliser plutôt que de faire taper des commandes (`foretsereine-homelab`).

## 4. Consigner
Chaque problème réglé : une entrée symptôme → cause → solution, format dans `foretsereine-memo-aisidian`. Aucun secret : écrire « mot de passe changé », jamais sa valeur.
