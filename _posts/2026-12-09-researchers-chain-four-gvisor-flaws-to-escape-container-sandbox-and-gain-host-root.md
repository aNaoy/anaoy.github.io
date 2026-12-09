---
title: 'Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root'
date: 2026-12-09
permalink: /posts/2026/12/09/researchers-chain-four-gvisor-flaws-to-escape-container-sandbox-and-gain-host-root/
tags:
- veille-cyber
- hackernews
---
### Évasion de bac à sable gVisor : exécution de code root sur l'hôte

Des chercheurs de la plateforme Xint ont découvert une chaîne de quatre vulnérabilités critiques dans gVisor, le bac à sable (sandbox) open-source de Google. Cette faille permet à un conteneur non approuvé de s'échapper de son isolation et d'obtenir les privilèges root sur la machine hôte.

**Points clés :**
*   **Mécanisme d'attaque :** L'attaque exploite trois failles dans le composant `systrap` (interception des appels système) et une faille dans `DirectFS` (gestion des fichiers de l'hôte). En les combinant, il est possible d'accéder en lecture et écriture au disque racine de l'hôte sans configuration spécifique.
*   **Impact :** La vulnérabilité affecte les configurations par défaut de gVisor. Bien qu'aucune exploitation malveillante n'ait été signalée à ce jour, le risque concerne également les services cloud majeurs basés sur cette technologie, comme Google GKE Sandbox ou Cloud Run.
*   **Vulnérabilités :** Aucun identifiant CVE n'a encore été assigné publiquement, bien que la criticité de l'évasion réponde aux critères de l'organisation.
*   **État des correctifs :** Une nouvelle faille contournant partiellement le premier correctif de `DirectFS` est actuellement à l'étude.

**Versions affectées :**
*   `release-20261019.0` à `release-20261109.0`.

**Recommandations :**
*   **Mise à jour impérative :** Les opérateurs utilisant gVisor doivent mettre à jour leur installation vers la version **`release-20261130.0` ou une version ultérieure**.
*   **Composants :** La mise à jour doit inclure le binaire `runsc`, le `containerd shim` et les binaires associés.
*   **Vigilance :** Aucun contournement temporaire n'étant disponible, la mise à jour logicielle reste la seule solution pour bloquer cette chaîne d'attaques.

---
[Source](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html){:target="_blank"}
