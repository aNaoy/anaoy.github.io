---
title: '⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing and More'
date: 2026-12-21
permalink: /posts/2026/12/21/recap-wechat-0-click-microsoft-365-spoofing-redis-hack-ai-passcode-guessing-and-more/
tags:
- veille-cyber
- hackernews
---
# Panorama des menaces : Vulnérabilités critiques et campagnes d'attaques récentes

Cette semaine a été marquée par une recrudescence d'attaques exploitant des vecteurs variés, allant de failles logicielles anciennes à l'ingénierie sociale assistée par l'IA.

### Points clés
*   **Espionnage et IA :** Des acteurs mercenaires utilisent des LLM pour assister le développement de malwares et des frameworks offensifs autonomes (comme ARTEX).
*   **Ingénierie sociale :** Des campagnes de recrutement frauduleuses (fake job interviews) sont utilisées pour infecter les terminaux des développeurs et s'introduire dans les infrastructures d'entreprises (ex: 1Password).
*   **Transition post-quantique :** Les géants de la tech (GitHub, GitLab, Microsoft, Binance) accélèrent massivement l'adoption de protocoles cryptographiques résistants au quantique pour sécuriser les accès SSH et les transactions.

### Vulnérabilités majeures
*   **CVE-2026-127507 (Oracle24Shell) :** Faille critique présente depuis 2002 dans Oracle Database, permettant l'exécution de code à distance (RCE) sans authentification.
*   **CVE-2026-131524 :** Vulnérabilité RCE activement exploitée sur Cisco ASA et FTD (score CVSS 10.0).
*   **Exploit BADFRIEND :** Chaîne de 6 vulnérabilités "0-click" ciblant l'application WeChat sur Android, attribuée à la société Candiru.

### Recommandations
1.  **Correctifs urgents :** Prioriser la mise à jour des systèmes Oracle Database et des appliances Cisco ASA/FTD.
2.  **Sécurisation des processus CI/CD :** Auditer les accès GitHub/GitLab et limiter l'usage de jetons OAuth. Se méfier des demandes de téléchargement de dépôts dans le cadre de processus de recrutement.
3.  **Hygienè des accès :** Désactiver l'authentification de base (Basic Auth) pour SMTP AUTH dans Microsoft 365, conformément aux recommandations de Microsoft.
4.  **Sensibilisation :** Alerter les équipes de développement sur les risques liés aux "pull requests" malveillants provenant de comptes inconnus.
5.  **Audit des terminaux :** Surveiller les comportements anormaux sur les appareils mobiles (particulièrement Android) face aux malwares de type RAT (Remote Access Trojan).

---
[Source](https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html){:target="_blank"}
