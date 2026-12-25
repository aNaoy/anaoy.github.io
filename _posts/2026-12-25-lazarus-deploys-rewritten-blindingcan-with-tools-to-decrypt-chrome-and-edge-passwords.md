---
title: 'Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords'
date: 2026-12-25
permalink: /posts/2026/12/25/lazarus-deploys-rewritten-blindingcan-with-tools-to-decrypt-chrome-and-edge-passwords/
tags:
- veille-cyber
- hackernews
---
### Évolution du backdoor BLINDINGCAN : Analyse des tactiques du groupe Lazarus

Le groupe Lazarus a modernisé son backdoor **BLINDINGCAN** (alias AIRDRY/ZetaNile). Bien que les commandes opérationnelles soient restées inchangées, le code a été entièrement réécrit pour améliorer l'évasion et la persistance. L'outil est désormais capable de cibler les mécanismes de sécurité des navigateurs Chromium (Chrome, Edge) pour dérober des identifiants.

**Points clés :**
*   **Modernisation technique :** Utilisation du protocole X25519 pour l'échange de clés, chiffrement ChaCha20, compression LZMA et appels système indirects pour contourner les solutions de détection.
*   **Vecteurs d'infection :** Utilisation de techniques de *DLL sideloading* (en déposant des fichiers malveillants dans des dossiers nommés OpenAI, DnsCache ou LINE) pour s'exécuter sous l'apparence de processus légitimes.
*   **Capacité de vol de données :** Intégration de l'outil *ChromElevator* et de plugins dédiés pour contourner l'App-Bound Encryption (ABE) et extraire les clés de chiffrement des navigateurs afin de récupérer cookies et mots de passe.
*   **Persistance :** Installation via le groupe de services Windows `netsvcs` ou en s'enregistrant comme package de sécurité LSA (`lsass.exe`).

**Vulnérabilités exploitées :**
*   Aucune CVE spécifique n'est mentionnée, mais l'attaque repose sur le détournement de fonctionnalités légitimes :
    *   **DLL Sideloading :** Exploitation de la méthode de recherche de bibliothèques dynamiques par les exécutables Windows.
    *   **App-Bound Encryption (ABE) :** Bien que ce soit une mesure de protection, l'usage d'outils tiers (ChromElevator) permet de contourner cette barrière sur les navigateurs basés sur Chromium.

**Recommandations :**
*   **Surveillance des services :** Auditer régulièrement les services Windows nouvellement créés, particulièrement ceux résidant dans le groupe `netsvcs` ou interagissant avec `lsass.exe`.
*   **Contrôle des répertoires :** Surveiller la création de dossiers suspects dans `%LOCALAPPDATA%` (ex: `OpenAI`, `DnsCache`, `LINE`) et l'apparition de DLLs non signées dans ces emplacements.
*   **Protection des endpoints :** Déployer des solutions EDR capables de détecter les appels système indirects et les comportements anormaux de type "Injection de mémoire" ou manipulation de processus.
*   **Hygiène des navigateurs :** Appliquer les mises à jour de sécurité des navigateurs et limiter, dans la mesure du possible, le stockage des mots de passe dans les navigateurs au profit de gestionnaires de mots de passe d'entreprise sécurisés.

---
[Source](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html){:target="_blank"}
