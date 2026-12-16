---
title: 'GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images'
date: 2026-12-16
permalink: /posts/2026/12/16/gitlab-patches-critical-exiftool-flaw-that-could-enable-code-execution-via-crafted-images/
tags:
- veille-cyber
- hackernews
---
### Correction critique de GitLab : Vulnérabilité d'exécution de code via ExifTool

GitLab a publié des mises à jour de sécurité pour ses éditions CE et EE afin de corriger une faille critique située dans la bibliothèque `Image::ExifTool`. Cette vulnérabilité permet à un attaquant d'exécuter du code Perl arbitraire via des métadonnées JSON malveillantes injectées dans des images.

**Points clés :**
*   Le problème survient lors de la copie de tags dans les métadonnées d'images (JPEG/TIFF).
*   La faille affecte les versions d'ExifTool comprises entre 13.20 et 13.67.
*   GitLab a mis à jour le composant intégré et renforcé les arguments de commande utilisés par l'outil.
*   Des outils de détection ont été mis à disposition pour surveiller les erreurs d'exécution Perl suspectes dans les logs "Workhorse".

**Vulnérabilité :**
*   **CVE-2026-151084** : Vulnérabilité d'exécution de code arbitraire via une évaluation non sécurisée de code Perl dans des objets JSON au sein des métadonnées d'images.

**Versions affectées :**
*   GitLab CE/EE : 18.7.x (avant 19.4.13), 19.5.x (avant 19.5.11) et 19.6.x (avant 19.6.4).

**Recommandations :**
*   **Mise à jour immédiate :** Passer aux versions patchées (19.6.4, 19.5.11 ou 19.4.13) pour les installations packagées et conteneurisées.
*   **Installations compilées manuellement :** Mettre à niveau GitLab et s'assurer que le système utilise **ExifTool version 13.68 ou supérieure**.
*   **Surveillance :** Utiliser les règles de détection publiées par GitLab pour identifier d'éventuelles tentatives d'exploitation dans les logs "Workhorse".

---
[Source](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html){:target="_blank"}
