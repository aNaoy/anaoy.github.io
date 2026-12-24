---
title: 'Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals'
date: 2026-12-24
permalink: /posts/2026/12/24/hackers-plant-card-skimming-loaders-on-300-payment-pages-including-tax-and-social-security-portals/
tags:
- veille-cyber
- hackernews
---
### Campagne massive de vol de données bancaires via WebRTC

Une opération de cybercriminalité à grande échelle, impliquant au moins deux groupes distincts (« PartyLine » et « QuickFetch »), a compromis plus de 300 portails de paiement légitimes. Les attaquants injectent des scripts malveillants dans des bibliothèques tierces ou des widgets de confiance (tels que des outils d'accessibilité ou des frameworks populaires) pour dérober les informations de carte bancaire des utilisateurs au moment du paiement.

**Points clés :**
*   **Technique sophistiquée :** Le vol est réalisé via une connexion **WebRTC**, permettant de contourner les politiques de sécurité classiques (CSP) et les outils d'inspection réseau, car les données ne transitent pas par des requêtes HTTP standards mais par un flux UDP.
*   **Vecteurs d'attaque :** Les attaquants ciblent la chaîne d'approvisionnement logicielle (« supply chain ») en injectant une ligne de code malveillante dans des dépendances tierces (jQuery, Vue, Bootstrap, widgets de services tiers).
*   **Cibles :** Une large variété de sites, incluant des portails gouvernementaux (taxes, sécurité sociale), des services publics (amendes), des plateformes de billetterie et de nombreux sites e-commerce.
*   **Discrétion :** Le script malveillant attend que l'utilisateur soit sur la page de paiement pour s'exécuter. Il peut masquer les champs de saisie réels par des superpositions frauduleuses.

**Vulnérabilités :**
*   **Dépendances tierces vulnérables :** La confiance aveugle accordée aux scripts externes (CDN, widgets, bibliothèques JS) permet l'injection de code malveillant qui hérite des privilèges de la page légitime.
*   **Absence de contrôle sur le WebRTC :** Les navigateurs permettent par défaut l'ouverture de connexions WebRTC, une fonctionnalité rarement nécessaire sur une page de paiement, offrant aux attaquants un tunnel de communication bidirectionnel invisible pour les outils de surveillance traditionnels.
*   *Note : Aucune CVE spécifique n'est associée, car il s'agit d'une exploitation de confiance de la chaîne d'approvisionnement et d'un usage détourné de fonctionnalités légitimes du navigateur.*

**Recommandations :**
*   **Surveillance du WebRTC :** Interdire ou surveiller strictement l'ouverture de connexions WebRTC sur les pages de paiement. Toute initialisation de ce type doit être traitée comme un incident de sécurité critique.
*   **Durcissement de la CSP (Content Security Policy) :** Restreindre les domaines autorisés à charger des scripts et désactiver strictement l'exécution de code dynamique.
*   **Gestion des dépendances :** Auditer et "épingler" (pinning) les versions des bibliothèques tierces utilisées. Éviter de charger des scripts depuis des CDN non contrôlés sans intégrité de sous-ressource (SRI).
*   **Audit de sécurité :** Rechercher des injections de scripts, notamment des balises `<iframe>` ou des modifications suspectes dans les fichiers JS hébergés ou tiers, et surveiller l'activité réseau inhabituelle sur les ports UDP.

---
[Source](https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html){:target="_blank"}
