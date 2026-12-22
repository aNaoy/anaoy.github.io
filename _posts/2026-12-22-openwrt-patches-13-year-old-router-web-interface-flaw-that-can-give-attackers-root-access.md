---
title: 'OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access'
date: 2026-12-22
permalink: /posts/2026/12/22/openwrt-patches-13-year-old-router-web-interface-flaw-that-can-give-attackers-root-access/
tags:
- veille-cyber
- hackernews
---
### Faille critique d'exécution de code dans OpenWrt

Une vulnérabilité critique, présente depuis 2013 dans le serveur web `uhttpd`, permet à un attaquant non authentifié d'exécuter des commandes avec les privilèges **root** sur les routeurs OpenWrt.

**Points clés :**
* **Nature de la faille :** Corruption de mémoire causée par une gestion inadéquate des requêtes imbriquées sur le point de terminaison `/ubus`.
* **Portée :** Toutes les versions d'OpenWrt utilisant `uhttpd-mod-ubus` sont potentiellement vulnérables.
* **Impact :** Accès root complet. Bien que l'interface soit généralement bloquée depuis Internet par le pare-feu, les attaquants présents sur le réseau local ou un réseau autorisé peuvent exploiter cette brèche.
* **Gravité :** Évaluée à 9.8/10 sur l'échelle CVSS.

**Vulnérabilités identifiées :**
* **GHSA-788h-w5m4-j5xv :** Faille d'exécution de code à distance (RCE) via `uhttpd`. (Aucun CVE assigné à ce jour).
* **Autres failles corrigées dans la même mise à jour :** Une vulnérabilité de déni de service (score 7.5) et une lecture de mémoire excessive (score 3.7).

**Recommandations :**
1. **Mise à jour immédiate :** Passer à la version **OpenWrt 25.12.7** ou ultérieure. Pour ceux qui compilent leurs propres images, utiliser le paquet `uhttpd` version 2026.11.05~93b05e0b ou supérieure.
2. **Mesures de contournement (si l'upgrade est impossible) :**
    * Restreindre l'accès à l'interface web (LuCI) aux seuls périphériques ou réseaux de confiance via des règles de pare-feu.
    * Désactiver le service `uhttpd` et privilégier l'administration du routeur via SSH.
3. **Migration :** Les utilisateurs des versions obsolètes (24.10 et antérieures) sont fortement encouragés à migrer vers la branche 25.12 pour bénéficier des correctifs de sécurité.

---
[Source](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html){:target="_blank"}
