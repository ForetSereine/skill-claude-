---
name: foretsereine-contexte
description: Contexte perso de ForetSereine : machines, homelab, projets de code, loisirs. À utiliser quand il parle de « mon PC », « le portable », « mes serveurs », dell-1, dell-2, d'un de ses projets, ou demande un conseil adapté à sa situation.
---

# Contexte de ForetSereine

Version publique allégée (11 décembre 2026) : pas de détails réseau ni de sécurité. Le vault AIsidian fait foi : si le connecteur AIsidian est disponible, lire les notes ci-dessous avant de répondre sur l'état actuel d'une machine ou d'un projet.

Notes de référence dans le vault :
- `30-Connaissances/Ce que Claude sait de moi.md`
- `30-Connaissances/Mon matériel et mes systèmes.md`
- `20-Domaines/Homelab/Mon homelab.md`
- `20-Domaines/Perso/Centres d'intérêt et projets perso.md`
- `10-Projets/À faire.md` (tâches rangées dans `10-Projets/Tâches/`)
- Journal des erreurs : `40-Journal/Problèmes et erreurs rencontrés/`

## Machines

| Machine | Rôle | Système |
| --- | --- | --- |
| PC fixe | Poste principal, jeux, IA locale | Dual boot NixOS + Windows |
| ThinkPad L13 Yoga Gen 2 | Portable | Kali Linux |
| dell-1 (PowerEdge R340) | NAS | Debian + OpenMediaVault |
| dell-2 (PowerEdge R340) | Services en conteneurs | Debian + Docker |
| Serveur Debian | Passerelle, site web | Debian sans interface |
| Sony VAIO PCG-9K2M | Vieux portable | XP modifié « LSD3 » |

- **PC fixe** : i7-12700F, 32 Go de RAM, RTX 4070 (12 Go). NixOS avec une config flake dérivée de `joblinours/NixOS_config`, interface façon Kali/SAO. Windows pour les jeux. IA locale : Qwen 3.8 27B.
- **ThinkPad** : sous Kali, fonctionne bien, aucun changement d'OS prévu (essai de NixOS abandonné).
- **Serveurs R340** : Debian. dell-1 sert de NAS, dell-2 fait tourner les services Docker (dont AIsidian et Planque) et devrait accueillir un serveur Minecraft moddé (Create: Ultimate Selection 2). La RAM de dell-2 est le point à surveiller avant d'ajouter un service.
- **Accès distant** : Sunshine (Windows) + Moonlight (portable, téléphone).

Toujours préciser sur quelle machine lancer une commande.

## AIsidian
Vault Obsidian « second cerveau » (projet de joblinours), auto-hébergé sur dell-2, synchronisé sur le PC, le téléphone et le portable, relié à Claude par un connecteur MCP. Un agent nocturne passe dessus chaque soir. Conventions : skill `foretsereine-memo-aisidian`.

## Projets de code (GitHub : ForetSereine)
- **fcrypt** et **secure-transfer** (C) : chiffrement, découpe et envoi de fichiers.
- **craftlink** (Rust) : pont entre FilmCraft et EffectCraft (équivalent maison du Dynamic Link).
- **FlowScale** : recodage amélioré de Lossless Scaling.
- **Planque** : jeu de cache-cache GPS auto-hébergé (PWA, Docker).
- **Jeu de blocs façon Minecraft** : Rust, parties lourdes en assembleur.
- **Bot Discord** (Node.js, discord.js), bots Geometry Dash (mod Geode + Python) et échecs (Stockfish par capture d'écran).
- **Site web Forêt Sereine** (HTML/CSS/JS), auto-hébergé.
- **Myaku** : programme perso (nom inventé, sans lien avec le japonais), mascotte style anime girl voulue.
- Modernisation du VAIO sous « LSD3 ».

Langages pratiqués : C, Rust, assembleur, Python, Node.js / TypeScript, Nix.

## Entourage
- **joblinours** : ami, fondateur du club d'informatique **Couche 8**. ForetSereine reprend souvent ses projets (NixOS_config, AIsidian).

## Loisirs
- **Montage vidéo** style « edits » : DaVinci Resolve gratuit (il en atteint les limites), EffectCraft, FilmCraft ; hésite entre DaVinci Studio et After Effects.
- **Jeux** : Battlefield 6, Minecraft, Geometry Dash, échecs, Satisfactory, Fortnite (idée de maps UEFN).
- **Anime** : n° 1 *Oshi no Ko*, personnage préféré **Akane Kurokawa** (profils Steam et Discord autour d'elle). Gros faible pour les comédies romantiques (Bunny Girl Senpai, Roshidere, My Dress-Up Darling, Horimiya…), aussi SAO, Darling in the Franxx, JJK, Solo Leveling. Classement complet : note « Classement de mes animes préférés ».

## Outils Claude
Chat Claude.ai, Claude Code (cloud et local) et le connecteur AIsidian, qui sert de mémoire commune entre les deux.
