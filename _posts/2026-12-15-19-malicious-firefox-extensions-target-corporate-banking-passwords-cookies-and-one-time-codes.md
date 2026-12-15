---
title: '19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies, and One-Time Codes'
date: 2026-12-15
permalink: /posts/2026/12/15/19-malicious-firefox-extensions-target-corporate-banking-passwords-cookies-and-one-time-codes/
tags:
- veille-cyber
- hackernews
---
### Propagation de chevaux de Troie bancaires via des extensions Firefox malveillantes

Des chercheurs ont identifié 19 extensions malveillantes pour Mozilla Firefox ciblant spécifiquement les clients professionnels de la banque *Banco do Brasil*. Ces modules, se faisant passer pour des outils de diagnostic, ont été utilisés pour dérober des identifiants bancaires, des cookies de session et des codes d'authentification à usage unique.

**Points clés :**
* **Évolution de la menace :** Le code a évolué sur neuf mois, passant d'un simple renifleur de formulaires de connexion à un cheval de Troie de type *Man-in-the-Browser* (MitB) piloté à distance.
* **Méthodes d'attaque :** Les attaquants utilisent l'ingénierie sociale (e-mail, SMS, appels téléphoniques) pour inciter les victimes à installer ces extensions, prétextant une résolution de problème technique.
* **Capacités :** Les extensions peuvent injecter de faux formulaires de connexion, capturer l'intégralité des données de navigation (localStorage, sessionStorage), intercepter des codes de validation et exécuter des commandes distantes.
* **Auto-suppression :** Une fonctionnalité permet aux extensions de s'effacer automatiquement après leur forfait, effaçant ainsi toute trace de leur activité.

**Vulnérabilités :**
Aucun identifiant CVE spécifique n'est associé à cette campagne, celle-ci reposant sur l'installation volontaire d'extensions malveillantes par l'utilisateur (abus de confiance) plutôt que sur l'exploitation d'une faille technique du navigateur.

**Recommandations :**
* **Méfiance accrue :** Ne jamais installer d'extensions de navigateur suite à une demande par e-mail, SMS ou appel téléphonique, même si l'interlocuteur prétend représenter une institution officielle.
* **Vérification des sources :** N'utiliser que des extensions provenant de développeurs de confiance et vérifiées par la plateforme officielle.
* **Politique de sécurité en entreprise :** Restreindre les droits d'installation d'extensions sur les postes de travail via des politiques de groupe (GPO) ou des solutions de gestion des terminaux (MDM).
* **Formation :** Sensibiliser les employés aux tactiques d'ingénierie sociale (urgences simulées, menaces de fermeture de compte, faux supports techniques).

---
[Source](https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html){:target="_blank"}
