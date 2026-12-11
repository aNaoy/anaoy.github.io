---
title: 'Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass'
date: 2026-12-11
permalink: /posts/2026/12/11/citrix-patches-six-critical-netscaler-flaws-that-could-allow-rce-and-authentication-bypass/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités critiques dans les produits Citrix NetScaler

Citrix a publié des correctifs de sécurité urgents pour corriger six failles critiques affectant les solutions NetScaler ADC, Gateway et Console. Ces vulnérabilités, découvertes grâce à de nouveaux outils d'analyse de code assistés par IA, exposent les systèmes à des risques élevés d'exécution de code à distance (RCE) et d'élévation de privilèges. Bien qu'aucune exploitation active ne soit constatée à ce jour, la criticité des failles impose une mise à jour immédiate.

**Points clés :**
* Les failles touchent principalement les composants de gestion, les serveurs virtuels de passerelle, l'équilibrage de charge et divers protocoles réseau.
* Les risques incluent l'accès non autorisé, le déni de service (DoS), la fuite d'informations et la prise de contrôle totale du système.
* Les correctifs renforcent également la posture de sécurité globale des équipements.

**Vulnérabilités identifiées :**

*   **CVE-2026-141110 (Score 9.4) :** Contournement de l'authentification permettant un accès non autorisé aux ressources restreintes (nécessite l'accès à l'IP de gestion).
*   **CVE-2026-141111 (Score 9.3) :** Dépassement de mémoire dans Gateway/AAA pouvant mener à une RCE ou un DoS.
*   **CVE-2026-141112 (Score 9.3) :** Dépassement de mémoire dans les serveurs virtuels de Load Balancing/Content Switching (RCE ou DoS).
*   **CVE-2026-141113 (Score 9.3) :** Problèmes de sécurité mémoire dans divers datapath (tunnels, NAT, DHCP, etc.) pouvant mener à une RCE ou une fuite d'informations.
*   **CVE-2026-141122 (Score 9.4) :** Dépassements de mémoire dans NetScaler Console (RCE ou DoS).
*   **CVE-2026-141123 (Score 9.4) :** Vulnérabilités d'injection dans NetScaler Console permettant une élévation de privilèges vers le compte root.

**Recommandations :**
* **Mise à jour immédiate :** Appliquer les correctifs vers les versions suivantes (ou supérieures) :
    * NetScaler ADC/Gateway 14.1-73.64 / 13.1-64.43.
    * NetScaler Console 14.1-74.36.
    * Versions FIPS/NDcPP : appliquer les correctifs spécifiques mentionnés pour ces branches (ex: 13.1-37.296 pour 13.1-FIPS/NDcPP).
* **Restrictions d'accès :** Limiter l'accès aux interfaces de gestion et aux serveurs NetScaler aux seules adresses IP de confiance.

---
[Source](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html){:target="_blank"}
