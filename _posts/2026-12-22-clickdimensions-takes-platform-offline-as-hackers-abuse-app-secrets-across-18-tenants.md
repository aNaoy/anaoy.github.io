---
title: 'ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants'
date: 2026-12-22
permalink: /posts/2026/12/22/clickdimensions-takes-platform-offline-as-hackers-abuse-app-secrets-across-18-tenants/
tags:
- veille-cyber
- hackernews
---
### Compromission de la plateforme ClickDimensions : abus de secrets d'applications

La plateforme d'automatisation marketing Click (anciennement ClickDimensions) a suspendu ses services suite à une campagne d'exploitation malveillante ciblant les secrets d'applications (mots de passe) de ses clients. L'incident a touché au moins 18 tenants Microsoft 365 et Google Workspace, permettant aux attaquants d'usurper l'identité de principaux de service et d'accéder à des données sensibles via Dataverse, Azure Resource Manager et Microsoft Graph.

**Points clés :**
*   **Mode opératoire :** Les attaquants utilisent des secrets dérobés pour s'authentifier en tant qu'application et obtenir des jetons d'accès héritant des permissions accordées à celle-ci.
*   **Portée :** 18 organisations identifiées comme compromises. Dans certains cas, les attaquants ont pris le contrôle de comptes propriétaires pour ajouter de nouveaux secrets malveillants.
*   **Indicateurs de compromission (IoC) :** Utilisation d'adresses IP suspectes (ex: 38.179.74.0/24) et de bibliothèques Python (`Python-urllib/3.12`, `python-requests/2.34.2`).
*   **Vulnérabilités :** Pas de CVE associée ; il s'agit d'une compromission de secrets d'authentification (credential abuse) permettant une élévation de privilèges au sein des environnements cloud.

**Recommandations :**
*   **Clients en ligne :** Supprimer immédiatement le secret client associé à l'enregistrement de l'application Click dans Microsoft Entra ID. Ne pas générer de nouveau secret tant que l'éditeur n'a pas rétabli le service.
*   **Clients sur site :** Modifier le mot de passe du compte de service associé à l'application.
*   **Audit de sécurité :** Examiner les journaux de connexion des applications pour détecter des accès non autorisés, de nouvelles permissions ou des secrets ajoutés récemment.
*   **Protection des comptes :** Sécuriser les comptes propriétaires des applications (vérification de l'accès et renforcement de l'authentification multifacteur - MFA).

---
[Source](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html){:target="_blank"}
