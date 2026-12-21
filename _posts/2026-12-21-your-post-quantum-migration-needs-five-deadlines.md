---
title: 'Your Post-Quantum Migration Needs Five Deadlines'
date: 2026-12-21
permalink: /posts/2026/12/21/your-post-quantum-migration-needs-five-deadlines/
tags:
- veille-cyber
- hackernews
---
### Stratégie de transition vers la cryptographie post-quantique : 5 jalons critiques

Face à l'évolution des capacités de calcul quantique et aux recommandations pressantes du NIST et de la NSA, la transition vers une cryptographie post-quantique (PQC) est devenue urgente. Cette migration repose sur deux axes : sécuriser le trafic des données (résistance à l'interception et au déchiffrement futur) et moderniser les processus d'authentification.

#### Points clés
*   **Accélération du calendrier :** Bien que les échéances officielles du NIST visent 2030-2035, l'industrie anticipe fortement. Google Chrome a déjà fixé une échéance au 15 mars 2027 pour le retrait de certaines clés cryptographiques obsolètes.
*   **Dualité de la migration :** Il est impératif de distinguer la protection des données (risques de stockage pour déchiffrement futur) de l'authentification (risques d'accès immédiat).
*   **Défi des identités non-humaines :** La gestion des comptes de service, des applications et des agents IA est le maillon faible, car ces identités possèdent souvent des clés statiques sans date d'expiration ni propriétaire identifié.

#### Recommandations et calendrier de transition
1.  **31 janvier 2027 (Élimination des clés statiques) :** Inventorier toutes les clés (notamment RSA), assigner un propriétaire à chaque identité et définir une date limite de retrait pour les clés sans expiration. Prioriser la migration vers la fédération d'identités.
2.  **15 mars 2027 (Révision de la chaîne TLS) :** Supprimer les clés d'autorité de certification P-256 et automatiser le renouvellement des certificats TLS tous les 100 jours.
3.  **31 mars 2027 (Préparation des émetteurs) :** Identifier les propriétaires des signatures (tokens OIDC, etc.) et tester la compatibilité des systèmes avec les nouvelles normes post-quantiques.
4.  **30 juin 2027 (Confidentialité) :** Généraliser l'échange de clés hybride (ex: X25519MLKEM768) partout où cela est possible et définir une date butoir pour interdire les connexions utilisant uniquement des algorithmes classiques.
5.  **30 septembre 2027 (Retrait de l'authentification héritée) :** Désactiver définitivement les méthodes d'authentification classiques (ex: clés RSA dans SSH) pour les services à haut risque.

**Conseil de gouvernance :** Maintenez un inventaire dynamique de vos dépendances cryptographiques. Toute exception de sécurité non propriétaire et sans échéance définie représente un risque majeur qui doit être immédiatement traité.

---
[Source](https://thehackernews.com/2026/12/your-post-quantum-migration-needs-five.html){:target="_blank"}
