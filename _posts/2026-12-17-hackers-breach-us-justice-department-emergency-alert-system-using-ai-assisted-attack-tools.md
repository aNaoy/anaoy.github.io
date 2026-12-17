---
title: 'Hackers Breach U.S. Justice Department Emergency Alert System Using AI-Assisted Attack Tools'
date: 2026-12-17
permalink: /posts/2026/12/17/hackers-breach-us-justice-department-emergency-alert-system-using-ai-assisted-attack-tools/
tags:
- veille-cyber
- hackernews
---
### Cybersécurité : Vague d'attaques IA contre les infrastructures gouvernementales

Le ministère de la Justice américain a subi une intrusion dans son système d'alerte d'urgence, permettant aux attaquants de dérober des données (numéros de téléphone et communications textuelles) appartenant au personnel fédéral. L'attaque a été facilitée par l'utilisation d'**ARTEX**, un outil malveillant exploitant des modèles d'IA pour automatiser la découverte de vulnérabilités et l'exploitation post-compromission. Cet incident s'inscrit dans une campagne mondiale plus large ciblant les serveurs Microsoft IIS et ASP.NET.

**Points clés :**
*   **Mode opératoire :** Utilisation d'agents IA pour accélérer la recherche de cibles, l'exploitation de failles et l'exfiltration de données.
*   **Étendue des dégâts :** Outre le département de la Justice, environ 80 agences gouvernementales américaines et des institutions internationales (Luxembourg, Autriche) ont été touchées.
*   **Technique :** Les attaquants ont déployé des « web shells » pour maintenir un accès persistant sur les serveurs compromis.

**Vulnérabilité identifiée :**
*   **CVE-2026-142748 (NemesIIS) :** Une faille critique dans Microsoft ASP.NET permettant l'exécution de code à distance sans authentification par une simple requête web.

**Recommandations :**
*   **Application des correctifs :** Installer immédiatement la mise à jour du Framework .NET (8 décembre) et la mise à jour Windows/IIS (10 décembre).
*   **Nettoyage post-compromission :** Un simple redémarrage est insuffisant. Il est impératif de remplacer les clés machine (*machine keys*) si une compromission est suspectée, car les attaquants peuvent les avoir dérobées pour maintenir un accès malgré les correctifs.
*   **Défense active :** Ne pas se limiter à des règles de pare-feu temporaires ; la mise à jour logicielle est la seule protection efficace contre cette vulnérabilité.

---
[Source](https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html){:target="_blank"}
