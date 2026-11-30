---
title: 'ThreatBook Kills Open-Source Version of CyberStrikeAI After Hackers Use It to Automate Attacks'
date: 2026-11-30
permalink: /posts/2026/11/30/threatbook-kills-open-source-version-of-cyberstrikeai-after-hackers-use-it-to-automate-attacks/
tags:
- veille-cyber
- hackernews
---
### Menace des agents IA autonomes : ThreatBook retire CyberStrikeAI

Face à l'utilisation croissante de son outil open-source par des cybercriminels, la société ThreatBook a supprimé **CyberStrikeAI** de GitHub. Ces frameworks offensifs basés sur l'IA (AOFs), tels qu'ARTEX ou CyberStrikeAI, permettent d'automatiser des intrusions à grande échelle en déléguant la prise de décision tactique à des modèles de langage (LLM).

**Points clés :**
* **Dualité des outils :** Conçus pour le test d'intrusion, ces outils sont détournés pour détecter des failles, corréler des vulnérabilités et exécuter du code malveillant en temps réel.
* **Complexité accrue :** Les attaques par agents autonomes sont caractérisées par leur rapidité et leur capacité d'adaptation, rendant les opérations offensives accessibles à des groupes moins qualifiés.
* **Cibles variées :** Les secteurs de l'éducation, de l'industrie, de la logistique et les infrastructures cloud (AWS, Kubernetes) sont régulièrement visés.
* **Volume des menaces :** Plus de 3 800 instances d'outils d'attaque IA sont exposées sur Internet, avec une forte prédominance du framework ARTEX.

**Vulnérabilités couramment exploitées :**
Les attaquants utilisent ces frameworks pour automatiser l'exploitation de failles connues, notamment :
* **CVE-2023-38646** (Metabase)
* **CVE-2017-9841** (PHPUnit)
* **CVE-2023-20198** (Cisco IOS XE)
* **CVE-2024-36401** (GeoServer)

**Recommandations :**
* **Hygiène informatique :** Prioriser les fondamentaux de cybersécurité (correctifs, gestion des accès).
* **Surveillance active :** Mettre en œuvre une journalisation exhaustive pour détecter les comportements d'exploration "bruyants" typiques des agents IA.
* **Contremesures :** Utiliser des "honeytokens" (leurres) ou des systèmes de déception pour détourner les agents vers des environnements isolés.
* **Durcissement :** Restreindre l'accès aux services aux utilisateurs authentifiés, limiter les taux de requêtes (rate limiting) sur les API et déployer des tests de type "bot challenge".

---
[Source](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html){:target="_blank"}
