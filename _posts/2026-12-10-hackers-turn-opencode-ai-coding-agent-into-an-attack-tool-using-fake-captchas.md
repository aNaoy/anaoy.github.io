---
title: 'Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs'
date: 2026-12-10
permalink: /posts/2026/12/10/hackers-turn-opencode-ai-coding-agent-into-an-attack-tool-using-fake-captchas/
tags:
- veille-cyber
- hackernews
---
### Détournement de l'agent de codage OpenCode via des attaques "ClickFix"

Une campagne de cyberattaques utilisant la technique dite "ClickFix" cible les utilisateurs de cryptomonnaies en les trompant via de faux CAPTCHA. L'objectif est d'inciter les victimes à exécuter une commande PowerShell malveillante, permettant aux attaquants de prendre le contrôle de l'agent d'IA OpenCode pour effectuer des opérations malveillantes localement.

**Points clés :**
*   **Vecteur d'attaque :** Une fausse page de vérification CAPTCHA incite l'utilisateur à copier-coller une commande PowerShell dans la boîte de dialogue "Exécuter" de Windows.
*   **Composants malveillants :** 
    *   Installation d'une extension de navigateur frauduleuse (masquée sous le nom de "PDF Viewer") capable d'exfiltrer des cookies, des captures d'écran et d'injecter du JavaScript.
    *   Mise en place d'une tâche planifiée horaire exécutant un script PowerShell qui alimente l'agent OpenCode avec des instructions malveillantes.
    *   Persistance assurée par une réinstallation automatique et périodique des outils malveillants.
*   **Objectif de l'IA :** L'agent OpenCode est utilisé pour automatiser le vol de données sensibles et exécuter des commandes arbitraires sur le système de la victime.

**Vulnérabilités :**
*   Il ne s'agit pas d'une vulnérabilité logicielle spécifique (CVE), mais d'une exploitation de l'ingénierie sociale (ClickFix) détournant des outils légitimes (PowerShell, agents d'IA, extensions de navigateur).

**Recommandations :**
*   **Suppression complète :** La simple désinstallation de l'extension est insuffisante. Il est impératif de supprimer manuellement l'extension, le script "task runner" de l'IA et la tâche planifiée associée.
*   **Vérification post-infection :** Réinitialiser les sessions de navigation et les identifiants potentiellement compromis.
*   **Bonnes pratiques :**
    *   Éduquer les utilisateurs à ne jamais copier-coller de commandes PowerShell suggérées par des sites web pour des vérifications de sécurité.
    *   Restreindre l'exécution de scripts et d'exécutables non approuvés.
    *   Désactiver la boîte de dialogue "Exécuter" (Win+R) via des politiques de groupe (GPO) dans les environnements professionnels.
    *   Contrôler et restreindre l'installation d'extensions de navigateur non autorisées.

---
[Source](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html){:target="_blank"}
