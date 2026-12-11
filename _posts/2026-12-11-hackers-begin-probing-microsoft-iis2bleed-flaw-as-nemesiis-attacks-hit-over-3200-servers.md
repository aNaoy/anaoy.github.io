---
title: 'Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers'
date: 2026-12-11
permalink: /posts/2026/12/11/hackers-begin-probing-microsoft-iis2bleed-flaw-as-nemesiis-attacks-hit-over-3200-servers/
tags:
- veille-cyber
- hackernews
---
### Menace croissante sur les serveurs IIS : Vulnérabilités IIS2Bleed et NemesIIS

Des acteurs malveillants scannent activement les serveurs Internet Information Services (IIS) pour exploiter des failles récemment corrigées. La situation est critique, notamment avec l'émergence de la vulnérabilité **IIS2Bleed** et l'exploitation massive de la faille **NemesIIS**.

**Points clés :**
*   **IIS2Bleed :** Des tentatives de sondage ont été détectées à l'échelle mondiale (États-Unis, Corée, Allemagne, etc.) via des honeypots. Bien que l'exploitation nécessite des conditions préalables spécifiques, elle permet d'extraire des secrets cryptographiques (`machineKey`) pouvant mener à une exécution de code à distance (RCE).
*   **NemesIIS :** Cette faille fait l'objet d'une campagne d'exploitation intensive ayant déjà impacté plus de 3 200 serveurs à travers près de 3 000 organisations.

**Vulnérabilités identifiées :**
*   **CVE-2026-145705 (IIS2Bleed) :** Score CVSS 7.5. Vulnérabilité de lecture hors limites dans le pilote `HTTP.sys` de Windows.
*   **CVE-2026-142748 (NemesIIS) :** Score CVSS 9.8. Faille critique affectant ASP.NET.
*   **CVE-2026-105519 :** Score CVSS 8.1. Vulnérabilité IIS sous exploitation active.

**Recommandations :**
*   **Appliquer les correctifs immédiatement :** Déployer prioritairement les mises à jour de sécurité Windows de décembre 2026, en particulier sur les serveurs IIS exposés sur Internet.
*   **Audit de configuration :** Vérifier les paramètres des serveurs IIS, notamment l'utilisation des clés `machineKey` dans les fichiers `web.config` et la désactivation des fonctionnalités inutilisées (HTTP/2 ou HTTP/3 si non strictement nécessaires).
*   **Surveillance :** Renforcer la surveillance des logs pour détecter toute tentative de lecture anormale des fichiers `web.config` ou d'exploitation de modules ASP.NET.

---
[Source](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html){:target="_blank"}
