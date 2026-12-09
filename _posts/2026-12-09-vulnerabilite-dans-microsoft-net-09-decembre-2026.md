---
title: 'Vulnérabilité dans Microsoft .NET (09 décembre 2026)'
date: 2026-12-09
permalink: /posts/2026/12/09/vulnerabilite-dans-microsoft-net-09-decembre-2026/
tags:
- veille-cyber
- certfr
---
### Vulnérabilité critique "NemesIIS" dans Microsoft .NET

Une faille de sécurité critique, nommée **NemesIIS**, affecte le cadriciel Microsoft .NET et permet à un attaquant non authentifié d'exécuter du code arbitraire à distance (RCE) sur des serveurs Windows utilisant ASP.NET. La vulnérabilité est activement exploitée et des preuves de concept sont publiquement disponibles.

**Vulnérabilité identifiée :**
*   **CVE-2026-142748** : Exécution de code arbitraire à distance.

**Points clés :**
*   **Systèmes impactés :** De nombreuses versions de .NET (3.5, 4.6.2, 4.7.x, 4.8, 4.8.1).
*   **Exploitation :** Possible dans les configurations par défaut. Bien que certaines contraintes techniques (validation ASP.NET, présence de fichiers spécifiques) soient nécessaires, l'exploitation est jugée sérieuse et activement constatée.
*   **Détection :** Des signatures Snort et Suricata sont disponibles via VulnCheck. Une analyse des journaux IIS utilisant l'expression régulière `(%E2%80%9[CD]|%EF%BC%82).*%E2%80%A[89]` permet d'identifier les tentatives d'exploitation.

**Recommandations :**
*   **Correction :** Appliquer les correctifs officiels fournis par Microsoft dans leur bulletin de sécurité dédié.
*   **Contournement temporaire :** En cas d'impossibilité d'appliquer le correctif immédiatement, ajouter la configuration suivante dans le fichier `web.config` pour renforcer la gestion des chemins d'accès :
    ```xml
    <runtime> 
        <AppContextSwitchOverrides value="Switch.System.IO.UseLegacyPathHandling=false" />
    </runtime>
    ```

---
[Source](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-020/){:target="_blank"}
