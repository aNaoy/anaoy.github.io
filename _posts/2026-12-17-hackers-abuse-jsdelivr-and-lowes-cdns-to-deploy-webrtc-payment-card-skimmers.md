---
title: 'Hackers Abuse jsDelivr and Lowes CDNs to Deploy WebRTC Payment Card Skimmers'
date: 2026-12-17
permalink: /posts/2026/12/17/hackers-abuse-jsdelivr-and-lowes-cdns-to-deploy-webrtc-payment-card-skimmers/
tags:
- veille-cyber
- hackernews
---
### Campagne de Web-Skimming via WebRTC : Détournement de CDN et Widgets

Des cybercriminels exploitent les réseaux de diffusion de contenu (CDN) légitimes, tels que **jsDelivr** et les serveurs de **Lowe's**, pour déployer des malwares de type "skimmer" (vol d'informations bancaires). Cette campagne, liée à l'opération **PaperCut**, se distingue par l'utilisation innovante du protocole **WebRTC** pour exfiltrer les données de paiement tout en contournant les mécanismes de sécurité traditionnels.

#### Points clés
*   **Méthode de livraison :** Injection de scripts malveillants masqués sous forme de bibliothèques courantes (Vue, jQuery, Bootstrap) via des CDN ou des widgets tiers (ex: UserWay).
*   **Exfiltration furtive :** Utilisation d'un canal de données WebRTC sur le port UDP 40000, rendant la communication avec le serveur distant plus difficile à détecter que les requêtes HTTP standards.
*   **Contournement des défenses :** Les scripts restent dormants en dehors des pages de paiement ciblées ou utilisent des listes de domaines autorisés pour éviter toute analyse par des outils de scan automatique.
*   **Cibles :** Sites e-commerce, portails de presse (via des processeurs de paiement partagés) et grandes enseignes (Lowe's).
*   **Impact :** Vol massif de numéros de cartes bancaires, dates d'expiration, CVV et données personnelles (noms, adresses, emails).

#### Vulnérabilités exploitées
Il n'existe pas de CVE unique car les attaques reposent sur l'abus de confiance envers les fournisseurs tiers et des failles d'injection :
*   **Compromission de la chaîne d'approvisionnement logicielle :** Modification de fichiers légitimes hébergés sur des CDN.
*   **Défaut de validation des dépendances :** Intégration de scripts tiers (widgets) sans contrôle d'intégrité strict.
*   **Injection de code :** Injection directe dans le HTML ou via le détournement de scripts existants.

#### Recommandations
*   **Mise en œuvre d'une CSP stricte (Content Security Policy) :** Restreindre les sources de scripts autorisées et limiter les capacités de connexion réseau (ex: bloquer les connexions WebRTC non sollicitées).
*   **Intégrité des ressources (SRI) :** Utiliser les hashs SRI pour garantir que les fichiers chargés depuis des CDN n'ont pas été altérés.
*   **Audit des tiers :** Réduire la dépendance aux bibliothèques externes et auditer régulièrement les widgets tiers (accessibilité, chatbots, outils marketing) présents sur les pages de paiement.
*   **Surveillance active :** Mettre en place une surveillance du comportement des pages de paiement en temps réel plutôt que des scans de surface, afin de détecter les scripts malveillants qui ne s'activent qu'au moment du passage en caisse.

---
[Source](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html){:target="_blank"}
