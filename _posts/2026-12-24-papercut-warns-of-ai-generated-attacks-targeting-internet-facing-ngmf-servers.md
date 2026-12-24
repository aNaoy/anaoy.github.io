---
title: 'PaperCut Warns of AI-Generated Attacks Targeting Internet-Facing NG/MF Servers'
date: 2026-12-24
permalink: /posts/2026/12/24/papercut-warns-of-ai-generated-attacks-targeting-internet-facing-ngmf-servers/
tags:
- veille-cyber
- hackernews
---
### Exploitation active de vulnérabilités zéro-day dans PaperCut NG/MF

PaperCut a alerté ses utilisateurs sur l'exploitation active de failles de sécurité dans ses serveurs de gestion d'impression NG/MF accessibles via Internet. Ces attaques, facilitées par l'utilisation de l'intelligence artificielle pour concevoir des chaînes d'exploitation complexes, visent particulièrement les serveurs exposés publiquement.

**Points clés :**
* **Attaques assistées par l'IA :** Les attaquants utilisent des modèles d'IA pour identifier et reproduire des vulnérabilités, rendant l'exploitation plus rapide et plus sophistiquée.
* **Complexité :** L'attaque repose sur une chaîne de plusieurs vulnérabilités non corrigées.
* **Vulnérabilités :** Les identifiants CVE n'ont pas encore été divulgués par l'éditeur.
* **Ciblage :** Les serveurs accessibles sur Internet sont les principales cibles. Les versions antérieures à la version 25 ne sont pas éligibles aux correctifs et nécessitent une mise à niveau complète vers la branche 26.
* **Contexte :** Cette campagne survient après une précédente vague d'attaques utilisant l'IA en septembre 2026 (impliquant les CVE-2026-81578 et CVE-2026-82078).

**Recommandations immédiates :**
* **Isolation :** Bloquer l'accès public aux serveurs affectés (y compris via des serveurs mandataires inversés) jusqu'à l'application des correctifs.
* **Surveillance des indicateurs de compromission :** Rechercher des comptes administrateurs inconnus, des modifications suspectes dans le dossier `[install dir]/server/lib-ext/`, des redémarrages inexpliqués ou des journaux (`server.log`) altérés.
* **Mise à jour :** Installer les correctifs prévus dans les versions 26.0.8 et 25.0.15 dès leur disponibilité.
* **Migration :** Les utilisateurs des versions 24 ou antérieures doivent impérativement migrer vers la version 26 pour garantir la prise en charge des correctifs de sécurité.

---
[Source](https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html){:target="_blank"}
