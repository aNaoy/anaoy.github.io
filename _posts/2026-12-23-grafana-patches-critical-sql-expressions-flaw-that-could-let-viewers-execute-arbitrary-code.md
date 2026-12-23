---
title: 'Grafana Patches Critical SQL Expressions Flaw That Could Let Viewers Execute Arbitrary Code'
date: 2026-12-23
permalink: /posts/2026/12/23/grafana-patches-critical-sql-expressions-flaw-that-could-let-viewers-execute-arbitrary-code/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans Grafana : Risque d'exécution de code arbitraire

Une faille de sécurité majeure a été identifiée dans la fonctionnalité "SQL Expressions" de Grafana. Cette vulnérabilité permet à un utilisateur disposant du rôle "Viewer" (y compris les utilisateurs anonymes) de provoquer un plantage du serveur ou d'exécuter du code arbitraire avec les privilèges du processus Grafana via une requête SQL spécifiquement conçue.

**Points clés :**
*   **Nature de la faille :** Condition de concurrence (race condition) dans le traitement des expressions SQL sur le serveur.
*   **Impact :** Corruption de la mémoire serveur pouvant mener à une exécution de code distant.
*   **Accessibilité :** Exploitable par tout utilisateur ayant un accès de lecture (Viewer), y compris via des accès anonymes activés.
*   **Contexte :** La fonctionnalité est activée par défaut depuis la version 13.1.0.

**Vulnérabilité identifiée :**
*   **CVE-2026-142621** (Score CVSS : 9.2)

**Recommandations :**
*   **Mise à jour :** Appliquer immédiatement les correctifs fournis par Grafana Labs pour les versions concernées.
*   **Contournement :** Si une mise à jour immédiate est impossible, désactivez la fonctionnalité en modifiant le fichier de configuration de l'instance :
    ```ini
    [feature_toggles]
    sqlExpressions = false
    ```
*   **Vérification :** Évaluer l'impact de la désactivation sur vos tableaux de bord, alertes et règles d'enregistrement avant d'appliquer le contournement.
*   **Maintenance :** Migrer vers les branches supportées, les versions 12.1, 12.2 et 12.3 n'étant plus maintenues.

---
[Source](https://thehackernews.com/2026/12/grafana-patches-critical-sql.html){:target="_blank"}
