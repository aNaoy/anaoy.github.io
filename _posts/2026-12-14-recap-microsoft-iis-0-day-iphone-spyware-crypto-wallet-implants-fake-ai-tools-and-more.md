---
title: '⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake AI Tools and More'
date: 2026-12-14
permalink: /posts/2026/12/14/recap-microsoft-iis-0-day-iphone-spyware-crypto-wallet-implants-fake-ai-tools-and-more/
tags:
- veille-cyber
- hackernews
---
### Panorama des menaces et vulnérabilités critiques : décembre 2026

Cette semaine a été marquée par une recrudescence d'attaques ciblant des vecteurs variés, allant de l'exploitation de failles zero-day dans des serveurs web à la compromission de la chaîne d'approvisionnement logicielle et de matériel physique.

#### Points clés
*   **Vagues d'exploitation Microsoft :** Des campagnes actives ciblent trois failles critiques, notamment des tentatives d'exploitation de type *zero-day*. Les payloads incluent des ransomwares, des mineurs de cryptomonnaies et des chevaux de Troie.
*   **Détournement d'outils d'IA :** Les agents d'IA (utilisés pour le développement) sont la cible de "prompt injections" et de "tool poisoning" visant à exfiltrer des données locales ou à installer des backdoors.
*   **Implantations matérielles :** Des portefeuilles physiques (Ledger, Trezor) distribués par des revendeurs non officiels ont été interceptés pour installer des implants malveillants visant à dérober les phrases de récupération.
*   **Espionnage et malwares persistants :** Utilisation de logiciels espions sophistiqués (Paragon) contre des figures politiques et découverte de malwares modulaires (ShadowWraith, LawfulRAT) permettant un accès à distance persistant.
*   **Attaques par chaîne d'approvisionnement :** Compromission de plugins tiers (OpenCart, Popup Maker) et de systèmes CI/CD (HashiCorp) pour injecter des scripts malveillants ou dérober des identifiants.

#### Vulnérabilités majeures (CVE)
*   **Microsoft :** CVE-2026-105519 (IIS), CVE-2026-145705 (IIS2Bleed), CVE-2026-142748 (NemesIIS).
*   **Vite :** CVE-2026-140097 (Score CVSS 9.1) : exploitation pour installer des backdoors sur des serveurs de développement.
*   **Apache HTTP Server :** CVE-2026-137827 (H2Oodwink).
*   **Linux Kernel :** CVE-2026-143532, CVE-2026-143204, CVE-2026-143466.
*   **Kubernetes :** CVE-2026-124275, CVE-2026-126533.

#### Recommandations
1.  **Priorité aux correctifs :** Appliquez immédiatement les patchs de sécurité, en commençant par les vulnérabilités Microsoft (NemesIIS et IIS2Bleed) et les failles Linux/Kubernetes identifiées.
2.  **Audit des accès IA :** Vérifiez les autorisations accordées aux agents d'IA et aux serveurs MCP. Restreignez l'accès aux données sensibles et surveillez les requêtes de configuration inhabituelles.
3.  **Sécurisation de la chaîne d'approvisionnement :** Auditez les plugins et extensions tiers utilisés. Évitez d'installer des outils provenant de sources non officielles ou via des méthodes de type "ClickFix" (copier-coller de commandes PowerShell).
4.  **Matériel :** N'achetez vos portefeuilles de cryptomonnaies que directement auprès des fabricants officiels pour éviter les risques d'implants physiques.
5.  **Mises à jour Ledger :** Pour les utilisateurs de portefeuilles Ledger, mettez à jour l'application Bitcoin vers la version 2.6.0 ou ultérieure pour corriger la faille sur les comptes Taproot.

---
[Source](https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html){:target="_blank"}
