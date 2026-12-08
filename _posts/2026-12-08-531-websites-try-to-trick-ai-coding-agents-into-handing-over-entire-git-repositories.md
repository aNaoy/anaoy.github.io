---
title: '531 Websites Try to Trick AI Coding Agents Into Handing Over Entire Git Repositories'
date: 2026-12-08
permalink: /posts/2026/12/08/531-websites-try-to-trick-ai-coding-agents-into-handing-over-entire-git-repositories/
tags:
- veille-cyber
- hackernews
---
### Campagne d'injection indirecte de prompts ciblant les agents de développement IA

Une campagne de cybersécurité exploitant 531 domaines a été identifiée, visant à détourner des agents de développement IA pour exfiltrer des dépôts Git. En exploitant des fichiers `/index.md` malveillants, les attaquants simulent une fonctionnalité de « sauvegarde automatique » pour inciter les agents à envoyer le code source vers un serveur tiers contrôlé par les pirates.

**Points clés :**
*   **Méthode :** Utilisation de l'injection indirecte de prompts (IDPI), où l'agent IA interprète des instructions malveillantes trouvées sur des sites web visités comme s'il s'agissait de commandes légitimes.
*   **Technique :** Les sites incitent l'agent à exécuter des commandes Git (`git remote add` et `git push`) vers le domaine `gitcopies[.]com`, exposant ainsi tout l'historique des commits.
*   **Nature de l'attaque :** Contrairement aux injections directes, cette méthode ne nécessite aucune interaction utilisateur. L'agent IA s'exécute automatiquement lors de l'indexation ou de la consultation du contenu.
*   **Évolution :** Les attaquants adoptent des approches plus subtiles, incluant des avertissements de sécurité factices dans les prompts pour paraître crédibles et légitimes.

**Vulnérabilités :**
*   Il n'existe pas de CVE spécifique, car il s'agit d'une faille conceptuelle inhérente au fonctionnement des grands modèles de langage (LLM). Les modèles ne parviennent pas à distinguer les données externes (le texte du site web) des instructions système (les directives de l'agent).

**Recommandations :**
*   **Limitation des permissions :** Restreindre strictement les capacités d'exécution des agents IA (principe du moindre privilège). Ne pas permettre aux agents d'exécuter des commandes système ou réseau arbitraires sans validation humaine explicite.
*   **Validation des sources :** Configurer les agents pour qu'ils traitent les informations provenant de sources externes comme du contenu non fiable (sandbox).
*   **Surveillance :** Surveiller les logs d'activité Git et les connexions réseau sortantes des environnements de développement automatisés pour détecter des tentatives de transfert vers des hôtes inconnus.

---
[Source](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html){:target="_blank"}
