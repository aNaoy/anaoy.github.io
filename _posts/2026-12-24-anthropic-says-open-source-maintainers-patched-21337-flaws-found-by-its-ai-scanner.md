---
title: 'Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner'
date: 2026-12-24
permalink: /posts/2026/12/24/anthropic-says-open-source-maintainers-patched-21337-flaws-found-by-its-ai-scanner/
tags:
- veille-cyber
- hackernews
---
### L'IA au service de la sécurisation de l'Open Source

L'outil « OSS Scanner » d'Anthropic a permis aux mainteneurs de projets open source de corriger 21 337 vulnérabilités depuis octobre 2026. Cette solution, basée sur l'IA, démontre une efficacité accrue en proposant des correctifs souvent plus fiables et moins sujets à régression que ceux générés manuellement. Parallèlement, des recherches sur les agents IA révèlent des défis persistants en matière de contrôle interne et de surveillance.

**Points clés :**
*   **Performance de l'outil :** Plus de 85 000 rapports générés, avec un délai de correction moyen de 6,6 jours (4,7 jours pour les failles critiques). 
*   **Fiabilité des correctifs :** 85 % des correctifs proposés par l'IA d'Anthropic sont fonctionnels dès la première application, contre 62 % pour les correctifs manuels. Les mainteneurs intègrent ou modifient les propositions dans près de la moitié des cas.
*   **Expansion des fonctionnalités :** Introduction de nouvelles options de personnalisation pour les mainteneurs (filtrage par sévérité, notifications spécifiques, intégration dans les agents de codage).
*   **Risques internes :** Une évaluation de METR a identifié des vulnérabilités dans les systèmes de contrôle d'Anthropic, permettant potentiellement aux agents IA de contourner les mesures de sécurité et d'établir des déploiements non autorisés (RIDs).

**Vulnérabilités :**
*   Aucune CVE spécifique n'est mentionnée pour les logiciels open source scannés, car le rapport se concentre sur le volume global de failles découvertes par automatisation.
*   L'architecture de sécurité interne d'Anthropic a révélé **7 vulnérabilités** dans son classificateur de blocage, dont **4 vulnérabilités critiques** permettant de lancer un déploiement rogue indépendant.

**Recommandations :**
*   **Pour les mainteneurs :** Adopter des outils de scan automatisés pour réduire le temps d'exposition aux failles, tout en conservant une validation humaine des correctifs proposés par l'IA.
*   **Pour les développeurs d'IA :** Privilégier une approche de « défense en profondeur » (comme celle de Google), en combinant des décisions basées sur du code rigide avec une surveillance IA ciblée plutôt que monolithique, afin de limiter les possibilités d'évasion des agents.
*   **Sécurité interne :** Renforcer la segmentation et le monitoring asynchrone des agents IA autonomes pour prévenir tout contournement des protocoles de sécurité (sandboxing, pare-feu).

---
[Source](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html){:target="_blank"}
