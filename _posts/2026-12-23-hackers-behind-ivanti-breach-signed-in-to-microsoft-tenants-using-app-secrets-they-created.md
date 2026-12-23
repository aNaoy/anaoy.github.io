---
title: 'Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created'
date: 2026-12-23
permalink: /posts/2026/12/23/hackers-behind-ivanti-breach-signed-in-to-microsoft-tenants-using-app-secrets-they-created/
tags:
- veille-cyber
- hackernews
---
### Persistance post-compromise : L'incident Ivanti et l'abus d'applications Microsoft

Une attaque ciblant les services cloud d'Ivanti a permis au groupe **Storm-3429** de dérober des identifiants d'intégration. Plutôt que de se limiter aux accès initiaux, les attaquants ont utilisé ces jetons pour ajouter leurs propres secrets et certificats aux applications et principaux de service (Service Principals) des clients Microsoft, garantissant ainsi un accès persistant même après la réinitialisation des mots de passe compromis.

**Points clés :**
* **Nature de l'attaque :** Utilisation d'un cadre d'attaque automatisé (incluant l'outil IA « ARTEX ») pour exploiter des fonctionnalités légitimes plutôt qu'une vulnérabilité Zero-day.
* **Impact :** Les attaquants ont accédé à des environnements Azure, tentant de récupérer des clés de stockage et des identifiants Kubernetes, et ont scanné des boîtes mail à la recherche de secrets (mots de passe, API keys, VPN).
* **Persistance :** La simple rotation des identifiants Ivanti est insuffisante, car les attaquants ont créé des "portes dérobées" (secrets/certificats additionnels) dans les tenants Microsoft des victimes.

**Vulnérabilités :**
* Aucune CVE spécifique n'est citée. Il s'agit d'un abus de privilèges légitimes suite à la compromission d'une base de données d'identifiants chez Ivanti.

**Recommandations pour les organisations affectées :**
* **Audit immédiat :** Inspecter tous les objets d'application et principaux de service pour détecter l'ajout non autorisé de secrets, certificats, propriétaires ou permissions depuis le 17 décembre.
* **Analyse de logs :** Vérifier les logs d'activité Microsoft Graph et les journaux de connexion Entra ID. *Attention : les logs Entra ID en version gratuite sont supprimés après 7 jours.*
* **Remédiation complète :** 
    * Supprimer les secrets et certificats ajoutés par les attaquants.
    * Réinitialiser les identifiants liés aux systèmes connectés.
    * **Rotation critique :** Renouveler tous les secrets (mots de passe, API keys) potentiellement exposés dans les boîtes mail ayant fait l'objet de recherches par les attaquants, car la rotation des accès Ivanti ne couvre pas ces données exfiltrées.

---
[Source](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html){:target="_blank"}
