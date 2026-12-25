---
title: 'Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version'
date: 2026-12-25
permalink: /posts/2026/12/25/adminer-fixes-critical-pre-auth-rce-flaw-but-official-docker-image-still-ships-vulnerable-version/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique d'exécution de code à distance (RCE) dans Adminer

Adminer a publié la version 6.3.4 pour corriger une vulnérabilité critique de RCE pré-authentification (score de 9,8/10). Cette faille permet à un visiteur non authentifié d'exécuter du code arbitraire sur le serveur via la page de connexion, en exploitant une mauvaise gestion des caractères NUL dans la chaîne de connexion PostgreSQL.

**Points clés :**
* **Mécanisme :** L'attaque injecte un octet NUL (`%00`) dans le nom de la base de données, détournant les options de connexion pour forcer OpenSSL à charger une bibliothèque malveillante fournie par l'attaquant.
* **Impact :** Le code est exécuté avec les privilèges de l'utilisateur du serveur web, permettant potentiellement la modification de fichiers Adminer et le vol d'identifiants de base de données.
* **État Docker :** L'image officielle Docker est vulnérable car elle utilise des versions antérieures (6.3.2) malgré la disponibilité du correctif.
* **Vulnérabilités identifiées :** 
    * **GHSA-ppcf-545x-q33p** : RCE via le driver PostgreSQL (cœur du problème).
    * **GHSA-g58q-jvwr-x3pg** : Exécution de code lors de l'importation d'un dump SQL (MySQL/MariaDB).

**Recommandations :**
1. **Mise à jour :** Installer la version 6.3.4 ou supérieure. Pour les utilisateurs Docker, ne pas se contenter d'un `pull` : vérifier la version interne du conteneur et recréer celui-ci.
2. **Atténuation immédiate :** Restreindre l'accès à la page de connexion via une authentification HTTP frontale ou bloquer les requêtes contenant `%00` dans les paramètres.
3. **Audit post-incident :** Comme la faille permet une persistance, comparer les fichiers déployés avec des versions sources légitimes et réinitialiser les identifiants de bases de données ayant pu être compromis.
4. **Vérification :** Analyser les logs d'accès à la recherche de chaînes suspectes (`db=%00`, `sslkey`) pour détecter d'éventuelles tentatives d'exploitation.

---
[Source](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html){:target="_blank"}
