---
title: 'Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign'
date: 2026-12-09
permalink: /posts/2026/12/09/russia-linked-caspian-raven-hackers-target-36-entities-in-cyber-espionage-campaign/
tags:
- veille-cyber
- hackernews
---
### Espionnage cybernétique : La campagne « Caspian Raven »

Le groupe de hackers **Caspian Raven**, soupçonné d'être aligné sur les intérêts de l'État russe, mène une campagne d'espionnage active depuis octobre 2026. Ciblant 36 entités dans les secteurs de l'énergie, de la défense, du gouvernement et de l'aviation (principalement en Asie centrale et dans le Caucase), le groupe cherche à exfiltrer des données sensibles à partir de messageries Microsoft Exchange.

**Points clés :**
*   **Tactiques :** Utilisation intensive de *password spraying* (pulvérisation de mots de passe) contre les services de messagerie (OWA) et les pare-feu Fortinet/SSL-VPN.
*   **Persistance :** Utilisation de macros VBA malveillantes dans des documents Word, qui s'installent dans le dossier de démarrage pour une exécution persistante.
*   **Outils légitimes détournés :** Emploi de tunnels SSH inversés, de Cloudflare Tunnel (`cloudflared`), de l'outil Plink et du framework open-source *Omnispray* pour l'énumération d'utilisateurs.
*   **Exfiltration :** Utilisation de *EWS Mailbox Downloader* pour extraire en masse le contenu des boîtes mail.
*   **Dissimulation :** Routage des connexions via plusieurs VPS et utilisation du réseau Starlink pour masquer l'origine géographique réelle des opérateurs.

**Vulnérabilités exploitées :**
*   **Microsoft Office :** Utilisation de macros VBA non sécurisées (demande d'activation du contenu).
*   **Appareils exposés :** Faiblesses sur les pare-feu Fortinet et les passerelles SSL-VPN.
*   **Services SMB :** Analyse des réseaux internes via SMB pour le mouvement latéral.
*   **Note :** L'article mentionne le sondage de caméras IP en Ukraine à la recherche de vulnérabilités d'authentification, sans citer de CVE spécifique.

**Recommandations :**
*   **Authentification :** Implémenter systématiquement l'authentification multifacteur (MFA) sur tous les accès distants, incluant OWA et VPN.
*   **Macros :** Bloquer les macros VBA provenant d'Internet via les stratégies de groupe (GPO) Microsoft 365.
*   **Gestion des accès :** Restreindre l'exposition des passerelles VPN et des interfaces de gestion (OWA) sur l'Internet public.
*   **Surveillance :** Auditer les logs de connexion pour détecter des schémas de *password spraying* et surveiller l'installation de nouveaux modèles (templates) dans les répertoires de démarrage de la suite Office.

---
[Source](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html){:target="_blank"}
