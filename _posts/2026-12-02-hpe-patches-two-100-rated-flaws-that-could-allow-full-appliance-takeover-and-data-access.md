---
title: 'HPE Patches Two 10.0-Rated Flaws That Could Allow Full Appliance Takeover and Data Access'
date: 2026-12-02
permalink: /posts/2026/12/02/hpe-patches-two-100-rated-flaws-that-could-allow-full-appliance-takeover-and-data-access/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités critiques chez HPE Networking Central On-Premises

HPE a publié des correctifs pour une série de vulnérabilités critiques affectant sa solution **Networking Central On-Premises (COP)**, versions 2.5.8.12 et antérieures. Ces failles, découvertes en interne, exposent les systèmes à des risques de prise de contrôle totale et d'accès non autorisé aux données.

**Points clés :**
*   **Impact :** Risque élevé de compromission complète de l'appliance, vol ou modification de données, et exécution de commandes arbitraires.
*   **Version corrigée :** Les correctifs sont disponibles dans la version **2.5.8.13**.
*   **Exploitation :** Aucune preuve d'exploitation active n'a été constatée à ce jour, mais la criticité des failles impose une mise à jour urgente.

**Vulnérabilités majeures (Sélection) :**
*   **CVE-2026-137285 (Score 10.0) :** Identifiants codés en dur permettant un accès SSH administratif complet.
*   **CVE-2026-137286 (Score 10.0) :** Identifiants codés en dur permettant l'accès/modification de données sensibles.
*   **CVE-2026-137287 / CVE-2026-137288 (Score 9.9) :** Élévation de privilèges et injection de commandes.
*   **CVE-2026-137289 (Score 9.8) :** Désérialisation non sécurisée contournant l'authentification.
*   *(Plusieurs autres vulnérabilités avec des scores entre 9.0 et 9.6 concernant le contournement d'authentification, le SSRF et le CSRF).*

**Recommandations :**
1.  **Mise à jour immédiate :** Appliquer la mise à jour vers la version 2.5.8.13 sans délai.
2.  **Segmentation réseau :** Restreindre l'accès aux interfaces CLI et web via des segments VLAN dédiés (couche 2).
3.  **Filtrage :** Appliquer des politiques de pare-feu strictes (couche 3 et plus) pour limiter l'exposition des interfaces de gestion.
4.  **Audit :** Mettre en place des contrôles de journalisation et d'activité utilisateur pour détecter tout comportement suspect.

---
[Source](https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html){:target="_blank"}
