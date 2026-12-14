---
title: 'ISC Stormcast For Monday, December 14th, 2026 https://isc.sans.edu/podcastdetail/10216, (Mon, Dec 14th)'
date: 2026-12-14
permalink: /posts/2026/12/14/isc-stormcast-for-monday-december-14th-2026-httpsiscsansedupodcastdetail10216-mon-dec-14th/
tags:
- veille-cyber
- sans-isc
---
### Veille cybersécurité : Menaces et vulnérabilités critiques (14 décembre 2026)

L'actualité cybersécurité du SANS Internet Storm Center met en lumière plusieurs vecteurs d'attaque actifs et des vulnérabilités critiques nécessitant une attention immédiate.

**Points clés :**
*   **ArtexPot Deception :** Utilisation de techniques de leurre pour identifier et analyser les activités malveillantes.
*   **NemesIIS X-Cmd Header :** Une nouvelle méthode d'attaque exploitant des en-têtes HTTP spécifiques pour injecter des commandes dans des serveurs IIS.
*   **Vulnérabilités dans `orjson` :** Plusieurs failles non corrigées ont été identifiées dans cette bibliothèque de sérialisation JSON, exposant potentiellement les applications qui l'utilisent à des comportements imprévus ou à une exécution de code.
*   **F5 BIG-IP RCE :** Confirmation d'une vulnérabilité d'exécution de code à distance (RCE) affectant les systèmes F5 BIG-IP, une cible privilégiée en raison de son exposition critique dans les infrastructures réseau.

**Vulnérabilités :**
*   **F5 BIG-IP RCE :** Bien que non spécifiquement numérotée dans le bulletin, cette vulnérabilité est classée comme critique. Une vigilance accrue est requise pour surveiller les correctifs officiels de F5 (consulter le portail de sécurité F5 pour la CVE correspondante).
*   **orjson :** Bugs de sécurité non patchés. Il est conseillé de surveiller les dépôts officiels du projet pour la publication des correctifs.

**Recommandations :**
1.  **F5 BIG-IP :** Appliquer immédiatement les mises à jour de sécurité fournies par l'éditeur et restreindre l'accès à l'interface de gestion aux réseaux de confiance (VPN, VLAN dédiés).
2.  **Bibliothèques tierces :** Auditer les dépendances de vos applications pour identifier l'utilisation de la bibliothèque `orjson`. Dans l'attente de correctifs, envisager des mesures de filtrage des entrées JSON.
3.  **Surveillance IIS :** Surveiller les journaux (logs) IIS à la recherche d'en-têtes HTTP suspects (`X-Cmd`) pouvant indiquer des tentatives d'exécution de commandes non autorisées.
4.  **Détection :** Mettre à jour les règles de détection (IDS/IPS/SIEM) pour identifier les motifs d'attaque associés à l'en-tête `X-Cmd` et aux vecteurs d'attaque connus sur les appliances F5.

---
[Source](https://isc.sans.edu/diary/rss/33620){:target="_blank"}
