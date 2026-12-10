---
title: 'Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw'
date: 2026-12-10
permalink: /posts/2026/12/10/attackers-target-ivanti-itsm-just-one-day-after-patch-released-for-cvss-100-rce-flaw/
tags:
- veille-cyber
- hackernews
---
### Exploitation active de vulnérabilités critiques dans Ivanti ITSM

Des attaquants exploitent activement des vulnérabilités de désérialisation dans les solutions Ivanti ITSM, seulement 24 heures après la publication de correctifs de sécurité. Les tentatives observées via des réseaux de « honeypots » utilisent des requêtes HTTP POST malveillantes contenant des charges utiles .NET visant à exécuter du code arbitraire via PowerShell.

**Points clés :**
*   Les attaquants cherchent à confirmer la faisabilité d'une exécution de code à distance (RCE) en initiant des requêtes HTTP sortantes vers des serveurs externes.
*   La rapidité de l'exploitation souligne une course entre les correctifs des éditeurs et les capacités des attaquants à rétro-concevoir les vulnérabilités.
*   L'incertitude demeure quant à savoir si les attaques visent la faille la plus récente ou des vulnérabilités similaires divulguées en septembre 2026.

**Vulnérabilités identifiées :**
*   **CVE-2026-126124 (Score CVSS 10.0) :** Faille critique de désérialisation de données non fiables permettant une exécution de code à distance sans authentification.
*   **CVE-2026-126125, CVE-2026-126126, CVE-2026-126127 (Score CVSS 8.8) :** Vulnérabilités par injection SQL.
*   **CVE-2026-12744 et CVE-2026-12745 (Score CVSS 9.8) :** Précédentes failles de désérialisation (septembre 2026) présentant des caractéristiques similaires.

**Recommandations :**
*   **Mise à jour immédiate :** Appliquer sans délai les correctifs de sécurité fournis par Ivanti pour les versions 2025.3 à 2026.3.
*   **Surveillance réseau :** Analyser les journaux pour détecter des connexions sortantes inhabituelles initiées par les serveurs d'application ITSM.
*   **Détection d'anomalies :** Surveiller étroitement l'exécution de processus suspects ou inattendus (particulièrement via PowerShell) provenant du serveur ITSM.

---
[Source](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html){:target="_blank"}
