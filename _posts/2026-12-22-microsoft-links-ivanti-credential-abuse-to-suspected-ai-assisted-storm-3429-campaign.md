---
title: 'Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign'
date: 2026-12-22
permalink: /posts/2026/12/22/microsoft-links-ivanti-credential-abuse-to-suspected-ai-assisted-storm-3429-campaign/
tags:
- veille-cyber
- hackernews
---
### Campagne Storm-3429 : Automatisation offensive contre les services Ivanti

Une campagne d'attaques automatisées, baptisée **Storm-3429**, cible actuellement les intégrations d'applications et les principaux de service (service principals) au sein des environnements Microsoft Entra ID. Les attaquants exploitent des identifiants compromis via des outils offensifs basés sur l'IA (notamment le framework **ARTEX**) pour automatiser la reconnaissance, accéder à Microsoft Graph et maintenir une persistance dans les systèmes.

**Points clés :**
* **Nature de l'attaque :** Utilisation d'outils d'IA (agentic offensive frameworks) pour maximiser la vitesse et l'échelle des attaques sans nécessiter d'intervention humaine constante.
* **Impact :** Accès non autorisé à des données sensibles, recherche dans les boîtes mail et exploitation de secrets d'applications.
* **Origine :** Ivanti a confirmé l'accès à une base de données contenant des identifiants clients, conduisant à la mise hors ligne temporaire de ses services cloud ITSM.
* **Vulnérabilité :** Il ne s'agit pas d'une vulnérabilité "zero-day", mais d'une exploitation de secrets (clés API, mots de passe, jetons OAuth) compromis au sein des plateformes Ivanti.

**Recommandations :**
* **Rotation immédiate des secrets :** Ivanti impose la rotation de tous les identifiants, secrets et clés API associés à ses services (notamment les intégrations mail, gestion des identités, cloud et outils de ticketing).
* **Priorisation :** Commencer la rotation par les services de messagerie et de collaboration, suivis de la gestion des identités et des accès (IAM).
* **Surveillance :** Analyser les journaux de connexion des principaux de service pour détecter des adresses IP suspectes ou des activités inhabituelles.
* **Filtrage :** Bloquer le trafic entrant vers votre réseau qui semble provenir d'ITSM, car il doit être considéré comme malveillant suite à la compromission généralisée des identifiants.
* **Audit :** Rechercher toute modification non autorisée apportée aux applications Entra ID (ajout de nouveaux secrets ou permissions).

---
[Source](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html){:target="_blank"}
