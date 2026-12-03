---
title: 'Critical JetBrains TeamCity Flaw Lets Attackers Hijack Build Agents Without Authentication'
date: 2026-12-03
permalink: /posts/2026/12/03/critical-jetbrains-teamcity-flaw-lets-attackers-hijack-build-agents-without-authentication/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans JetBrains TeamCity : risque de détournement d'agents de build

Une faille de sécurité majeure affecte les installations sur site (on-premises) de JetBrains TeamCity, permettant à un attaquant non authentifié de prendre le contrôle d'agents de build autorisés.

**Points clés :**
* **Impact :** Un attaquant peut usurper l'identité d'un agent de build légitime, intercepter des builds, voler des secrets d'identification, manipuler des résultats ou publier des artefacts corrompus.
* **Gravité :** Score CVSS de 9.1/10.
* **Exploitation :** Aucune authentification n'est requise ; il suffit d'accéder au serveur TeamCity via HTTP(S). Aucune preuve d'exploitation active n'a été recensée à ce jour.
* **Périmètre :** Toutes les versions sur site de TeamCity sont concernées.

**Vulnérabilité :**
* **CVE-2026-136858** : Permet le contournement de l'authentification et l'usurpation d'agents de build.

**Recommandations :**
* **Mise à jour :** Appliquer immédiatement les correctifs en passant aux versions 2026.1.7, 2026.2.3 ou 2026.3.
* **Plugin de sécurité :** Pour les serveurs ne pouvant être redémarrés, installer le plugin de patch de sécurité (disponible pour les versions 2021.2 et ultérieures).
* **Mitigation réseau :** Configurer un reverse proxy pour restreindre l'accès au chemin `/app/agents` et ses sous-répertoires uniquement aux adresses IP sources légitimes des agents de build.
* **Utilisateurs Cloud :** Aucune action n'est nécessaire, car les environnements JetBrains Cloud ne sont pas impactés.

---
[Source](https://thehackernews.com/2026/12/critical-jetbrains-teamcity-flaw-lets.html){:target="_blank"}
