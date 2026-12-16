---
title: 'New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection'
date: 2026-12-16
permalink: /posts/2026/12/16/new-pendlock-rust-backdoor-runs-only-on-attacker-approved-computers-to-evade-detection/
tags:
- veille-cyber
- hackernews
---
### Pendlock : Un nouveau backdoor en Rust à haute sécurité d'évasion

Pendlock est un backdoor sophistiqué développé en Rust, utilisé par le groupe de menace "AuditTeam" (anciennement associé au malware OpsAgent). Ce logiciel malveillant se distingue par son mécanisme d'activation conditionnelle ultra-ciblé, conçu pour échapper aux analyses automatisées et aux environnements de sandboxing.

**Points clés :**
*   **Approche par "gate d'approbation" :** Le malware n'exécute sa charge utile principale que si le serveur de commande et contrôle (C2) valide explicitement la machine hôte.
*   **Keying environnemental :** Le payload est chiffré avec une clé unique liée au nom de la machine et au domaine Active Directory de la victime. Si le fichier est déplacé sur un autre poste, il devient inopérant.
*   **Déploiement furtif :** Le backdoor est chargé de manière réflexive en mémoire (via un processus `msiexec.exe` suspendu), ne laissant aucune trace sur le disque. Il neutralise également les fonctionnalités d'Event Tracing for Windows (ETW).
*   **Origine suspectée :** Les attaquants exploitent potentiellement des vulnérabilités dans le logiciel de sauvegarde **AhsayCBS** pour s'introduire sur le réseau.
*   **Capacités :** Supporte plus de 40 commandes (keylogging, capture d'écran, injection de code, exécution mémoire, mouvement latéral via P2P).

**Vulnérabilités associées :**
*   **CVE-2026-105133 et CVE-2026-105134 :** Exploités en chaîne dans le logiciel AhsayCBS pour contourner l'authentification et exécuter des commandes à distance.

**Recommandations :**
*   **Mise à jour critique :** Appliquer immédiatement les correctifs pour les produits AhsayCBS afin d'éliminer le vecteur d'infection identifié.
*   **Surveillance réseau :** Surveiller les communications vers des sous-domaines Amazon CloudFront, souvent utilisés pour le C2.
*   **Sécurité EDR/XDR :** Renforcer la détection comportementale sur le sideloading de DLL et les processus suspects lancés en mode suspendu (notamment `msiexec.exe`).
*   **Segmentation :** Limiter les privilèges des services de sauvegarde et restreindre leur accès réseau, car ils constituent des cibles privilégiées pour les mouvements latéraux.

---
[Source](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html){:target="_blank"}
