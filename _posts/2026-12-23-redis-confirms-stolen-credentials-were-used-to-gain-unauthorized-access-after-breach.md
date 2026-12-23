---
title: 'Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach'
date: 2026-12-23
permalink: /posts/2026/12/23/redis-confirms-stolen-credentials-were-used-to-gain-unauthorized-access-after-breach/
tags:
- veille-cyber
- hackernews
---
### Incident de sécurité chez Redis : Accès non autorisé via des identifiants compromis

Redis a confirmé que les identifiants dérobés lors d'une intrusion dans ses systèmes de développement, survenue le 13 décembre, ont été utilisés pour obtenir un accès non autorisé à certains services internes. L'entreprise travaille actuellement à neutraliser ces accès et à vérifier la sécurité des sessions compromises.

**Points clés :**
* **Origine de l'attaque :** L'attaquant a exploité une clé d'accès compromise pour accéder à un service de gestion de tests, puis a utilisé des jetons GitHub pour injecter des workflows malveillants dans les dépôts internes.
* **Impact limité :** Aucune preuve de modification des logiciels publiés n'a été trouvée. L'accès aux bases de données de production est exclu ; seule une petite fraction (26) de bases de données clients « entrée de gamme » a vu des sauvegardes compromises.
* **Tentatives persistantes :** Redis a détecté et bloqué des tentatives de « password-guessing » (force brute/dictionnaire) sur son service Cloud, sans lien direct établi avec l'intrus initial.

**Vulnérabilités :**
* L'incident découle d'une compromission de jetons et de clés d'accès (Credential Leaks). Aucune vulnérabilité spécifique de type CVE n'est associée à cet incident, celui-ci relevant d'une faille de sécurité opérationnelle et de gestion des accès.

**Recommandations :**
* **Utilisateurs Redis Open Source :** Supprimer l'ancienne clé de signature logicielle et configurer la nouvelle selon les instructions officielles (APT/RPM) avant toute mise à jour.
* **Utilisateurs Redis Cloud :** Activer impérativement l'authentification multifacteur (MFA) ou le Single Sign-On (SSO).
* **Bonnes pratiques :** Utiliser des mots de passe uniques et robustes pour les comptes Redis Cloud.
* **Note importante :** Il n'est pas nécessaire de revenir à des versions antérieures du logiciel, les versions publiées ayant été déclarées sûres après audit.

---
[Source](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html){:target="_blank"}
