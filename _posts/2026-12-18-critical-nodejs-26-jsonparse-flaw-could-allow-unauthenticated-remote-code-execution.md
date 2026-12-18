---
title: 'Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution'
date: 2026-12-18
permalink: /posts/2026/12/18/critical-nodejs-26-jsonparse-flaw-could-allow-unauthenticated-remote-code-execution/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique d'exécution de code à distance dans Node.js

Une faille critique de corruption mémoire (type *use-after-free*) a été identifiée dans la fonction `JSON.parse()` du moteur V8 intégré à Node.js, exposant les serveurs à un risque d'exécution de code à distance (RCE) ou à un déni de service (plantage).

**Points clés :**
* **Nature du problème :** Le traitement de documents JSON profondément imbriqués et malformés corrompt l'état interne de la mémoire du moteur V8.
* **Impact :** Un attaquant non authentifié peut provoquer un plantage immédiat ou, dans certaines configurations spécifiques, exécuter du code arbitraire sur le serveur.
* **Conditions d'exploitation :** L'exploit nécessite une application traitant directement les requêtes HTTP (sans proxy inverse comme Nginx devant, qui pourrait bloquer les vecteurs d'attaque).
* **CVE :** [CVE-2026-143945](https://www.cve.org/CVERecord?id=CVE-2026-143945) (Score CVSS : 9.8/10).

**Versions concernées :**
* **Node.js 26 :** Toutes les versions antérieures à la 26.15.1.
* **Node.js 27 (alpha) :** Versions jusqu'à 27.0.0-alpha.0.3.0.
* **Note :** Les versions 22 et 24 ne sont pas impactées.

**Recommandations :**
* **Mise à jour immédiate :** Passer à la version **26.15.1** (ou supérieure) pour la branche 26, et à la version **27.0.0-alpha.0.4.0** pour la branche 27.
* **Redémarrage :** Le simple déploiement du correctif est insuffisant ; tous les processus Node.js en cours d'exécution, y compris ceux au sein de conteneurs, doivent être redémarrés.
* **Audit :** Vérifier les versions installées via la commande `node --version` sur tous les serveurs et environnements de production.

---
[Source](https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html){:target="_blank"}
