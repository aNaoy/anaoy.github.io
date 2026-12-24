---
title: 'Detecting OS vulnerabilities: the problems we faced and how we solved them in Kaspersky VM'
date: 2026-12-24
permalink: /posts/2026/12/24/detecting-os-vulnerabilities-the-problems-we-faced-and-how-we-solved-them-in-kaspersky-vm/
tags:
- veille-cyber
- securelist
---
### Défis et solutions pour la détection des vulnérabilités OS

La détection automatisée des vulnérabilités au niveau du système d'exploitation se heurte à une réalité complexe : la fragmentation des données, les incohérences de formatage entre les éditeurs et l'imprécision des bases de connaissances (MSRC, BDU). L'approche naïve consistant à comparer simplement les versions logicielles génère un nombre important de faux positifs.

#### Points clés
*   **Complexité Windows :** L'absence de source unique pour les mises à jour (KB) oblige à agréger des données disparates (registre, API Windows Update, logs). De plus, la nature cumulative des correctifs nécessite une cartographie complexe des dépendances pour éviter de signaler une vulnérabilité corrigée par une mise à jour plus récente.
*   **Complexité Linux :** L'utilisation du format OVAL, bien que standardisée, varie selon les distributions. De nombreuses règles de détection sont conçues pour être exécutées localement sur la cible, ce qui complexifie l'analyse statique déportée.
*   **Normalisation indispensable :** La réussite de la détection repose sur la création d'une couche de normalisation des noms de produits et des attributs de paquets (notamment pour gérer les systèmes modulaires RPM comme la `modularity_label`).

#### Vulnérabilités mentionnées
*   **CVE-2025-21204 :** Exemple cité illustrant que la remédiation ne se limite pas à une mise à jour, mais nécessite parfois des configurations manuelles spécifiques (ex: permissions de dossiers).
*   **BDU:2015-12128 :** Exemple illustrant l'imprécision des bases de données de vulnérabilités, rendant l'automatisation difficile sans recoupement avec les données du fournisseur.

#### Recommandations pour une détection robuste
1.  **Collecte multi-sources :** Ne pas se fier à un seul indicateur ; croiser les inventaires (système, API, logs).
2.  **Chaînage logique :** Construire des arbres de dépendances pour les mises à jour (superseding updates) afin de valider si un correctif remplace effectivement les versions précédentes.
3.  **Analyse des remédiations :** Utiliser des outils d'IA ou des scripts d'analyse pour distinguer les mesures de réduction de risques facultatives des actions de correction obligatoires.
4.  **Normalisation propriétaire :** Mettre en place une base de données de référence normalisée des versions et des produits pour pallier les erreurs de nomenclature des éditeurs.
5.  **Traitement spécifique des noyaux (Linux) :** Ciblez le noyau principal pour l'évaluation de la vulnérabilité et gérez les paquets modulaires en tant qu'entités distinctes pour éviter les faux positifs liés aux flux de versions parallèles.

---
[Source](https://securelist.com/operation-system-vulnerability-management/122477/){:target="_blank"}
