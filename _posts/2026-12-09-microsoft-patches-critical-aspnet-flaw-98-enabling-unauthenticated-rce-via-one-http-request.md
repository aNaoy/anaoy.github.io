---
title: 'Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request'
date: 2026-12-09
permalink: /posts/2026/12/09/microsoft-patches-critical-aspnet-flaw-98-enabling-unauthenticated-rce-via-one-http-request/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique "NemesIIS" dans ASP.NET

Une faille critique identifiée dans le framework ASP.NET permet à un attaquant non authentifié d'exécuter du code à distance (RCE) sur des serveurs IIS vulnérables via une requête HTTP unique. Découverte par Searchlight Cyber avec l'assistance de modèles d'IA, cette vulnérabilité exploite une chaîne d'erreurs logiques incluant du parcours de répertoire et une injection lors de la compilation VB.NET.

**Points clés :**
*   **Vulnérabilité :** CVE-2026-142748 (Score CVSS : 9.8).
*   **Impact :** Exécution de code à distance avec les privilèges du processus de travail IIS.
*   **Produits affectés :** .NET Framework 3.5 et 4.6.2 à 4.8.1 (Windows Server 2016 à 2025, Windows 10/11). ASP.NET Core et .NET 5+ ne sont pas concernés.
*   **Conditions d'exploitation :** Nécessite la connaissance de la profondeur du répertoire du site (par défaut : 2) et la présence d'une page `.aspx` compressée prévisible.

**Recommandations :**
*   **Correctifs :** Installer immédiatement les dernières mises à jour de sécurité du .NET Framework et redémarrer les serveurs. Les administrateurs doivent vérifier l'installation des paquets de composants plutôt que se fier uniquement au KB.
*   **Conteneurs :** Les utilisateurs de conteneurs Windows doivent reconstruire et redéployer leurs images avec les versions corrigées.
*   **Mesures temporaires (si le patch est impossible) :**
    *   Désactiver le mode de gestion des chemins hérités en configurant `Switch.System.IO.UseLegacyPathHandling` sur `false`.
    *   Déployer des règles WAF (Azure WAF, Akamai) pour filtrer les requêtes malveillantes.
    *   Utiliser les détections réseau fournies par Corelight (Zeek/Suricata) pour surveiller toute tentative d'exploitation.

---
[Source](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html){:target="_blank"}
