---
title: '24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login'
date: 2026-12-16
permalink: /posts/2026/12/16/24-year-old-oracle24shell-database-flaw-lets-attackers-run-server-commands-without-a-login/
tags:
- veille-cyber
- hackernews
---
### Oracle24Shell : Vulnérabilité critique d'exécution de code à distance

Une vulnérabilité critique, baptisée « Oracle24Shell », affecte le composant XML DB d'Oracle Database. Elle permet à un attaquant non authentifié d'exécuter des commandes arbitraires sur le serveur hôte. Cette faille, présente depuis 2002, provient d'une erreur de traitement dans l'en-tête d'autorisation qui provoque une corruption mémoire.

**Points clés :**
*   **Gravité :** 9.8/10 (Critique).
*   **Vecteur d'attaque :** Accès réseau au port d'écoute de la base de données (TCP 1521 ou HTTPS) sans nécessité d'authentification ou d'interaction utilisateur.
*   **Impact :** Exécution de code à distance avec les privilèges du compte système « Oracle ».
*   **Historique :** Présente depuis la version 9.2.0.1.

**Vulnérabilité identifiée :**
*   **CVE-2026-127507**

**Versions affectées et correctifs :**
*   **19c :** Versions 19.3 à 19.32 (Corrigé en 19.33+)
*   **21c :** Versions 21.3 à 21.24 (Corrigé par la mise à jour de décembre/CPU465)
*   **23ai :** Versions 23.4.0 à 23.26.3 (Corrigé en 23.26.4+)

*Note : La vérification du numéro de version ne suffit pas ; il est impératif de consulter la documentation de correctifs Oracle (My Oracle Support) pour confirmer l'application effective du patch.*

**Recommandations :**
1.  **Mise à jour immédiate :** Appliquer les correctifs officiels fournis par Oracle selon les versions listées ci-dessus. Les versions obsolètes doivent faire l'objet d'une migration rapide.
2.  **Filtrage réseau :** Restreindre l'accès au port TCP 1521 uniquement aux clients approuvés.
3.  **Désactivation :** Bloquer le chemin HTTP vers XML DB si celui-ci n'est pas utilisé par des applications.
4.  **Surveillance :** Inspecter les journaux du processus hôte et les connexions du « listener » plutôt que les logs d'authentification, car l'exploitation contourne la journalisation des connexions à la base de données.

---
[Source](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html){:target="_blank"}
