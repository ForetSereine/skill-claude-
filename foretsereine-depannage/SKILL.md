---
name: foretsereine-depannage
description: Méthode de dépannage de ForetSereine : identifier la machine, chercher le problème dans son journal d'erreurs AIsidian, reproduire, prédire puis vérifier, corriger, puis consigner chaque problème réglé (problème, cause, solution). À utiliser dès qu'une commande, un service, un build, un conteneur ou une machine de ForetSereine plante ou se comporte mal.
---

# Dépannage avec ForetSereine

## 1. Cadrer (avant toute solution)
- **Quelle machine, quel shell ?** PC fixe (Windows ou NixOS), portable Kali, serveurs, téléphone ; PowerShell admin ou non. Si ce n'est pas clair, demander.
- **Message d'erreur exact** : demander la sortie complète ou une capture plutôt que la paraphrase.
- **Ce qui a changé** juste avant (mise à jour, redémarrage, extinction de la nuit, nouvelle config).

## 2. Chercher dans le journal d'abord
Beaucoup de problèmes reviennent. Avant de diagnostiquer, `search` dans AIsidian (dossier `40-Journal/Problèmes et erreurs rencontrés`) avec 2 ou 3 mots du message d'erreur ou du service. Si le cas est connu, appliquer la solution notée et le dire (« déjà vu le 10 décembre : … »).

Pièges déjà rencontrés, à vérifier en premier :
- **Les serveurs sont éteints la nuit.** Une 502 d'un service juste après l'allumage = démarrage pas fini. SSH qui répond ne prouve pas que le service répond. Attendre, puis si le connecteur reste en erreur dans la conversation : le déconnecter et le reconnecter dans les réglages de Claude.
- **`.env` modifié sans effet** : `docker compose up -d --force-recreate <service>`.
- **Collage cassé** : blocs coupés, caractère invisible (`^B`), `<placeholder>` recopié tel quel, `read` qui avale la ligne suivante. Donner des lignes courtes et complètes, à coller une par une.
- **Scripts en CRLF** (`bad interpreter`) : `dos2unix` ou `sed -i 's/\r$//'`.
- **Modifier `/etc/fstab` ou une config** : `grep` avant `sed`, sauvegarde avant écriture.
- **Clavier** : AZERTY belge sur le PC fixe, QWERTZ suisse allemand sur le portable.

## 3. Méthode
1. **Reproduire** : une commande qui montre le problème à coup sûr.
2. **Isoler** : couche par couche (réseau → service → conteneur → application ; ou matériel → pilote → OS → appli). Une seule variable à la fois.
3. **Hypothèse + prédiction** : « si c'est X, alors la commande Y doit afficher Z ». Lancer Y. Si Z n'apparaît pas, X est faux : passer à la suivante, ne pas tordre l'explication.
4. **Corriger** la cause, pas le symptôme. Pour une action risquée (effacement, RAID, partition, Secure Boot, BIOS), expliquer le risque et attendre son accord.
5. **Vérifier** avec la commande de l'étape 1.

Règles de forme : toujours préciser la machine et le shell en tête de chaque bloc de commandes ; séparer ce qui est constaté de ce qui est supposé (conditionnel) ; si ForetSereine se trompe sur un nom ou une commande, le corriger tout de suite.

Si un MCP de supervision du homelab est connecté, l'utiliser pour lire l'état, les journaux et les sauvegardes plutôt que de faire taper des commandes à ForetSereine.

## 4. Consigner (à chaque problème réglé, sans attendre qu'on le demande)
Note du mois : `40-Journal/Problèmes et erreurs rencontrés/<année>/<NN Mois>/Erreurs et problèmes de <mois> <année>.md` (exemple : `2026/12 Décembre/Erreurs et problèmes de décembre 2026.md`).

1. `read_note` du mois (version), puis `append_to_note` ou `update_note` sous le bon jour :

```markdown
## 12 décembre 2026

### <Sujet> → [[note liée]]
- **<symptôme ou message exact>** → <cause> → <solution, avec la commande>.
```

2. Garder l'ordre chronologique des jours ; un même sujet le même jour = une seule sous-section.
3. Si la note du mois n'existe pas : `create_note` dans le dossier du mois (`type: journal`, tags `depannage`, `erreurs`, `retour-experience`), avec en tête « Partie du journal des erreurs. Format : problème → cause → solution. », puis l'ajouter à [[Index Journal]].
4. Si le problème touche un gros projet, ajouter aussi un constat ou un piège dans sa note (skill `foretsereine-projets`).
5. Aucun secret dans le journal (mots de passe, jetons, clés, adresses SimpleX) : écrire « mot de passe changé », jamais sa valeur.
