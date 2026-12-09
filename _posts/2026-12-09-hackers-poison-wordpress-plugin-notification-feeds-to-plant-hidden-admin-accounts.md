---
title: 'Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts'
date: 2026-12-09
permalink: /posts/2026/12/09/hackers-poison-wordpress-plugin-notification-feeds-to-plant-hidden-admin-accounts/
tags:
- veille-cyber
- hackernews
---
### Attaque de la chaîne d'approvisionnement : Empoisonnement des notifications WordPress par ExtendThemes

Des chercheurs en cybersécurité ont révélé une attaque de la chaîne d'approvisionnement visant l'écosystème **ExtendThemes**. Au lieu de modifier directement le code source des plugins, les attaquants ont compromis les flux de notifications distants utilisés par huit plugins WordPress pour injecter du JavaScript malveillant.

#### Points clés
*   **Méthode d'attaque :** Empoisonnement des flux de notifications (via API REST) permettant l'exécution de code arbitraire dans le tableau de bord (`wp-admin`) des administrateurs connectés.
*   **Objectif :** Création de comptes administrateurs factices, installation de plugins malveillants et déploiement de scripts "must-use" pour masquer les comptes créés.
*   **Infrastructure :** Le script malveillant contacte un serveur C2 (`kiingxross.com`) pour exfiltrer les identifiants des comptes créés.
*   **Périmètre :** Huit plugins sont concernés, dont *Kubio AI Page Builder*, *Colibri Page Builder*, *Mesmerize Companion*, etc.

#### Vulnérabilités
*   **XSS (Cross-Site Scripting) :** Absence de nettoyage des sorties (output escaping) dans le champ "message" de l'API de notification des plugins.
*   **Faiblesse réseau :** Certains plugins hérités utilisent le protocole HTTP non chiffré pour récupérer leurs flux, facilitant l'interception et la manipulation des données.

#### Plugins affectés
*   Kubio AI Page Builder (≤ 2.9.5)
*   Colibri Page Builder (≤ 1.0.392)
*   Mesmerize Companion (≤ 1.6.179)
*   One Page Express Companion (≤ 1.6.55)
*   Materialis Companion (≤ 1.3.61)
*   SiteLeads (≤ 1.3.0)
*   iConvert Email Marketer (≤ 1.2.1)
*   iConvert Promoter (≤ 1.3.0)

#### Recommandations
1.  **Auditer les comptes :** Rechercher tout compte administrateur suspect ou non autorisé.
2.  **Nettoyage immédiat :** Supprimer les comptes "rogue", désinstaller le faux plugin ("WP Object Cache Extension") et supprimer tout script malveillant dans le répertoire `wp-content/mu-plugins/`.
3.  **Réinitialisation :** Modifier immédiatement tous les mots de passe des comptes administrateurs et invalider toutes les sessions actives.
4.  **Mise à jour :** Installer les versions les plus récentes des plugins (ex: Kubio 2.9.6) dès qu'elles sont disponibles et vérifiées.

---
[Source](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html){:target="_blank"}
