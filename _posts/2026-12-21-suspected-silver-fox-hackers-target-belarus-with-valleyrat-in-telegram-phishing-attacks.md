---
title: 'Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks'
date: 2026-12-21
permalink: /posts/2026/12/21/suspected-silver-fox-hackers-target-belarus-with-valleyrat-in-telegram-phishing-attacks/
tags:
- veille-cyber
- hackernews
---
### Expansion des activités du groupe Silver Fox via ValleyRAT

Le groupe de cyberattaquants chinois « Silver Fox » a étendu ses opérations au Bélarus en utilisant le cheval de Troie d'accès à distance (RAT) **ValleyRAT** (également connu sous le nom de Winos 4.0). L'attaque repose sur une campagne de hameçonnage via Telegram exploitant la popularité massive de cette messagerie dans la région.

#### Points clés
*   **Vecteur d'infection :** L'attaque commence par un message Telegram contenant une archive ZIP avec un raccourci Windows (LNK) malveillant.
*   **Méthode de déploiement :** Une fois exécuté, le fichier LNK lance un script PowerShell obfusqué qui télécharge des composants supplémentaires. La chaîne d'infection utilise la technique du **DLL sideloading** en détournant des binaires légitimes (ex: `chgport.exe` lié à Tonghuashun, `vmtoolsd.exe` lié à VMware).
*   **Persistance :** La persistance est assurée par la modification de clés de registre autorun, permettant l'exécution automatique des binaires malveillants à chaque redémarrage.
*   **Capacités du malware :** ValleyRAT peut collecter des données sensibles, capturer des captures d'écran, exécuter des commandes à distance et supprimer des informations liées aux navigateurs et applications de messagerie.
*   **Adaptabilité :** Le groupe adapte ses vecteurs d'accès initial (Telegram, sites web frauduleux, images ISO) tout en conservant une chaîne de chargement multi-étapes cohérente.

#### Vulnérabilités et techniques exploitées
*   **DLL Sideloading :** Exploitation du comportement de chargement des bibliothèques dynamiques par des applications légitimes signées pour exécuter du code malveillant.
*   **Absence de CVE spécifique :** Cette campagne ne repose pas sur une vulnérabilité logicielle (Zero-day ou Patchée) mais sur l'ingénierie sociale et l'abus de fonctionnalités système légitimes (PowerShell, Autorun, DLL sideloading).

#### Recommandations
*   **Sensibilisation :** Former les utilisateurs à la méfiance vis-à-vis des fichiers reçus via des applications de messagerie, même provenant de contacts connus ou utilisant des thématiques professionnelles (ex: bons de commande).
*   **Filtrage des exécutables :** Restreindre l'exécution de scripts PowerShell via GPO (stratégie de groupe) et bloquer le téléchargement ou l'exécution de fichiers provenant de sources non fiables.
*   **Contrôle des applications (AppLocker) :** Empêcher le chargement de DLL non signées ou provenant de répertoires suspects pour contrer les techniques de sideloading.
*   **Surveillance du registre :** Surveiller les modifications suspectes apportées aux clés de registre `Run` et `RunOnce` pour détecter toute tentative de persistance persistante.

---
[Source](https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html){:target="_blank"}
