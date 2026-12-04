---
title: 'GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers'
date: 2026-12-04
permalink: /posts/2026/12/04/github-commit-history-exposes-80409-espionage-commands-from-chinese-speaking-hackers/
tags:
- veille-cyber
- hackernews
---
### Opération ShadowCloud : L'espionnage via GitHub révélé par l'historique des commits

L'opération **ShadowCloud** est une campagne de cyberespionnage active depuis deux ans, ciblant des secteurs gouvernementaux, militaires et diplomatiques à travers 23 pays. Les attaquants, probablement basés en Chine, utilisent des dépôts GitHub publics comme serveurs de commande et de contrôle (C2) pour piloter les backdoors **GitDoor** et **GraphDoor**. L'analyse de l'historique des commits révèle plus de 80 000 commandes exécutées, transformant les dépôts en un journal détaillé des activités malveillantes.

**Points clés :**
* **Vecteur d'attaque :** Utilisation détournée de GitHub pour le pilotage d'implants et l'exfiltration de données (messageries, e-mails, identifiants).
* **Profil des attaquants :** Le rythme des opérations suit strictement le calendrier des jours fériés et les horaires de bureau de Pékin.
* **Diversification :** Des preuves suggèrent que le groupe teste GitLab comme canal de secours en cas de blocage de GitHub.
* **Volume :** 104 dépôts identifiés et 494 programmes Windows déployés, dont une majorité n'est pas détectée par les antivirus classiques (VirusTotal).

**Vulnérabilités :**
* **CVE-2026-42980 :** Exploitation du noyau Windows (n-day) pour laquelle un exploit a été déployé, illustrant l'utilisation d'outils de type "Proof of Concept" adaptés pour une exécution silencieuse à distance.

**Recommandations :**
* **Surveillance réseau :** Bloquer ou surveiller étroitement les accès aux dépôts de code publics (GitHub/GitLab) depuis les environnements critiques si cela n'est pas strictement nécessaire à l'activité métier.
* **Gestion des correctifs :** Appliquer rigoureusement les correctifs de sécurité (patching) pour limiter l'impact des vulnérabilités de type n-day, particulièrement celles affectant le noyau Windows.
* **Détection comportementale :** Mettre en place des outils EDR pour identifier l'exécution de scripts PowerShell suspects ou de programmes non référencés, surtout lorsqu'ils tentent d'interagir avec des services cloud tiers.
* **Audits de logs :** Analyser les flux de sortie vers les plateformes de développement pour détecter des connexions anormales provenant d'infrastructures internes vers des dépôts publics.

---
[Source](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html){:target="_blank"}
