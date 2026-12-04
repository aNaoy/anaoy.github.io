---
title: 'Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns'
date: 2026-12-04
permalink: /posts/2026/12/04/google-chrome-to-distrust-p-256-ca-keys-in-march-2027-amid-growing-cryptography-concerns/
tags:
- veille-cyber
- hackernews
---
### Fin de la confiance de Google Chrome envers les clés CA P-256

À compter du 15 mars 2027, Google Chrome cessera d'accorder sa confiance aux chaînes de certificats utilisant une clé d'autorité de certification (CA) basée sur l'algorithme ECDSA P-256. Cette mesure préventive fait suite à des alertes récentes concernant des avancées majeures en cryptanalyse, menées par des entreprises d'intelligence artificielle, menaçant la robustesse des systèmes cryptographiques classiques.

**Points clés :**
* **Portée :** La restriction concerne spécifiquement les clés des autorités de certification (CA) présentes dans la chaîne de confiance, et non les clés de chiffrement propres aux sites web.
* **Conséquences :** À la date butoir, les sites dont la chaîne de certificat contient une clé P-256 déclencheront un avertissement de sécurité bloquant sur Chrome.
* **Contexte :** Cette décision s'aligne sur les recommandations de la NSA et du gouvernement américain incitant à une transition rapide vers la cryptographie post-quantique, face à des découvertes mathématiques privées potentiellement critiques.

**Vulnérabilités :**
* Bien qu'aucune attaque pratique contre P-256 ne soit confirmée, des experts en cryptographie suggèrent que les courbes elliptiques de 256 bits, incluant P-256 et la famille Curve25519, pourraient être significativement plus faibles que prévu. Aucun identifiant CVE spécifique n'est associé à cette transition, car il s'agit d'une mesure de durcissement proactive.

**Recommandations pour les opérateurs de sites :**
1. **Audit des chaînes :** Vérifier l'intégralité de la chaîne de certificats (incluant les certificats intermédiaires) pour identifier toute utilisation de clés ECDSA P-256.
2. **Renouvellement :** Remplacer avant le 15 mars 2027 les certificats utilisant une CA P-256 par des chaînes conformes (prioriser les standards CNSA 1.0 ou des clés de 384 bits).
3. **Sécurisation complémentaire :** En parallèle, migrer les clés de serveurs hors du standard P-256 et activer le protocole d'échange de clés hybride (ex: X25519MLKEM768) pour protéger le trafic contre de futures menaces quantiques.

---
[Source](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html){:target="_blank"}
