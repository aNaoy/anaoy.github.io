---
title: 'Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day'
date: 2026-12-09
permalink: /posts/2026/12/09/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/
tags:
- veille-cyber
- krebs
---
### Patch Tuesday de décembre 2026 : Vague massive de correctifs et menaces zero-day

Microsoft a publié une mise à jour majeure corrigeant plus de 1 300 vulnérabilités, marquant l'un des déploiements de correctifs les plus volumineux de son histoire. Cette accélération du nombre de failles identifiées, portée par l'usage de l'intelligence artificielle, devient la nouvelle norme pour l'éditeur.

**Points clés :**
*   **Volume record :** Plus de 1 326 vulnérabilités traitées, dont 105 classées « critiques ».
*   **Exploitation active :** Plusieurs failles sont actuellement exploitées par des attaquants, nécessitant une attention immédiate.
*   **Obsolescence :** Exchange Server 2016 et 2019 ne recevront aucun correctif pour certaines failles, restant ainsi exposés en permanence.

**Vulnérabilités critiques identifiées :**
*   **CVE-2026-145693 (Zero-day) :** Faille XSS (Cross-Site Scripting) dans Outlook Web Access (OWA) permettant à un attaquant de lire ou d'envoyer des courriels au nom d'un utilisateur après l'affichage d'un message piégé.
*   **CVE-2026-139934 :** Vulnérabilité dans Azure API Management (score CVSS 9.8). Utilisée pour voler des identifiants API.
*   **CVE-2026-145705 (« iisbleed ») :** Faille affectant les serveurs Microsoft IIS, permettant l'extraction non autorisée de secrets sensibles, notamment le fichier `web.config`.
*   **CVE-2026-42897 :** Faille antérieure dans Exchange nécessitant une atténuation temporaire, car aucun correctif permanent n'est prévu.

**Recommandations :**
*   **Atténuation Exchange :** Réactiver manuellement l'atténuation recommandée pour CVE-2026-42897 si elle a été supprimée, tout en notant les effets secondaires possibles (problèmes d'affichage dans les calendriers et erreurs HTTP 500).
*   **Rotation des accès :** Pour les organisations utilisant Azure API Management, il est impératif d'effectuer une rotation immédiate des identifiants API.
*   **Sauvegarde :** Effectuer systématiquement une sauvegarde complète des systèmes et des données avant d'appliquer ce volume massif de correctifs.
*   **Priorisation :** Se concentrer en priorité sur les correctifs liés aux failles activement exploitées.

---
[Source](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/){:target="_blank"}
