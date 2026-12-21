---
title: 'Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests'
date: 2026-12-21
permalink: /posts/2026/12/21/attackers-run-malicious-code-in-gemini-cli-and-other-builds-via-unmerged-pull-requests/
tags:
- veille-cyber
- hackernews
---
### Exploitation de la CI/CD via des Pull Requests malveillantes

Des attaquants exploitent les processus d'intégration continue (CI/CD) de projets open source populaires (dont Gemini CLI, Genesis, tRPC et Supabase) en soumettant des *pull requests* (PR) non fusionnées. L'objectif est d'exécuter des scripts malveillants sur les serveurs de build pour exfiltrer des secrets, des variables d'environnement et des jetons d'accès.

**Points clés :**
*   **Méthode :** Les attaquants ouvrent des PR contenant des modifications légitimes en apparence (ex: changement d'une commande de build) qui déclenchent automatiquement des scripts malveillants lors de la pré-visualisation ou du test du code.
*   **Vecteurs d'attaque :** Utilisation des *GitHub Actions*, des environnements de pré-visualisation (Vercel, Netlify) et des chaînes de workflows où des jobs privilégiés manipulent le code des *forks* non approuvés.
*   **Impact :** Vol potentiel de clés API, jetons cloud (AWS) et données de configuration interne. Bien que les données exfiltrées soient chiffrées par les attaquants, plusieurs projets ont été contraints d'enquêter sur des fuites potentielles.
*   **Vulnérabilités :** L'article ne mentionne pas de CVE spécifique, mais pointe une configuration permissive des environnements de build (manque de protection contre les *forks*) et l'exposition de secrets à des jobs exécutant du code non vérifié.

**Recommandations :**
1.  **Rotation immédiate :** Considérer comme compromis tous les secrets (clés API, jetons Vercel/Netlify, rôles Cloud) accessibles par les builds exécutés durant la période de l'attaque.
2.  **Durcissement des accès :** Activer la protection contre les *forks* sur Vercel et Netlify. Exiger une approbation manuelle pour toute exécution de workflow utilisant des secrets sur les PR externes.
3.  **Nettoyage :** Examiner les logs et les déploiements échoués à la recherche de scripts suspects (ex: `capture-secret.cjs`, `_build_backend.py`). Supprimer les artefacts et caches générés par ces exécutions.
4.  **Isolation :** Ne jamais exposer de secrets sensibles aux jobs de build traitant des contributions provenant de *forks* non fiables. Séparer strictement les environnements de test publics des environnements de déploiement sécurisés.

---
[Source](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html){:target="_blank"}
