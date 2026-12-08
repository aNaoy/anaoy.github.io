---
title: 'Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident'
date: 2026-12-08
permalink: /posts/2026/12/08/cloud-infra-provider-latitude-shuts-down-vms-urges-credential-rotation-after-security-incident/
tags:
- veille-cyber
- hackernews
---
### Incident de sécurité chez Latitude.sh : suspension des services cloud

Le fournisseur d'infrastructure cloud Latitude.sh a suspendu l'accès à ses machines virtuelles et mis hors ligne ses services de gestion (API, dashboard, CLI) suite à un incident de sécurité majeur. Bien que les serveurs dédiés (bare metal) restent opérationnels, la situation a entraîné une suspension de la cotation boursière de sa société mère, Megaport, sur l'ASX.

**Points clés :**
* **Services impactés :** Les machines virtuelles sont hors ligne et les outils de gestion sont inaccessibles.
* **Réponse :** Une enquête forensique est en cours avec l'assistance d'une firme externe.
* **Indépendance :** Le réseau cœur de Megaport n'est pas affecté par cet incident.
* **Impact économique :** L'action Megaport a chuté de plus de 15 % avant l'arrêt des transactions.

**Vulnérabilités :**
* Aucune vulnérabilité spécifique (CVE) n'a été identifiée pour le moment. La nature exacte de l'incident (intrusion, compromission de compte, etc.) reste non divulguée par l'entreprise.

**Recommandations pour les clients :**
* **Changer immédiatement** tous les mots de passe root.
* **Réviser** les clés SSH pour détecter toute entrée non autorisée.
* **Procéder à une rotation** de tous les secrets et clés d'API stockés sur les serveurs.
* **Surveiller activement** les journaux pour détecter toute activité suspecte sur les comptes et les serveurs.

---
[Source](https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html){:target="_blank"}
