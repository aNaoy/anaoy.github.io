---
title: 'New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data'
date: 2026-12-16
permalink: /posts/2026/12/16/new-randreaper-uefi-wiper-targets-israeli-defense-linked-firm-to-destroy-disk-data/
tags:
- veille-cyber
- hackernews
---
### RandReaper : Une nouvelle menace destructrice ciblant le secteur de la défense

Un groupe affilié à l'Iran, surnommé « Rusty Boots », a été identifié lors d'une cyberattaque visant une entreprise israélienne liée à l'industrie de la défense. L'opération repose sur l'utilisation de **RandReaper**, un logiciel malveillant (wiper) conçu pour corrompre les données des disques durs et rendre les systèmes inopérants.

**Points clés :**
*   **Fonctionnement :** Le wiper utilise l'instruction processeur `RDRAND` pour écraser les données des disques avec des valeurs aléatoires.
*   **Ciblage :** L'attaque touche aussi bien les systèmes UEFI que les systèmes hérités (BIOS). Sur les machines BIOS, il écrase le secteur de démarrage (MBR) pour afficher un message de sabotage.
*   **Motivation :** Les messages laissés en hébreu sur les systèmes compromis suggèrent une motivation idéologique plutôt qu'un simple objectif de sabotage technique.
*   **Sophistication :** Malgré l'utilisation d'un composant UEFI, les chercheurs d'ESET qualifient l'opération de peu sophistiquée en raison de défauts d'implémentation et d'un manque de tests de la part des attaquants.

**Vulnérabilités :**
*   **Contournement de sécurité :** Le logiciel n'étant pas signé numériquement, il ne peut pas s'exécuter sur des systèmes où le **UEFI Secure Boot** est correctement activé. Aucune faille spécifique (CVE) n'a été exploitée pour contourner cette protection ; l'attaque repose sur une mauvaise configuration ou une désactivation de Secure Boot sur les postes cibles.

**Recommandations :**
*   **Activer le Secure Boot :** S'assurer que le démarrage sécurisé (UEFI Secure Boot) est activé sur tous les postes de travail Windows 10/11 pour empêcher l'exécution de binaires non signés au niveau du firmware.
*   **Gestion des accès :** Appliquer le principe du moindre privilège pour limiter la capacité d'un attaquant à déployer des installeurs malveillants sur les systèmes critiques.
*   **Sauvegardes :** Maintenir des sauvegardes hors ligne et immuables des données critiques, ces types de wipers étant destinés à rendre la récupération des données impossible.

---
[Source](https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html){:target="_blank"}
