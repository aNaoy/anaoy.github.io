---
title: 'Two Redis Engineers GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key'
date: 2026-12-16
permalink: /posts/2026/12/16/two-redis-engineers-github-accounts-hijacked-in-attack-targeting-linux-package-signing-key/
tags:
- veille-cyber
- hackernews
---
### Compromission des comptes GitHub de Redis : risques sur la chaîne d'approvisionnement

Des attaquants ont compromis deux comptes GitHub d'ingénieurs de Redis pour injecter des flux de travail malveillants dans neuf dépôts. Ces scripts visaient à exfiltrer des secrets d'environnement, notamment des clés AWS, des jetons d'accès API (OpenAI, Claude) et, potentiellement, la clé de signature utilisée pour authentifier les paquets Linux de Redis.

**Points clés :**
*   **Méthode :** Utilisation de flux de travail GitHub Actions malveillants pour capturer des secrets exposés dans l'environnement de build.
*   **Exposition critique :** L'outil `memtier_benchmark` disposait d'un environnement de build mal configuré, permettant à des branches non autorisées d'accéder à la clé de signature privée des dépôts APT de Redis.
*   **Impact :** Bien qu'aucune falsification de logiciel n'ait été détectée, des secrets sensibles ont été exposés. L'attaquant a réalisé 27 commits en 15 minutes.
*   **Vulnérabilités :**
    *   **Absence de protection des environnements :** Défaut de restriction sur les branches et les approbations requises pour accéder aux secrets de build.
    *   **Tags non protégés :** Certains modules (Search, JSON, time-series) utilisent des tags GitHub modifiables, permettant potentiellement l'injection de code via le déplacement d'un tag.
    *   *(Note : Aucune CVE spécifique n'a été attribuée à cet incident, celui-ci relevant d'une mauvaise configuration des privilèges CI/CD).*

**Recommandations :**
*   **Fixer les versions :** Bloquer les versions des paquets, images de conteneurs et fournisseurs Terraform à celles publiées avant le 14 décembre.
*   **Validation d'intégrité :** Utiliser les sommes de contrôle (checksums) pour les paquets et privilégier l'installation via des miroirs privés ou des empreintes d'images par condensat (digest).
*   **Surveillance :** Surveiller toute modification de l'empreinte de la clé de signature Redis.
*   **Rotation des secrets :** Considérer tous les secrets accessibles par les flux de travail GitHub des dépôts affectés comme compromis jusqu'à preuve du contraire.
*   **Protection des tags :** Sécuriser les tags de version pour empêcher toute modification ou remplacement par des versions malveillantes.

---
[Source](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html){:target="_blank"}
