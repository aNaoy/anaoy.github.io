---
title: 'Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials'
date: 2026-11-30
permalink: /posts/2026/11/30/critical-rabbitmq-oauth2-flaw-could-grant-admin-access-without-credentials/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans l'authentification OAuth2 de RabbitMQ

Une faille critique dans le courtier de messages RabbitMQ permet à un utilisateur non authentifié d'obtenir des jetons d'accès privilégiés, pouvant mener à une prise de contrôle totale avec des droits d'administrateur.

**Points clés :**
* **Mécanisme :** Le proxy du plugin de gestion RabbitMQ, introduit dans la version 4.3.3, traite les requêtes de jetons sans exiger d'authentification préalable. Il insère automatiquement le secret client configuré du serveur dans les requêtes, permettant à un attaquant de générer des jetons signés avec des privilèges élevés.
* **Impact :** Un attaquant peut créer des comptes administrateurs persistants et accéder aux files d'attente et aux messages sur l'ensemble des hôtes virtuels via AMQP.
* **Vulnérabilité :** Identifiant **GHSA-cfvg-5q96-8mhm** (CVE en attente), score CVSS de 9,1 (Critique).
* **Conditions d'exploitation :** Concerne uniquement les déploiements utilisant le plugin de gestion avec l'authentification OAuth2 activée et un secret client configuré.

**Recommandations :**
* **Mise à jour immédiate :** Passer aux versions corrigées **4.4.1** ou **4.3.8** (publiées le 16 novembre).
* **Audit de sécurité :** Après la mise à jour, vérifier la présence de nouveaux comptes administrateurs suspects créés récemment, car le patch ne supprime pas les accès déjà compromis.
* **Mesures d'atténuation temporaires :** Si une mise à jour est impossible, retirer le paramètre `management.oauth_client_secret` (ce qui peut impacter certaines fonctionnalités OAuth2) ou restreindre l'accès réseau au port de gestion en plaçant un mécanisme d'authentification en amont.
* **Note sur le support :** Les versions antérieures à la 4.3 (branche 4.2) ne bénéficient plus du support communautaire, rendant la mise à jour impérative ou le recours au support commercial Broadcom nécessaire.

---
[Source](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html){:target="_blank"}
