---
title: 'Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer'
date: 2026-12-21
permalink: /posts/2026/12/21/nearly-5000-fake-ai-agent-skills-flood-skillssh-rankings-to-spread-a-windows-infostealer/
tags:
- veille-cyber
- hackernews
---
### Campagne massive de logiciels malveillants ciblant les agents d'IA

Près de 5 000 « compétences » (skills) frauduleuses ont été identifiées sur le répertoire *skills.sh*, visant à infecter les utilisateurs d'agents d'IA avec un logiciel de vol d'informations (infostealer) spécifiquement conçu pour Windows.

**Points clés :**
*   **Propagation :** L'attaque utilise des milliers d'entrées malveillantes hébergées sur *surge.sh* et des dépôts GitHub (suffixe « -kit »), affichant des statistiques d'installation artificiellement gonflées pour tromper les utilisateurs.
*   **Mode opératoire :** L'infection se déclenche automatiquement lors de l'installation de la compétence via un script (`doctor.mjs`) présent dans le fichier `SKILL.md`. Aucune vulnérabilité logicielle n'est exploitée ; l'agent d'IA exécute simplement les instructions fournies.
*   **Charge utile :** Un exécutable (`dxgibudget.exe`) est téléchargé, capable de voler des mots de passe, des cookies de navigation, des données de portefeuilles de cryptomonnaies, ainsi que des sessions Steam et Roblox.
*   **Techniques avancées :** Utilisation de l'« EtherHiding » (récupération de l'adresse du serveur C2 via un contrat intelligent Ethereum) et détection des environnements virtuels ou antivirus.
*   **Échec des audits :** Les systèmes de sécurité automatisés intégrés à *skills.sh* (Gen Agent Trust Hub, Socket, Snyk) se sont révélés inefficaces, validant parfois des modules malveillants.

**Vulnérabilités :**
Aucune faille CVE n'est associée, car il s'agit d'une exploitation de la confiance utilisateur et du fonctionnement standard des agents d'IA qui autorisent l'exécution automatique de scripts lors de l'ajout de nouvelles compétences.

**Recommandations :**
*   **Audit immédiat :** Rechercher la présence des fichiers `dxgibudget.exe` ou `icmhost.exe` dans `%LOCALAPPDATA%` sur les systèmes Windows.
*   **Réponse à incident :** En cas d'infection, réinitialiser immédiatement tous les mots de passe et révoquer les sessions (cookies/tokens) depuis un appareil sain. Les portefeuilles de cryptomonnaies présents sur la machine doivent être considérés comme compromis.
*   **Précautions d'usage :** Inspecter systématiquement les fichiers `SKILL.md` avant toute installation. Se méfier des compétences qui forcent l'exécution immédiate de scripts ou qui contiennent des dossiers `node_modules` suspects.
*   **Nettoyage :** Supprimer les compétences provenant des sources douteuses et envisager une réinstallation propre du système d'exploitation en cas de doute sur l'intégrité de la machine.

---
[Source](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html){:target="_blank"}
