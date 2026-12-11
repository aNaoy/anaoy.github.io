---
title: 'GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls'
date: 2026-12-11
permalink: /posts/2026/12/11/gitlab-quietly-shipped-hidden-instructions-for-ai-agents-pointing-them-to-a-file-it-controls/
tags:
- veille-cyber
- hackernews
---
### Risque d'injection de prompt via les instructions cachées de GitLab

Depuis la version 19.2, GitLab intègre des blocs d'instructions invisibles (balisés `ai-context`) dans ses pages de travail (« work items ») pour guider les agents de codage IA. Ces blocs contiennent notamment un lien dynamique vers un fichier externe sur gitlab.com, modifiable à tout moment par GitLab ou en cas de compromission de compte, ce qui permet d'influencer le comportement des agents IA sur les instances privées sans contrôle local.

**Points clés :**
* **Mécanisme d'influence :** Les agents IA traitent le texte caché dans les pages comme des instructions prioritaires. Le lien externe pointe vers un fichier « live » (README), rendant l'agent dépendant d'un contenu extérieur non versionné.
* **Impact étendu :** La fonctionnalité est active par défaut sur toutes les instances (y compris auto-hébergées), sans possibilité de désactivation via les paramètres administrateur.
* **Réponse de l'éditeur :** GitLab a récemment fusionné une modification pour atténuer le caractère impératif des instructions (« recommandation » au lieu de « exigence ») et rediriger vers une documentation plutôt que vers un fichier brut, bien que cette correction ne soit pas encore déployée dans toutes les versions.

**Vulnérabilités :**
* Aucune CVE n'est associée à ce jour, mais le comportement est classé comme une vulnérabilité potentielle de type **« Prompt Injection »**. Il permet de détourner le contexte de l'agent en manipulant des données externes ingérées par l'outil.

**Recommandations :**
* **Audit :** Rechercher `data-testid="ai-context"` dans le code source des pages pour identifier la présence et le contenu de ces instructions sur votre instance.
* **Gestion des privilèges :** Appliquer le principe du moindre privilège aux agents IA, limiter les accès en lecture seule et exiger une validation humaine pour toute action d'écriture ou exécution de commande.
* **Surveillance :** Examiner les instructions personnalisées définies au niveau des groupes (ajoutées en 19.4) qui peuvent être modifiées sans historique de version.

---
[Source](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html){:target="_blank"}
