---
title: 'Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses'
date: 2026-12-15
permalink: /posts/2026/12/15/apple-ios-273-brings-back-icloud-private-relay-bug-exposing-real-ip-addresses/
tags:
- veille-cyber
- hackernews
---
### Régression de sécurité : Fuite d'adresses IP sur iOS 27.3 via iCloud Private Relay

La mise à jour iOS 27.3 a introduit une régression logicielle réactivant une vulnérabilité précédemment corrigée dans iCloud Private Relay. Ce bug permet à des sites web de contourner la protection de confidentialité et d'exposer l'adresse IP réelle de l'utilisateur via le protocole WebTransport.

**Points clés :**
*   **Nature du problème :** Une erreur de gestion dans WebKit provoque le contournement des configurations de proxy, annulant ainsi l'anonymisation offerte par iCloud Private Relay.
*   **Cause probable :** Des modifications apportées à WebTransport dans cette version n'auraient pas intégré les correctifs de sécurité appliqués lors des versions précédentes (iOS 26.6.1).
*   **Fonctionnement :** Le bug exploite WebTransport pour forcer une connexion directe, révélant l'adresse IP de l'appareil aux serveurs distants.

**Vulnérabilité identifiée :**
*   **CVE-2026-65352 :** Vulnérabilité de divulgation d'informations dans WebKit (Score CVSS : 4.3). Bien que techniquement résolue en septembre 2026, elle est réapparue sous une forme régressée dans la version 27.3.

**Recommandations :**
*   **Atténuation immédiate :** Activer le **Mode Isolement (Lockdown Mode)** sur les appareils concernés. Cette mesure désactive WebTransport, neutralisant ainsi la faille.
*   **Attente de correctif :** Surveiller les prochaines mises à jour correctives d'Apple, le constructeur n'ayant pas encore publié de patch officiel pour cette nouvelle itération du bug.

---
[Source](https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html){:target="_blank"}
