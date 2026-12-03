---
title: 'SSH Bots Are Guessing Passwords for AI Agents Accounts, (Wed, Dec 2nd)'
date: 2026-12-03
permalink: /posts/2026/12/03/ssh-bots-are-guessing-passwords-for-ai-agents-accounts-wed-dec-2nd/
tags:
- veille-cyber
- sans-isc
---
### La prolifération des CAPTCHA et les risques d'automatisation

L'article souligne une tendance croissante à l'utilisation massive de systèmes CAPTCHA pour protéger les ressources web contre les bots. Toutefois, cette multiplication des tests de vérification humaine crée une friction importante pour les utilisateurs légitimes tout en devenant une cible privilégiée pour les attaquants.

**Points clés :**
*   **Contournement des protections :** Les services de résolution de CAPTCHA par des humains (fermes de clics) ou par l'IA permettent désormais de déjouer facilement ces dispositifs.
*   **Risque pour l'expérience utilisateur :** L'usage abusif de ces outils dégrade la navigation et peut entraîner un abandon des services par les utilisateurs.
*   **Fausse impression de sécurité :** Le CAPTCHA ne constitue pas une barrière robuste contre les menaces modernes, car il ne traite que l'interaction immédiate et non la réputation ou le comportement global du visiteur.

**Vulnérabilités :**
*   Bien que l'article ne mentionne pas de CVE spécifique, il met en exergue une **vulnérabilité conceptuelle** dans les systèmes d'authentification basés sur la simple vérification "humaine". Les attaquants exploitent les API des services de résolution pour automatiser le passage de ces tests (ex: abus des services tiers de type 2Captcha ou similaire).

**Recommandations :**
*   **Adopter une approche multicouche :** Ne pas se reposer uniquement sur les CAPTCHA. Utiliser des outils d'analyse de comportement, des empreintes digitales de navigateur (fingerprinting) et des systèmes de réputation IP.
*   **Privilégier le "Zéro Friction" :** Mettre en œuvre des solutions de gestion des bots plus transparentes (comme les systèmes de détection côté serveur ou les défis invisibles) qui n'interrompent pas l'expérience utilisateur.
*   **Surveillance active :** Surveiller les pics de trafic anormaux derrière les formulaires protégés, signe probable d'un contournement réussi des CAPTCHA par des scripts automatisés.

---
[Source](https://isc.sans.edu/diary/rss/33570){:target="_blank"}
