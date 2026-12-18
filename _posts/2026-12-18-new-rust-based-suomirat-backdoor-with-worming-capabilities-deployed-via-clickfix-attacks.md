---
title: 'New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks'
date: 2026-12-18
permalink: /posts/2026/12/18/new-rust-based-suomirat-backdoor-with-worming-capabilities-deployed-via-clickfix-attacks/
tags:
- veille-cyber
- hackernews
---
### Menace SUOMIRAT : Analyse d'un nouveau backdoor Rust diffusé via ClickFix

Le groupe de cybercriminels **REF1732** déploie une nouvelle porte dérobée (backdoor) baptisée **SUOMIRAT**. Ce malware est diffusé via des attaques de type « ClickFix » sur des sites WordPress compromis, en utilisant le système de distribution de trafic (TDS) **KongTuke**.

#### Points clés
*   **Architecture :** Le malware est écrit en Rust et distribué sous forme de DLL chargée latéralement par un binaire légitime signé (Embarcadero).
*   **Fonctionnalités avancées :** Il inclut un framework de persistance, un module de surveillance Node.js et une capacité de propagation « ver » (worming) permettant une exploration réseau, l'énumération SMB et l'infection de scripts locaux.
*   **Contrôle :** Il utilise des variables d'environnement pour définir ses rôles (agent, navigateur headless ou watchdog de processus) et une génération d'algorithme de domaine (DGA) pour le C2.
*   **Propagation :** Le vecteur initial repose sur la compromission de sites WordPress via des plugins malveillants injectés par des attaques de type chaîne d'approvisionnement.

#### Vulnérabilités et vecteurs d'attaque
L'article ne mentionne pas de CVE spécifique, mais met en évidence des méthodes d'exploitation critiques :
*   **Sideloading de DLL :** Abus de confiance envers des binaires légitimes signés pour exécuter du code malveillant.
*   **Attaques « ClickFix » :** Ingénierie sociale incitant les utilisateurs à copier-coller des commandes malveillantes dans leur terminal.
*   **Compromission de la chaîne d'approvisionnement WordPress :** Injection de scripts JavaScript malveillants via des widgets tiers et exploitation des privilèges des administrateurs WordPress pour installer des plugins illégitimes.

#### Recommandations
*   **Sécurisation des sites WordPress :** Auditer régulièrement les plugins, restreindre les droits des administrateurs et surveiller l'intégrité des fichiers JavaScript chargés sur le site.
*   **Endpoint Detection and Response (EDR) :** Surveiller les processus suspects utilisant le *DLL sideloading* à partir de répertoires non standard et détecter l'exécution de commandes suspectes typiques des attaques « ClickFix » (utilisation de `curl` pour récupérer des payloads).
*   **Filtrage réseau :** Bloquer les communications vers les domaines générés par des algorithmes (DGA) connus et limiter les mouvements latéraux au sein du réseau (désactivation du protocole SMB inutile, segmentation).
*   **Sensibilisation :** Éduquer les utilisateurs finaux contre les techniques de type « copier-coller » de commandes provenant de sources web non vérifiées.

---
[Source](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html){:target="_blank"}
