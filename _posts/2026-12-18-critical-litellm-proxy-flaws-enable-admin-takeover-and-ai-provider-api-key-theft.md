---
title: 'Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft'
date: 2026-12-18
permalink: /posts/2026/12/18/critical-litellm-proxy-flaws-enable-admin-takeover-and-ai-provider-api-key-theft/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités critiques dans le proxy LiteLLM : Risques d'usurpation d'identité et de vol de données

Cinq vulnérabilités majeures ont été découvertes dans la passerelle IA open-source **LiteLLM**, permettant potentiellement à un attaquant de prendre le contrôle total de l'administration du service et de dérober des clés API sensibles (clés des fournisseurs d'IA, clés maîtresses, identifiants de base de données). Bien qu'aucun identifiant CVE n'ait été assigné à ces failles, elles ont été classées comme critiques ou élevées.

**Points clés :**
*   **Contournement d'authentification :** Une vulnérabilité permet d'outrepasser les contrôles de sécurité en utilisant une casse mixte dans l'en-tête `Content-Type`, ce qui permet de lire les variables d'environnement du serveur.
*   **Escalade de privilèges :** Une injection dans les journaux de dépenses permet de créer un utilisateur administrateur et d'exécuter des commandes arbitraires via la fonctionnalité `custom_code`.
*   **Déni de service :** La falsification des logs de dépenses peut saturer le budget global, bloquant ainsi l'accès aux modèles d'IA.
*   **Exposition via MCP :** Les serveurs *Model Context Protocol* utilisant l'auto-découverte OAuth peuvent être détournés pour interroger des services internes ou des métadonnées cloud.

**Recommandations :**
*   **Mise à jour immédiate :** Appliquer les correctifs disponibles dans les versions **1.108.33, 1.112.9, 1.113.7 ou 1.114.1**.
*   **Atténuations temporaires (si la mise à jour est impossible) :**
    *   Configurer un proxy inverse pour rejeter les en-têtes `Content-Type` contenant des majuscules.
    *   Désactiver les journaux de dépenses et d'erreurs (`disable_spend_logs`, `disable_error_logs`) et éviter l'usage de `custom_code`.
    *   Spécifier manuellement les points de terminaison des serveurs OAuth MCP au lieu d'utiliser la découverte automatique.
*   **Audit et remédiation :** En cas de compromission suspectée, examiner les logs pour détecter des entrées anormales, puis procéder à la rotation immédiate de la clé maîtresse et de toutes les clés API stockées dans le proxy.

---
[Source](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html){:target="_blank"}
