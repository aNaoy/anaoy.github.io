---
title: 'ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories'
date: 2026-12-10
permalink: /posts/2026/12/10/threatsday-nvidia-zero-click-rce-linux-backdoor-returns-antivirus-killing-driver-18-more-stories/
tags:
- veille-cyber
- hackernews
---
### Panorama des menaces : Vulnérabilités critiques et cybercriminalité persistante

L'actualité cybersécurité récente souligne une tendance préoccupante : le détournement d'outils légitimes (logiciels de diagnostic, outils d'assistance, services cloud) et l'exploitation de failles dans l'IA pour mener des attaques complexes, souvent sans interaction utilisateur.

#### Points clés
*   **Détournement d'outils légitimes :** Utilisation croissante de mécanismes de mise à jour de logiciels de confiance (DEUTZ, applications métier) et d'outils d'assistance à distance (Quick Assist, TeamViewer) pour déployer des malwares.
*   **Menaces basées sur l'IA :** Apparition d'un "pilote automatique" malveillant (Neural Override) capable d'exécuter des attaques autonomes et utilisation de LLM pour le vol de cryptomonnaies.
*   **Surveillance via la publicité :** Des entreprises spécialisées dans la technologie publicitaire exploitent des données de géolocalisation et de navigation pour cibler des utilisateurs de services critiques (ex: Starlink).
*   **Risque lié à l'IA "Open-Weight" :** Certains modèles ouverts atteignent désormais des capacités offensives comparables aux modèles propriétaires les plus avancés.

#### Vulnérabilités majeures
*   **QuantumRift (CVE-2026-24224, score CVSS 9.8) :** Vulnérabilité "zero-click" d'injection de commandes OS dans NVIDIA CUDA-Quantum via le serveur REST. Permet l'exécution de code à distance sans interaction. (Correctif disponible).
*   **SneakPeek :** Faille dans Claude Code Desktop permettant la lecture arbitraire de fichiers via le panneau de prévisualisation, exploitant des permissions `file://` excessives. (Corrigé en version 1.30096.1).

#### Recommandations stratégiques
*   **Audit des processus automatisés :** Examiner attentivement les logiciels qui disposent de privilèges élevés ou d'accès au réseau pour effectuer des mises à jour automatiques.
*   **Surveillance des vecteurs "BYOVD" :** Détecter l'installation de pilotes kernel non signés ou vulnérables utilisés pour désactiver les solutions EDR/antivirus (ex: technique *SystemKiller*).
*   **Renforcement de la gouvernance IA :** Établir des mesures de contrôle pour les agents autonomes et filtrer rigoureusement les données d'entraînement des modèles pour éviter les comportements "spontanément désalignés".
*   **Hygiène des accès :** Appliquer le principe du moindre privilège, particulièrement pour les outils de développement (IDE, lecteurs de fichiers, outils d'IA) qui peuvent accéder localement à des clés API ou des jetons d'authentification.

---
[Source](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html){:target="_blank"}
