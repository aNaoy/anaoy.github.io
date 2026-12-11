---
title: 'Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud'
date: 2026-12-11
permalink: /posts/2026/12/11/hackers-use-malicious-chrome-extension-to-hijack-bank-transfers-and-hide-payment-fraud/
tags:
- veille-cyber
- hackernews
---
### Menace bancaire : Le kit WalletLink détourne les virements via Chrome

Une campagne de cybercriminalité utilisant l'extension malveillante **WalletLink** cible les clients de 14 banques en Italie et en Allemagne. Ce malware agit en mode *man-in-the-browser* pour intercepter, modifier ou détourner les virements bancaires en temps réel, tout en masquant les preuves de la fraude à l'utilisateur.

**Points clés :**
*   **Mode opératoire :** L'extension injecte des scripts spécifiques à chaque banque pour modifier le destinataire ou le montant d'une transaction initiée par la victime.
*   **Contournement de sécurité :** Le kit intercepte les codes de double authentification (MFA) via des superpositions d'écrans factices ou permet à un opérateur distant de prendre le contrôle de la session.
*   **Installation furtive :** Le malware n'utilise pas le Chrome Web Store. Il abuse des politiques de gestion d'entreprise de Chrome pour s'installer automatiquement via des scripts dissimulés dans des fausses factures envoyées par email.
*   **Persistance :** L'attaque installe également un programme compagnon sur Windows, offrant aux pirates un accès complet à la machine de la victime.

**Vulnérabilités :**
L'attaque exploite une faille conceptuelle dans la gestion des politiques d'entreprise de Chrome, permettant d'installer des extensions sans interaction explicite ou validation du store officiel. Aucune CVE spécifique n'est associée, car il s'agit d'un détournement de fonctionnalités légitimes de déploiement logiciel.

**Recommandations :**
*   **Pour les utilisateurs :**
    *   Vérifier la présence d'extensions suspectes (nommées souvent "Cloud" suivi d'une chaîne aléatoire) dans `chrome://extensions` et `chrome://serviceworker-internals/`.
    *   Afficher les extensions de fichiers dans Windows pour identifier les scripts `.js` ou `.exe` déguisés en PDF.
    *   En cas d'infection : réinitialiser entièrement la machine et modifier les mots de passe bancaires depuis un appareil sain (la simple suppression de l'extension est insuffisante).
*   **Pour les institutions financières :**
    *   Confirmer les détails des transactions critiques via un canal secondaire.
    *   Exiger une authentification forte (SCA) systématique lors de l'ajout ou de la modification d'un bénéficiaire.

---
[Source](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html){:target="_blank"}
