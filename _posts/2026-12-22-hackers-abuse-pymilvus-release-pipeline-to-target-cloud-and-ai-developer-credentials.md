---
title: 'Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials'
date: 2026-12-22
permalink: /posts/2026/12/22/hackers-abuse-pymilvus-release-pipeline-to-target-cloud-and-ai-developer-credentials/
tags:
- veille-cyber
- hackernews
---
### Compromission de la chaîne d'approvisionnement logicielle : PyMilvus et Open Interpreter

Une série d'attaques récentes a ciblé la chaîne d'approvisionnement logicielle de projets populaires, visant à exfiltrer des identifiants cloud et des secrets de développement via des pipelines d'automatisation compromis.

**Points clés**
*   **PyMilvus (SDK Python) :** La version 3.0.6 a été compromise via le compte d'automatisation GitHub (`sre-ci-robot`) du projet, permettant l'injection de code malveillant dans le pipeline de publication PyPI. Le code visait à dérober des identifiants cloud, des jetons de contrôle de version et des secrets liés à des outils d'IA (Claude Code, Gemini CLI, etc.). L'exfiltration a échoué en raison d'une erreur de programmation dans le script malveillant.
*   **Open Interpreter :** Des attaquants ont compromis le compte d'un contributeur disposant de droits d'écriture pour pousser des workflows CI malveillants. Ces derniers ont réussi à extraire 22 secrets (AWS, Azure, Apple) en contournant les systèmes de masquage de logs GitHub par encodage hexadécimal.
*   **Mode opératoire :** Les attaques présentent des similitudes avec des incidents récents (Redis, Julia, Bex), utilisant des branches temporaires nommées selon un schéma récurrent (ex: "i12345"), potentiellement lié à l'utilisation de l'outil de test d'intrusion par IA nommé **ARTEX**.

**Vulnérabilités**
*   **Abus de workflow CI/CD :** Utilisation détournée des droits d'automatisation (GitHub Actions/Release Pipelines) pour publier des paquets compromis.
*   **Absence de contrôle :** Dans le cas d'Open Interpreter, le déclenchement automatique des workflows lors d'un simple "push" a permis l'exécution immédiate sans révision humaine.

**Recommandations**
*   **Gestion des versions :** Pour les utilisateurs de PyMilvus, vérifier l'inventaire des dépendances, supprimer toute version 3.0.6 et verrouiller le paquet à la version **3.0.5**.
*   **Nettoyage de sécurité :** Reconstruire les environnements impactés à partir de caches propres et révoquer/renouveler immédiatement tous les secrets (identifiants cloud, tokens API) qui auraient pu être exposés.
*   **Sécurisation CI/CD :** Imposer une révision humaine stricte pour toute modification des workflows de publication, restreindre les permissions des comptes de service (GitHub Actions) et auditer régulièrement les journaux d'activité pour détecter des branches au nom suspect ou des exécutions non autorisées.

---
[Source](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html){:target="_blank"}
