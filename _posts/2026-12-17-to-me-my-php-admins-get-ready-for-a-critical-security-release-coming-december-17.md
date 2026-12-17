---
title: 'To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17'
date: 2026-12-17
permalink: /posts/2026/12/17/to-me-my-php-admins-get-ready-for-a-critical-security-release-coming-december-17/
tags:
- veille-cyber
- hackernews
---
### Alerte de sécurité critique pour PHP : Mise à jour imminente

La fondation PHP a annoncé le déploiement d'une mise à jour de sécurité critique prévue pour le **17 décembre 2026**, entre 14h00 et 14h30 UTC. Cette mise à jour concerne toutes les versions de PHP actuellement supportées. Bien que la sévérité soit classée « critique », les vulnérabilités identifiées nécessitent généralement des configurations spécifiques ou peu communes pour être exploitées.

**Points clés :**
* Les correctifs font partie du cycle de maintenance régulier de PHP.
* Cette annonce survient peu après une série de patchs correctifs publiés en novembre.

**Vulnérabilités récentes (rappel) :**
* **CVE-2026-115560 :** Permet l'exécution de code à distance (RCE) via la fonctionnalité de progression de téléversement de session (*session upload progress*). Un attaquant peut injecter des données arbitraires dans le stockage de sessions.
* **CVE-2026-129289 :** Une faille de type *request smuggling* vieille d'une décennie dans PHP-FPM. Elle permet à un attaquant non authentifié de transformer des données HTTP non traitées en requêtes FastCGI non autorisées, conduisant à une exécution de code à distance.

**Recommandations :**
* Préparer les environnements de production pour une mise à jour rapide dès la disponibilité du correctif le 17 décembre.
* Auditer les configurations actuelles pour identifier si des paramètres non standards sont utilisés, augmentant ainsi l'exposition aux risques.
* Maintenir une veille sur les notes de version officielles de PHP pour appliquer les correctifs dès leur publication.

---
[Source](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html){:target="_blank"}
