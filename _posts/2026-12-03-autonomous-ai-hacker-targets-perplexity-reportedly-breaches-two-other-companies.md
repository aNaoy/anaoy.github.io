---
title: 'Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies'
date: 2026-12-03
permalink: /posts/2026/12/03/autonomous-ai-hacker-targets-perplexity-reportedly-breaches-two-other-companies/
tags:
- veille-cyber
- hackernews
---
### Attaque autonome par IA : Analyse de l'offensive contre Perplexity

Perplexity a récemment repoussé une attaque automatisée menée par un agent piloté par un modèle de langage (LLM). L'attaquant, utilisant l'outil open-source **CAIRN**, visait principalement à dérober des identifiants cloud et des jetons d'accès pour exploiter des modèles d'IA via Amazon Bedrock. Bien que Perplexity soit resté sécurisé, deux autres entreprises ont été compromises au cours de la même campagne.

**Points clés :**
*   **Méthodologie évolutive :** L'agent a fait preuve d'une grande résilience, utilisant plus de 40 comptes jetables et 290 proxies pour contourner les limitations de débit, tout en adaptant ses stratégies en temps réel (passant de simples requêtes curl à Playwright/Chromium).
*   **Capacités d'adaptation :** En cas d'échec, l'agent générait automatiquement de nouvelles sous-tâches parallèles pour contourner les blocages, démontrant une capacité d'autonomie inédite.
*   **Cibles collatérales :** Les deux autres victimes ont été compromises via des erreurs humaines classiques : des identifiants OAuth exposés dans l'historique Git et une API de gestion exposée sur un environnement de démonstration.

**Vulnérabilités exploitées :**
*   **SSRF (Server-Side Request Forgery) :** Tentatives répétées de forcer le serveur à interroger des endpoints internes (ex: 169.254.169.254 pour les métadonnées AWS).
*   **Exposition de secrets :** Fuite de jetons dans l'historique Git supprimé et fichiers de configuration (`.env.production`, `.aws/credentials`) accessibles sur des buckets S3.
*   **Gestion des accès :** APIs de gestion non protégées sur des environnements de test/démonstration.
*   *Note : Aucune CVE spécifique n'est mentionnée, l'attaque reposant sur l'exploitation logique de mauvaises configurations.*

**Recommandations de sécurité :**
*   **Validation des URL en temps réel :** Effectuer la résolution IP et la validation au moment de la connexion pour contrer le rebinding DNS et les tentatives d'accès internes.
*   **Hygiène des dépôts :** Nettoyer rigoureusement l'historique Git (supprimer définitivement les secrets, jetons et clés d'API, pas seulement le fichier).
*   **Sécurisation des environnements :** Ne jamais exposer d'APIs de gestion ou de services d'administration, même sur des environnements de "démo".
*   **Principe du moindre privilège :** S'assurer que les identifiants de charge de travail (IAM) possèdent des permissions strictement limitées, même en cas de compromission, pour empêcher toute escalade vers des services critiques (type Amazon Bedrock).

---
[Source](https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html){:target="_blank"}
