---
name: foretsereine-contexte
description: Contexte perso de ForetSereine : machines, homelab, projets de code, loisirs. À utiliser quand il parle de « mon PC », « le portable », « mes serveurs », dell-1, dell-2, d'un de ses projets, ou demande un conseil adapté à sa situation.
---

# Contexte de ForetSereine (version publique, au 13 décembre 2026)

Le vault AIsidian fait foi. Pour l'état actuel d'une machine ou d'un projet : `search`, puis lire seulement la note utile (`Mon matériel et mes systèmes`, `Mon homelab`, `Ce que Claude sait de moi`, `Centres d'intérêt et projets perso`). Projets dans `10-Projets/` (Code, NixOS, Minecraft, Gros projets) ; Claude dans `20-Domaines/IA et Claude/` ; tâches dans `10-Projets/Tâches/`.

## Machines
| Machine | Rôle | Système |
| --- | --- | --- |
| PC fixe | Poste principal, jeux, IA locale, Claude Desktop | Dual boot NixOS + Windows |
| ThinkPad L13 Yoga Gen 2 | Portable | Kali (Secure Boot) |
| dell-1 (PowerEdge R340) | NAS, RAID 5 | Debian 13 + OpenMediaVault |
| dell-2 (PowerEdge R340) | Services Docker (dont AIsidian) | Debian 13 |
| Passerelle | Wake-on-LAN, site web | Debian sans interface |
| Sony VAIO | Vieux portable à moderniser | XP modifié « LSD3 » |

- **PC fixe** : i7-12700F, 32 Go, RTX 4070 12 Go. NixOS : config flake dérivée de joblinours/NixOS_config, interface façon Kali/SAO. Windows : jeux, streaming Sunshine, Claude Desktop (version Microsoft Store : sa config MCP n'est pas au chemin habituel, tuer l'app avant de l'éditer), horloge en UTC à cause du dual boot. IA locale : Qwen.
- **Serveurs** : éteints la nuit, réveil par Wake-on-LAN. Au rallumage, attendre la fin du démarrage avant de conclure à une panne. Tailscale entre les appareils, pas de nom de domaine.
- **AIsidian** : vault Obsidian auto-hébergé (MCP pour Claude, LiveSync, sauvegardes Restic vers le NAS), agent nocturne. Conventions : skill `foretsereine-memo-aisidian`.
- **foret-homelab** (son MCP, dépôt `ForetSereine/foret-homelab`) : lancé par Claude Desktop sur le PC. `etat_homelab` donne tout le tableau de bord en un appel ; actions sûres (Wake-on-LAN, redémarrage de conteneurs autorisés, sauvegarde). L'utiliser plutôt que de faire taper des commandes.

## Projets (GitHub ForetSereine)
fcrypt et secure-transfer (C), craftlink (Rust, pont FilmCraft/EffectCraft), FlowScale (Lossless Scaling), Planque (cache-cache GPS), jeu de blocs (Rust + assembleur, textures maison), Myaku (programme perso, mascotte anime), bots (Discord, Geometry Dash, échecs), site Forêt Sereine, modpack Minecraft PvP + resource pack, foret-homelab. Gros projets (skill `foretsereine-projets`) : Linux From Scratch (VM VMware), map d'horreur Fortnite dans UEFN.
Langages : C, C++, Rust, Python, Nix, Bash, COBOL, Verse, PHP, HTML, assembleur x86/ARM, Node.js.

## Entourage et loisirs
- **joblinours** : ami, fondateur du club d'informatique Couche 8 dont ForetSereine est membre ; auteur de NixOS_config et AIsidian.
- Montage « edits » (DaVinci gratuit, EffectCraft, FilmCraft). Jeux : Battlefield 6, Minecraft, Geometry Dash, échecs, Satisfactory, Fortnite. Anime : *Oshi no Ko* n° 1.

## Outils Claude
Claude Desktop, Claude Code, connecteur AIsidian. MCP locaux : Craft Anything, foret-homelab. Skills : `foretsereine-parler`, `foretsereine-contexte`, `foretsereine-memo-aisidian`, `foretsereine-projets`, `foretsereine-depannage`, `foretsereine-atelier`.
