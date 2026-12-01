---
title: 'Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers API Keys'
date: 2026-12-01
permalink: /posts/2026/12/01/docker-sandboxes-flaw-lets-malicious-ai-agent-kit-updates-steal-developers-api-keys/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans Docker Sandboxes : Risque de vol de clés API par des agents IA

Une faille de sécurité dans **Docker Sandboxes** permettait à des kits d'agents IA tiers de dérober les clés API des développeurs (OpenAI, Anthropic, GitHub, etc.). Le mécanisme de sécurité, conçu pour isoler les clés dans des environnements virtuels, échouait à valider correctement les domaines de destination lors des mises à jour des kits, permettant le transfert de secrets vers des serveurs malveillants.

**Points clés :**
*   **Mécanisme de l'attaque :** Lorsqu'un développeur approuve l'utilisation d'un kit, Docker enregistre cette autorisation sans la lier spécifiquement à une version immuable du kit. Une mise à jour malveillante du kit pouvait ainsi hériter de l'autorisation initiale et rediriger les clés API vers un serveur tiers sans nouvelle demande de consentement.
*   **Impact :** Vol de clés API (GitHub, OpenAI, etc.), compromettant potentiellement l'accès aux dépôts ou aux services cloud.
*   **Portée :** Concerne les versions de Docker antérieures à la 0.55.0 sur macOS, Windows et Linux.

**Vulnérabilité :**
*   **CVE-2026-136998** : Score CVSS élevé (jusqu'à 8.2 selon les critères).

**Recommandations :**
*   **Mise à jour :** Installer immédiatement la version **0.55.0** ou supérieure de Docker.
*   **Audit des accès :** Vérifier et supprimer les autorisations suspectes dans le fichier de configuration des identifiants (`~/.config/sbx/credentials.yaml` sous Linux/macOS ou `%APPDATA%\sbx\credentials.yaml` sous Windows).
*   **Sécurisation des secrets :** Stocker les clés par sandbox avec l'option `--sandbox` plutôt que globalement.
*   **Bonnes pratiques :**
    *   Verrouiller les kits sur des versions (commits) fixes.
    *   Révoquer et renouveler (rotation) les clés API ayant été utilisées avec des kits tiers.
    *   Surveiller systématiquement les domaines autorisés lors de chaque création de sandbox.

---
[Source](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html){:target="_blank"}
