---
title: 'Tracking Silver Fox in Belarus: from messenger phishing to ValleyRAT'
date: 2026-12-15
permalink: /posts/2026/12/15/tracking-silver-fox-in-belarus-from-messenger-phishing-to-valleyrat/
tags:
- veille-cyber
- securelist
---
### Extension des activités du groupe Silver Fox : Incursion en Biélorussie via ValleyRAT

Le groupe cybercriminel Silver Fox a récemment été identifié dans une campagne ciblant la Biélorussie, marquant une expansion géographique notable au-delà de sa zone habituelle (Asie et Russie). L'attaque repose sur une chaîne d'infection multi-étapes utilisant le cheval de Troie d'accès à distance (RAT) **ValleyRAT**.

**Points clés :**
*   **Vecteur d'infection :** Phishing via Telegram utilisant une archive ZIP contenant un fichier LNK malveillant.
*   **Technique de persistance :** Utilisation de fichiers exécutables légitimes (signés) pour réaliser du *DLL sideloading* (notamment via `chgport.exe` et `vmtoolsd.exe`) afin d'injecter des modules malveillants en mémoire.
*   **Mécanisme :** Le processus utilise des scripts PowerShell obfusqués pour télécharger des charges utiles chiffrées (XOR), suivies d'une injection de code par *process hollowing* dans `rundll32.exe`.
*   **Outil :** ValleyRAT, un backdoor complet capable de voler des identifiants, d'exfiltrer des données, d'effectuer des captures d'écran et de supprimer des historiques de messageries (Telegram, QQ, navigateurs).

**Vulnérabilités exploitées :**
*   L'attaque repose sur le **DLL Sideloading** : exploitation de la manière dont les applications légitimes chargent les bibliothèques dynamiques pour détourner l'exécution vers des DLL malveillantes (`LoggerCollector.dll`, `gmodule-2.0.dll`).
*   Aucune CVE spécifique n'est mentionnée, car la technique repose sur un abus de fonctionnalités légitimes (autorun registre et chargement de bibliothèques).

**Recommandations :**
*   **Surveillance des logs :** Surveiller les modifications suspectes des clés de registre d'exécution automatique (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).
*   **Analyse du réseau :** Bloquer ou surveiller les connexions vers les adresses IP identifiées (82.23.246[.]75, 137.220.155[.]23, 134.122.130[.]202, 134.122.128[.]145).
*   **Protection EDR :** Déployer des solutions capables de détecter l'injection de code en mémoire (*process hollowing*) et l'exécution de scripts PowerShell obfusqués.
*   **Hygiène numérique :** Sensibiliser les utilisateurs aux risques des fichiers reçus via messagerie instantanée, même s'ils semblent provenir de contacts connus.
*   **Restriction des accès :** Restreindre l'exécution de binaires non approuvés dans les dossiers `AppData` et limiter les droits d'écriture dans les dossiers système.

---
[Source](https://securelist.com/tr/valleyrat-targets-belarus/122281/){:target="_blank"}
