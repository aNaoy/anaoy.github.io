---
title: 'Critical CODESYS Flaw Lets Hackers Take Over Industrial Controllers Without a Password'
date: 2026-12-03
permalink: /posts/2026/12/03/critical-codesys-flaw-lets-hackers-take-over-industrial-controllers-without-a-password/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans CODESYS : Risque de prise de contrôle à distance des automates

Une faille critique identifiée dans les composants logiciels de CODESYS permet à un attaquant distant d'exécuter du code arbitraire sur des automates programmables industriels (API) sans authentification. Cette vulnérabilité, issue du projet de recherche « PLC2SHELL », expose une large gamme d'équipements industriels utilisés mondialement.

**Points clés :**
*   **Impact massif :** La faille affecte divers contrôleurs (Beckhoff, WAGO, Raspberry Pi, Schneider Electric, etc.) utilisant le runtime CODESYS.
*   **Gravité :** Le score CVSS est de 9.8, qualifiant la vulnérabilité de critique.
*   **Accessibilité :** L'attaque ne nécessite aucune action utilisateur ni mot de passe, uniquement un accès réseau aux services en ligne de l'automate.
*   **Disponibilité :** Des correctifs sont déjà disponibles pour une partie des produits, tandis que d'autres, notamment les versions Linux, seront mis à jour courant décembre 2026.

**Vulnérabilité principale :**
*   **CVE-2026-127148 :** Une écriture hors limites (out-of-bounds write) dans les composants de traitement du trafic des services en ligne.

**Recommandations :**
*   **Mise à jour :** Installer les versions corrigées dès leur disponibilité (v3.5.22.50 pour le premier groupe, v4.24.0.0 pour les systèmes Linux).
*   **Segmentation réseau :** Restreindre strictement l'accès aux services en ligne via des pare-feu et isoler les contrôleurs au sein de segments réseau protégés.
*   **Accès distant sécurisé :** Utiliser exclusivement des VPN avec authentification forte pour les accès distants.
*   **Isolation :** Ne jamais exposer les runtimes CODESYS à des réseaux non fiables ou directement à Internet.
*   **Gestion du cycle de vie :** Étant donné que les runtimes sont intégrés au firmware des fabricants, surveiller les alertes de sécurité spécifiques aux constructeurs de vos automates.

---
[Source](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html){:target="_blank"}
