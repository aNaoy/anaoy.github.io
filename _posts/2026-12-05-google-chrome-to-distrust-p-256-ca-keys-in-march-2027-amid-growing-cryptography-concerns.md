---
title: 'Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns'
date: 2026-12-05
permalink: /posts/2026/12/05/google-chrome-to-distrust-p-256-ca-keys-in-march-2027-amid-growing-cryptography-concerns/
tags:
- veille-cyber
- hackernews
---
### Fin de la confiance de Google Chrome envers les clés CA P-256

À compter du 15 mars 2027, Google Chrome cessera d'accorder sa confiance aux sites web dont la chaîne de certificats repose sur une autorité de certification (CA) utilisant l'algorithme **ECDSA P-256** (secp256r1). Cette mesure fait suite à des préoccupations croissantes concernant la sécurité cryptographique, notamment face aux avancées récentes en cryptanalyse et à la menace représentée par l'informatique quantique.

**Points clés :**
*   **Portée de la mesure :** Le blocage concerne uniquement les clés de l'autorité de certification présentes dans la chaîne de confiance, et non la clé du certificat final du site web lui-même.
*   **Impact :** Tout site ne se conformant pas à cette exigence affichera une erreur de sécurité bloquante pour les utilisateurs de Chrome.
*   **Contexte :** Cette décision anticipe des découvertes majeures dans le domaine de la cryptographie (attribuées à des entreprises d'IA américaines), poussant les autorités (NSA, CISA) à recommander une transition rapide vers une cryptographie post-quantique.
*   **Vulnérabilité :** Bien qu'aucune attaque pratique ne soit publiquement connue contre P-256, des experts et organismes de sécurité considèrent désormais cette courbe elliptique comme potentiellement affaiblie ou compromise, justifiant un passage urgent à des standards plus robustes (ex: P-384, RSA 3072 bits).

**Recommandations pour les opérateurs de sites :**
1.  **Audit des chaînes :** Vérifier chaque certificat de la chaîne (y compris les intermédiaires) pour identifier la présence d'une clé CA utilisant P-256.
2.  **Remplacement :** Obtenir et déployer avant le 15 mars 2027 un certificat dont la chaîne est exempte de clés P-256, idéalement conforme aux standards CNSA 1.0.
3.  **Renforcement cryptographique :** Indépendamment de cette obligation, il est vivement conseillé de migrer les clés de serveur hors de P-256 et d'activer l'échange de clés hybride (X25519MLKEM768) pour sécuriser le trafic.
4.  **Mise à jour des autorités :** Privilégier les autorités de certification ayant déjà migré vers des racines ou des intermédiaires basés sur des algorithmes plus résistants (comme le P-384 ou le RSA 3072).

---
[Source](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html){:target="_blank"}
