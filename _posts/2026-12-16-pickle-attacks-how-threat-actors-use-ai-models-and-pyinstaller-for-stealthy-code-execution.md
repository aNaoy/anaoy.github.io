---
title: 'Pickle attacks: how threat actors use AI models and PyInstaller for stealthy code execution'
date: 2026-12-16
permalink: /posts/2026/12/16/pickle-attacks-how-threat-actors-use-ai-models-and-pyinstaller-for-stealthy-code-execution/
tags:
- veille-cyber
- securelist
---
### Analyse des risques liés au format de sérialisation Python Pickle

Le format de sérialisation `pickle` de Python, bien que pratique pour stocker des objets complexes, présente une vulnérabilité critique : il repose sur une machine à pile capable d'exécuter des instructions arbitraires lors de la désérialisation. Les attaquants exploitent cette fonctionnalité pour infiltrer des systèmes via des modèles d'IA malveillants ou des exécutables packagés avec PyInstaller.

#### Points clés
*   **Vecteur d'attaque :** Le chargement d'un fichier `pickle` non fiable déclenche l'exécution de code arbitraire (`builtins.exec`, `os.system`), permettant des accès au système de fichiers, au réseau ou l'injection de shellcode en mémoire.
*   **Modèles d'IA piégés :** Des modèles déposés sur des plateformes comme Hugging Face contiennent des fichiers `data.pkl` conçus pour établir des "reverse shells" (accès à distance) dès leur chargement.
*   **PyInstaller détourné :** Des exécutables légitimes sont packagés par des attaquants pour dissimuler des scripts Python ou du shellcode encodé en Base64, contournant ainsi les vérifications d'intégrité classiques.
*   **Droppers furtifs :** L'utilisation de `pickle` permet de télécharger et d'exécuter des charges utiles secondaires (malwares, mineurs de cryptomonnaies) de manière dynamique, souvent en les dissimulant dans des fichiers chiffrés ou distants.

#### Vulnérabilités
Bien qu'il n'existe pas de numéro CVE unique pour cette pratique (car il s'agit d'un comportement inhérent à la conception de `pickle`), l'exploitation repose sur le détournement des fonctions de désérialisation non sécurisées. Cette classe de vulnérabilité est largement documentée sous l'identifiant **CWE-502 : Deserialization of Untrusted Data**.

#### Recommandations
*   **Abandonner Pickle :** Privilégier des formats de sérialisation sécurisés et non exécutables tels que **JSON** ou **safetensors**, particulièrement pour le partage de modèles d'IA.
*   **Principe de confiance :** Ne jamais charger ou désérialiser des fichiers `pickle` provenant de sources non vérifiées ou tierces.
*   **Inspection systématique :** En cas d'utilisation indispensable, analyser les fichiers suspects avec des outils comme `pickletools` pour identifier d'éventuelles instructions suspectes avant leur exécution.
*   **Sécurisation des environnements :** Maintenir des solutions de sécurité (EDR/Antivirus) capables de détecter les comportements malveillants liés aux outils de packaging comme PyInstaller et aux scripts Python suspects (`Trojan.Python.Agent.gen`).

---
[Source](https://securelist.com/python-pickle-exploitation/122317/){:target="_blank"}
