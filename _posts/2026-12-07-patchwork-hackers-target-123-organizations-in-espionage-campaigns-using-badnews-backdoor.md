---
title: 'Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor'
date: 2026-12-07
permalink: /posts/2026/12/07/patchwork-hackers-target-123-organizations-in-espionage-campaigns-using-badnews-backdoor/
tags:
- veille-cyber
- hackernews
---
### Espionnage cybernétique : La campagne du groupe Patchwork contre 123 organisations

Le groupe de menace persistante avancée (APT) **Patchwork** mène des campagnes d'espionnage ciblées visant principalement des entités gouvernementales, des télécommunications et des fournisseurs d'accès internet, majoritairement au Pakistan, mais aussi en Chine et au Sri Lanka. Les attaquants exploitent des boîtes mail compromises et des documents internes authentiques pour crédibiliser leurs campagnes de spear-phishing.

#### Points clés
*   **Mode opératoire :** Utilisation d'archives RAR protégées par mot de passe contenant des fichiers `.lnk` malveillants. L'exécution lance des scripts PowerShell obfusqués qui déploient des documents leurres et un malware.
*   **Persistance :** Création de tâches planifiées usurpant l'identité de services légitimes (Google Update, Microsoft Edge Update) pour assurer le chargement automatique du payload.
*   **Infrastructures :** Les attaquants utilisent le *DLL sideloading* pour exécuter le backdoor **BADNEWS**, outil historique du groupe depuis 2015.
*   **Exfiltration :** Le backdoor permet l'exécution de commandes, la capture d'écran, l'enregistrement de frappes clavier (*keylogging*) et le transfert de fichiers.

#### Vulnérabilités et vecteurs d'attaque
*   **Abus de services légitimes :** Utilisation de protocoles et outils comme Cisco Smart Install, WebDAV, ou des frameworks de test (Pester) pour contourner les défenses.
*   **Attaques sur les applications :** Tentatives d'exploitation sur Roundcube, Zimbra, GeoServer, WordPress et des applications ASP.NET.
*   **Credential Stuffing :** Usage intensif de listes de mots de passe pour des attaques par force brute contre des services webmail et des interfaces d'administration.
*   **CVE :** Bien qu'aucune CVE spécifique ne soit mentionnée, l'usage de l'outil de privilège **GodPotato** est noté dans leurs répertoires de travail, ciblant des failles d'élévation de privilèges locales sous Windows.

#### Recommandations
*   **Sécurisation des accès :** Implémenter une authentification multifacteur (MFA) rigoureuse sur tous les services de messagerie et portails d'administration distants.
*   **Filtrage des courriels :** Renforcer la détection des pièces jointes suspectes (fichiers LNK, archives protégées par mot de passe provenant de sources inconnues).
*   **Audit des tâches planifiées :** Surveiller et auditer régulièrement les tâches planifiées sur les postes de travail pour identifier des noms de processus suspicieux se faisant passer pour des mises à jour système.
*   **Gestion des vulnérabilités :** Mettre à jour prioritairement les applications exposées (Zimbra, Roundcube, GeoServer) et supprimer les fonctionnalités obsolètes ou vulnérables comme Cisco Smart Install.

---
[Source](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html){:target="_blank"}
