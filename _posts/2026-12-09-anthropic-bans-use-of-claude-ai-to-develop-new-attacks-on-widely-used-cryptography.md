---
title: 'Anthropic Bans Use of Claude AI to Develop New Attacks on Widely Used Cryptography'
date: 2026-12-09
permalink: /posts/2026/12/09/anthropic-bans-use-of-claude-ai-to-develop-new-attacks-on-widely-used-cryptography/
tags:
- veille-cyber
- hackernews
---
### Restrictions sur l'IA pour la sécurité cryptographique

Anthropic a mis à jour sa politique d'utilisation pour interdire à ses modèles (Claude Opus 5.5, Fable 5.2 et Mythos 5.2) le développement de méthodes visant à briser des systèmes de cryptographie largement utilisés. Cette décision fait suite à la découverte indépendante par des IA (Anthropic et OpenAI) de vulnérabilités dans certains algorithmes de chiffrement actuels, notamment des faiblesses identifiées dans une variante de la cryptographie sur les courbes elliptiques (ECC), spécifiquement l'algorithme ECDSA P-256.

**Points clés :**
* **Risque identifié :** Les capacités de raisonnement mathématique des IA avancées permettent désormais de fragiliser des protocoles de sécurité standard, ce qui inquiète les agences de renseignement comme la NSA.
* **Impact immédiat :** Google et Microsoft ont annoncé l'arrêt du support des certificats basés sur les clés ECDSA P-256 dans Chrome et Edge d'ici mars 2027, en raison de leur vulnérabilité accrue.
* **Réaction internationale :** D'autres acteurs comme MiniMax (Chine) limitent également l'accès aux capacités d'analyse cryptographique de leurs modèles pour prévenir les abus.
* **Urgence :** La transition vers les standards de cryptographie post-quantique (PQC) du NIST est jugée indispensable et urgente, les adversaires étant déjà suspectés de collecter des données chiffrées pour les déchiffrer ultérieurement.

**Vulnérabilités :**
* **ECDSA P-256 :** Faiblesses découvertes dans des variantes de cette cryptographie sur courbes elliptiques, rendant les certificats basés sur ces clés obsolètes ou non sécurisés face aux nouvelles capacités de calcul assistées par IA. (Aucun identifiant CVE spécifique n'est mentionné, les faiblesses étant d'ordre mathématique/structurel).

**Recommandations :**
* **Accélérer la transition PQC :** Les organisations doivent migrer rapidement vers des algorithmes de chiffrement post-quantique.
* **Mise à jour des certificats :** Remplacer les certificats utilisant des clés ECDSA P-256 par des alternatives conformes aux nouveaux standards (ex: recommandations CNSA 1.0).
* **Renforcement de la sécurité :** Mettre à jour les infrastructures IT et renforcer la surveillance des systèmes face à l'évolution rapide du paysage des menaces cryptographiques.

---
[Source](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html){:target="_blank"}
