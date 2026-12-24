---
title: 'ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet and 17 More Stories'
date: 2026-12-24
permalink: /posts/2026/12/24/threatsday-signal-tip-line-hijack-malicious-ai-model-repo-83-country-botnet-and-17-more-stories/
tags:
- veille-cyber
- hackernews
---
### Panorama des menaces cyber : fin d'année 2026

L'actualité cybersécurité récente est marquée par une recrudescence d'attaques exploitant l'IA, des campagnes de phishing sophistiquées et des compromissions de la chaîne d'approvisionnement logicielle.

**Points clés :**
*   **Alerte gouvernementale :** L'Australie place plusieurs services publics en "confinement cyber" pendant les fêtes pour réduire la surface d'exposition.
*   **Espionnage ciblé :** La ligne de signalement sécurisée du site *The Intercept* a été piratée, vraisemblablement par des acteurs étatiques chinois, pour identifier des sources et collecter des renseignements.
*   **Botnets et infrastructure :** Un réseau de 2 720 appareils Android et boîtiers TV infectés (botnet *MOTT.ADB*) est utilisé pour des attaques DDoS à l'échelle mondiale.
*   **Démantèlement :** Une opération internationale a permis de saisir les infrastructures du groupe *Chaos* (lié à *BlackSuit/Royal*), responsable de plus de 370 millions de dollars de dommages.
*   **Intelligence Artificielle :** Utilisation croissante de cadres d'exploitation « agentiques » (comme *Oktos*) et empoisonnement de modèles sur Hugging Face (ex: *AmbreAi/Qwen4*) pour injecter des malwares via des agents IA.

**Vulnérabilités majeures :**
*   **CVE-2024-23497 (Score CVSS 9.3) :** Faille "Etherscape" permettant une évasion de machine virtuelle (VM) vers le noyau de l'hôte via les pilotes de cartes réseau Intel.
*   **CVE-2026-127225 & 127226 :** Vulnérabilités critiques dans l'application *Govee Home* permettant la prise de contrôle totale de comptes utilisateur.

**Recommandations :**
1.  **Réduction de la surface d'attaque :** Déconnecter les systèmes non essentiels ou sans responsable identifié, particulièrement durant les périodes de faible activité (fêtes, week-ends).
2.  **Sécurité logicielle :** Vérifier systématiquement les commandes d'installation copiées depuis le web. Des campagnes de type "ClickFix" et "InstallFix" manipulent le SEO pour inciter les développeurs à exécuter des scripts malveillants à la place des outils légitimes (ex: outils CLI pour IA).
3.  **Gestion des secrets :** Révoquer immédiatement les clés API stockées sur des services tiers (type *PromptLayer*) en cas de compromission et auditer les permissions accordées aux comptes de service.
4.  **Vigilance IA :** Ne pas exécuter aveuglément les instructions ou les modèles provenant de dépôts publics non vérifiés sur Hugging Face ou PyPI, car les injections de prompt peuvent désormais déclencher des téléchargements de malwares (ex: mineurs de cryptomonnaie, infostealers).

---
[Source](https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html){:target="_blank"}
