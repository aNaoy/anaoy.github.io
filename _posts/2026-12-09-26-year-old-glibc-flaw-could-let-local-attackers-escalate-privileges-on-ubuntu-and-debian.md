---
title: '26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian'
date: 2026-12-09
permalink: /posts/2026/12/09/26-year-old-glibc-flaw-could-let-local-attackers-escalate-privileges-on-ubuntu-and-debian/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans glibc : Escalade de privilèges vieille de 26 ans

Une faille de sécurité majeure, présente depuis 2000, a été identifiée dans la bibliothèque standard GNU C (glibc). Elle permet à un utilisateur local d'obtenir des privilèges élevés en manipulant la variable d'environnement `OUTPUT_CHARSET`.

**Points clés :**
* **Nature de la faille :** La bibliothèque glibc ne supprime pas correctement la variable `OUTPUT_CHARSET` lors de l'exécution de programmes en mode sécurisé (`AT_SECURE`), notamment les binaires *setuid*.
* **Impact :** Un attaquant local peut injecter des chaînes de caractères spécifiques (via un encodage non compatible ASCII) pour provoquer une vulnérabilité de type "format string" lors de l'affichage de messages traduits, permettant une potentielle escalade de privilèges.
* **Contexte :** Le problème affecte les versions de glibc de 2.2 à 2.44. Aucune exploitation active n'a été signalée à ce jour.

**Vulnérabilités identifiées :**
* **CVE-2026-136270 (Score CVSS 7.8) :** La faille principale permettant l'escalade de privilèges via `OUTPUT_CHARSET`.
* **Autres vulnérabilités publiées :**
    * **CVE-2026-146837 (Score 7.0) :** Manipulation du chemin des catalogues de messages via `LANG` et `catopen()`.
    * **CVE-2026-146838 (Score 7.4) :** Dépassement de tampon lors de la conversion de caractères larges.
    * **CVE-2026-145112 (Score 3.7) :** Double libération mémoire (*double free*) dans le code des expressions régulières.

**Recommandations :**
* **Mise à jour immédiate :** Appliquer les correctifs fournis par les distributions Linux (Ubuntu et Debian ont déjà publié des versions corrigées de `libc6`).
* **Redémarrage :** Il est impératif de redémarrer le système après la mise à jour pour que les processus en cours chargent la nouvelle version corrigée de la bibliothèque.
* **Mesures d'atténuation :** Pour les systèmes ne pouvant être mis à jour, isoler les tâches non fiables dans des conteneurs ou machines virtuelles dépourvus de binaires *setuid*.

---
[Source](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html){:target="_blank"}
