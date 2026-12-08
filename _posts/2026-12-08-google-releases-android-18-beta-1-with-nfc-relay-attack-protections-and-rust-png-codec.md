---
title: 'Google Releases Android 18 Beta 1 With NFC Relay Attack Protections and Rust PNG Codec'
date: 2026-12-08
permalink: /posts/2026/12/08/google-releases-android-18-beta-1-with-nfc-relay-attack-protections-and-rust-png-codec/
tags:
- veille-cyber
- hackernews
---
### Renforcement de la sécurité dans Android 18 : NFC, WebView et Rust

La première bêta d'Android 18 introduit des mesures de protection contre les attaques par relais NFC et renforce la sécurité des applications via l'adoption de Rust et des restrictions sur WebView.

**Points clés :**
*   **Protection NFC :** Mise en place d'un contrôle granulaire des permissions pour les identifiants d'application (AID) financiers afin de contrer les attaques par relais sur les terminaux de paiement.
*   **Sécurisation de WebView :** Désactivation par défaut de l'accès au contenu (`allowContentAccess`) pour les applications ciblant Android 18 ou version ultérieure, limitant les risques d'accès malveillants aux URIs `content://`.
*   **Transition vers Rust :** Remplacement de la bibliothèque C++ `libpng` par une implémentation en Rust au sein de Skia pour le traitement des images PNG, visant à éliminer les vulnérabilités liées à la corruption de mémoire.
*   **Vérification des développeurs :** Généralisation de la vérification d'identité pour les développeurs d'applications (sur Google Play et autres magasins), accompagnée d'un protocole strict de 24 heures pour le chargement d'applications non vérifiées (`sideloading`) afin de lutter contre le social engineering.

**Vulnérabilités :**
*   L'article souligne l'exposition aux **vulnérabilités de corruption de mémoire** (Memory-corruption vulnerabilities) lors du traitement d'images non fiables, traitées par le passage au langage Rust. 
*   *Note : Aucune CVE spécifique n'est mentionnée dans le texte.*

**Recommandations :**
*   **Développeurs :** Mettre à jour les applications pour prendre en charge les nouvelles permissions NFC (`NFC_PAYMENT_AID_CE` et `NFC_PAYMENT_AID_READER`) et ajuster les configurations WebView.
*   **Utilisateurs :** Privilégier les sources officielles pour le téléchargement d'applications. En cas d'usage avancé (sideloading), respecter les garde-fous de sécurité mis en place par le système (délai de 24h et authentification biométrique) pour prévenir les fraudes.

---
[Source](https://thehackernews.com/2026/12/google-releases-android-18-beta-1-with.html){:target="_blank"}
