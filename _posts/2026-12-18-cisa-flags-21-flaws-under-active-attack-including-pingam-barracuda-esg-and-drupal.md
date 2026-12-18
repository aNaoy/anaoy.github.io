---
title: 'CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal'
date: 2026-12-18
permalink: /posts/2026/12/18/cisa-flags-21-flaws-under-active-attack-including-pingam-barracuda-esg-and-drupal/
tags:
- veille-cyber
- hackernews
---
### CISA : Intensification des menaces et ajout de vulnérabilités critiques au catalogue KEV

L'agence américaine CISA a récemment mis à jour son catalogue des vulnérabilités exploitées (KEV) en y ajoutant 21 failles de sécurité activement utilisées par des acteurs malveillants, notamment dans le cadre de campagnes automatisées assistées par IA et de logiciels espions sophistiqués.

**Points clés :**
*   **Expansion des menaces :** En plus des failles classiques, la CISA souligne une utilisation accrue de l'IA pour automatiser la reconnaissance et l'exploitation des systèmes, permettant aux attaquants de pivoter vers des réseaux internes.
*   **Enquête sur les mercenaires numériques :** Des rapports révèlent que la société américaine Kryptos Logic aurait fourni des exploits « zéro-day » à Intellexa (créateur du spyware Predator), facilitant le ciblage de journalistes et d'activistes politiques.
*   **Obligation de remédiation :** Les agences fédérales américaines (FCEB) ont pour directive de corriger les failles identifiées avant le 20 décembre 2026.

**Vulnérabilités critiques nouvellement listées :**
*   **Ping Identity PingAM (CVE-2026-133146, score 9.5) :** Problème d'entrée non autorisée permettant l'usurpation d'identités réservées et une élévation de privilèges.
*   **Barracuda Email Security Gateway (CVE-2026-151754, score 9.2) :** Injection de commandes système via l'interface web, permettant à un attaquant distant non authentifié d'obtenir un accès root complet.
*   **Drupal Core JSON:API (CVE-2026-154269, score 5.3) :** Défaut d'autorisation permettant la divulgation d'informations normalement restreintes.

**Autres failles notables ajoutées au catalogue :**
*   **Apple :** CVE-2022-32793 (GPU Drivers), CVE-2022-26771 (IOSurfaceAccelerator).
*   **Google Chromium :** CVE-2024-3157 (Compositing/Sandbox escape).
*   **Logiciels d'entreprise :** CVE-2025-46337 (ADOdb SQLi), CVE-2026-58072/73 (Veeam), CVE-2025-4123 (Grafana), CVE-2024-37152 (Argo CD).

**Recommandations :**
1.  **Mise à jour immédiate :** Appliquer les correctifs de sécurité fournis par les éditeurs pour tous les produits mentionnés, en priorité sur les systèmes exposés à Internet.
2.  **Audit des accès :** Vérifier les configurations des passerelles de messagerie et des systèmes de gestion d'identité (IAM) pour détecter toute activité suspecte ou compte créé illégitimement.
3.  **Surveillance active :** Porter une attention particulière aux environnements utilisant des modules web services (ex: GraphQL) et s'assurer que leurs dépendances sont à jour.
4.  **Réduction de la surface d'attaque :** Limiter l'exposition des interfaces d'administration sur le réseau public et désactiver les fonctionnalités inutilisées.

---
[Source](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html){:target="_blank"}
