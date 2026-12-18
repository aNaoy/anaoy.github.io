---
title: 'Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors'
date: 2026-12-18
permalink: /posts/2026/12/18/suspected-iranian-hackers-use-fake-atlantic-council-and-cbs-news-sites-to-deliver-backdoors/
tags:
- veille-cyber
- hackernews
---
### Espionnage informatique : Une campagne iranienne cible les experts par de faux sites d'actualités

Une campagne d'espionnage attribuée à des acteurs iraniens cible des experts, des anciens fonctionnaires et des membres de think tanks en utilisant des sites contrefaits imitant l'Atlantic Council et CBS News. Cette opération exploite les habitudes professionnelles des victimes, telles que la planification de réunions, pour installer des portes dérobées sur macOS et Windows.

**Points clés** :
* **Méthodologie** : Utilisation de sites web frauduleux (ex: `meet.atlanticcouncil[.]co`) proposant une fausse vérification de sécurité (attaque de type *ClickFix*).
* **Vecteur d'infection** : La victime est incitée à copier-coller une commande dans le Terminal (macOS) ou à exécuter un script (Windows) pour télécharger une charge utile.
* **Logiciels malveillants** :
    * **macOS** : Utilisation de *RandApp*, qui installe une porte dérobée nommée *DotNetAgent* (développée avec .NET Native AOT).
    * **Windows** : Utilisation d'une DLL malveillante (*umpdc.dll*) qui se déploie via une technique potentielle de *DLL sideloading* et s'appuie sur un détournement de composants COM pour la persistance.
* **Objectif** : Maintien d'un accès à long terme aux machines cibles pour exécuter des commandes arbitraires et exfiltrer des données.
* **Contexte** : L'infrastructure utilisée semble alignée sur le calendrier géopolitique, exploitant l'intérêt accru pour les experts sur l'Iran lors de périodes de tensions.

**Vulnérabilités** :
Aucune CVE spécifique n'est mentionnée, car l'attaque repose sur l'ingénierie sociale (ClickFix) et le détournement de fonctionnalités système légitimes (LaunchAgents, COM Hijacking, DLL sideloading) pour maintenir la persistance.

**Recommandations** :
* **Vigilance humaine** : Former les collaborateurs à se méfier des invitations à copier-coller des commandes système provenant de sites web, même en cas de message d'erreur de sécurité apparent.
* **Vérification des URL** : Sensibiliser les utilisateurs à inspecter scrupuleusement les noms de domaine avant toute interaction avec des outils de réservation ou des portails de connexion.
* **Contrôle des privilèges** : Restreindre la capacité des utilisateurs à exécuter des scripts ou des commandes PowerShell/Terminal non autorisés.
* **Surveillance système** : Surveiller la création inhabituelle de *LaunchAgents* sur macOS et de nouvelles tâches planifiées ou modifications de registres COM sur Windows.
* **Analyse EDR** : Détecter les processus suspects qui se font passer pour des mises à jour système (ex: `com.updatechecker.myrandapp`).

---
[Source](https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html){:target="_blank"}
