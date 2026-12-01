---
title: 'Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution'
date: 2026-12-01
permalink: /posts/2026/12/01/hackers-target-critical-wp-rocket-flaw-allowing-unauthenticated-remote-code-execution/
tags:
- veille-cyber
- hackernews
---
### Exploitation active de la faille critique RCE dans WP Rocket

Des pirates exploitent activement une vulnérabilité critique affectant l'extension de mise en cache WordPress « WP Rocket ». Cette faille permet à des attaquants non authentifiés d'injecter et d'exécuter du code PHP malveillant sur les sites vulnérables, compromettant potentiellement plus de 5,5 millions d'installations.

**Points clés :**
*   **Vulnérabilité :** CVE-2026-125812 (Score CVSS : 9.8).
*   **Cause :** Un défaut de validation des URL dans les fonctionnalités de « LazyLoad » (chargement différé) des images d'arrière-plan CSS et d'hébergement local des polices Google.
*   **Contexte :** L'attaque repose sur l'envoi de rapports contrefaits à l'endpoint AJAX du plugin, forçant le serveur à télécharger et exécuter du code distant.
*   **État actuel :** Des campagnes d'attaques automatisées à grande échelle sont en cours depuis fin novembre 2026.

**Recommandations :**
*   **Mise à jour immédiate :** Passer impérativement à la version **3.24.2** ou supérieure du plugin WP Rocket.
*   **Audit post-compromission :** La mise à jour bloque uniquement les nouvelles tentatives. Il est crucial d'inspecter manuellement les répertoires suivants pour détecter d'éventuels fichiers PHP suspects (`wp-media-*.php`) :
    *   `wp-content/wp-rocket-config/`
    *   `wp-content/uploads/`
    *   `wp-content/`
*   **Surveillance des logs :** Rechercher des requêtes suspectes vers `rocket_beacon` ou des connexions sortantes du serveur vers des domaines inconnus (ex: `nip.io`, `trycloudflare.com`).

---
[Source](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html){:target="_blank"}
