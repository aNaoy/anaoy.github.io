---
title: 'Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages'
date: 2026-12-21
permalink: /posts/2026/12/21/researcher-chains-rcs-attachment-flaw-to-zero-click-code-execution-in-google-messages/
tags:
- veille-cyber
- hackernews
---
### Exécution de code à distance sans interaction sur Google Messages

Une vulnérabilité critique dans Google Messages permettait l'exécution de code native (RCE) à distance sur les appareils Android sans aucune interaction de l'utilisateur (« zero-click »). Cette attaque repose sur une chaîne d'exploitation tirant parti du traitement automatique des pièces jointes RCS.

**Points clés :**
*   **Vecteur d'attaque :** L'application télécharge automatiquement les pièces jointes RCS en arrière-plan. Un attaquant peut injecter des fichiers malveillants directement dans le stockage privé de l'application via une faille de traversée de chemin.
*   **Mécanisme :** En remplaçant des fichiers de configuration internes utilisés pour la détection de spam, l'attaquant force l'application à charger son propre code lors du prochain démarrage. Ce code exploite ensuite une corruption de mémoire (heap) pour exécuter une charge utile native.
*   **État :** Bien que l'exploit soit complexe et dépendant de la version de l'application, il permettait une persistance sous forme de porte dérobée jusqu'à ce que les données de l'application soient effacées. 
*   **Aucun CVE attribué :** Aucune identification officielle n'a été communiquée par Google ou les bases de données publiques à ce jour.

**Vulnérabilités identifiées :**
*   **Traversée de chemin (Path Traversal) :** Permettait d'écrire des fichiers hors du répertoire prévu via des noms de fichiers manipulés (ex: `../`).
*   **Corruption de mémoire :** Utilisation d'une faille de corruption de tas pour hijacker des pointeurs de fonction (vtable) et exécuter du code natif.
*   **Détournement de configuration :** Exploitation de la logique de chargement des composants de filtrage de spam.

**Recommandations :**
*   **Mise à jour immédiate :** Google a corrigé les vecteurs d'entrée de cette chaîne dans les versions récentes de Google Messages. Il est impératif de s'assurer que l'application est à jour via le Google Play Store.
*   **Activation des mises à jour automatiques :** Comme les correctifs sont déployés au niveau de l'application et non via une mise à jour globale du système Android, le maintien de l'application à jour via les processus automatiques du Play Store est la seule protection efficace.

---
[Source](https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html){:target="_blank"}
