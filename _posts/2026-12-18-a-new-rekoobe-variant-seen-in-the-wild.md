---
title: 'A new Rekoobe variant seen in the wild'
date: 2026-12-18
permalink: /posts/2026/12/18/a-new-rekoobe-variant-seen-in-the-wild/
tags:
- veille-cyber
- securelist
---
### Analyse d'une nouvelle variante du backdoor Linux Rekoobe

Une nouvelle variante du malware **Rekoobe**, basé sur le backdoor open-source *Tiny SHell*, a été identifiée sur des systèmes Linux. Ce malware agit comme un backdoor offrant un accès shell à distance, ainsi que des capacités de transfert de fichiers et de pivotement réseau. Bien qu'il ne repose sur aucune CVE spécifique, il utilise des techniques avancées pour échapper à la détection et maintenir sa discrétion.

#### Points clés
*   **Fonctionnement :** Le malware se présente sous forme d'un binaire ELF 64 bits sans table de sections (pour entraver l'analyse statique). Il utilise un système de configuration XOR-encodé (clé `0xAA`) et attend une connexion entrante sur un port spécifique.
*   **Persistance et furtivité :** Il effectue du *process masquerading* (usurpation d'arguments de ligne de commande), désactive les *core dumps* pour éviter l'analyse forensique, et tente de modifier son contexte SELinux pour s'exécuter dans un domaine non restreint.
*   **Communication :** Le trafic est chiffré (AES-128 et HMAC-SHA1). Un mécanisme de *handshake* empêche toute détection par simple scan de port : le serveur ne répond que si le client présente un secret valide dès le premier paquet.
*   **Capacités :** Exécution de commandes shell, transfert de fichiers, capture de paquets réseau (via `AF_PACKET`) et relais de trafic.

#### Vulnérabilités exploitées
*   **CVE :** Aucune. Le malware exploite des fonctionnalités légitimes du système d'exploitation et des mécanismes de configuration pour s'implanter.

#### Recommandations de défense
*   **Détection mémoire :** Utiliser des règles YARA (fournies par Kaspersky) pour scanner les processus en cours d'exécution en mémoire, car le malware ne laisse pas nécessairement de traces persistantes visibles sur le disque.
*   **Analyse forensique :** Inspecter les répertoires de persistance classiques tels que `/etc/crontab`, les fichiers unitaires `systemd` et les scripts `init.d` pour identifier toute modification.
*   **Réponse à incident :** 
    *   Sauvegarder le binaire (`/proc/<PID>/exe`) avant toute intervention.
    *   Terminer le processus malveillant avec `kill -9`.
    *   Vérifier les connexions réseau sortantes inhabituelles et les fichiers temporaires créés dans `/usr/share/`.
*   **Outil d'investigation :** Utiliser des scripts Python pour extraire les configurations chiffrées (XOR `0xAA`) des binaires suspects afin d'identifier les ports et adresses C2 utilisés par l'attaquant.

---
[Source](https://securelist.com/new-rekoobe-variant-linux-backdoor/122374/){:target="_blank"}
