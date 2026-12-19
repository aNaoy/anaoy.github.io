---
title: 'Five Fake Meta Muse Apps on Apples App Store Hijack Facebook Accounts Despite 2FA'
date: 2026-12-19
permalink: /posts/2026/12/19/five-fake-meta-muse-apps-on-apples-app-store-hijack-facebook-accounts-despite-2fa/
tags:
- veille-cyber
- hackernews
---
### Campagne de phishing via de fausses applications Meta Muse sur l'App Store

Des chercheurs en sécurité ont identifié cinq applications malveillantes sur l'App Store se faisant passer pour des outils officiels liés à "Meta Muse". Bien que ces applications aient été supprimées, elles exploitaient une faille critique pour détourner des comptes Facebook.

**Points clés :**
*   **Méthode d'attaque :** Les applications sont validées par Apple en tant qu'outils inoffensifs, puis modifient leur comportement en temps réel via une configuration distante (serveur `support-url.fly.dev`) pour afficher une fausse interface de connexion Facebook.
*   **Contournement de la sécurité :** L'attaque capture la session active de l'utilisateur après une authentification légitime. Ce mécanisme permet de voler le jeton de session, rendant l'authentification à deux facteurs (2FA) inopérante, car celle-ci a déjà été validée par la victime.
*   **Origine :** L'opération semble être orchestrée par une plateforme de phishing industrielle d'origine vietnamienne, permettant à des tiers de déployer facilement des applications frauduleuses via un tableau de bord centralisé.
*   **Applications identifiées :** *Muse Agent - Advertisers, Agen AI – Profit Tracker, Business Manager Pilot AI, Muse: AI Agent - AI Assistant,* et *Muse Ai Prompt Helper: Agent*.

**Vulnérabilités :**
*   **Détournement de session (Session Hijacking) :** En capturant la session active via une fenêtre de navigateur intégrée (WebView) piégée, les attaquants s'affranchissent du besoin du mot de passe et de la 2FA.
*   **Abus de configuration dynamique :** Capacité des applications à modifier leur interface et leur fonction après avoir passé avec succès le processus de révision d'Apple.
*   *Note : Aucune référence CVE n'est associée à cette campagne, car il s'agit d'une exploitation de la logique applicative et du processus de revue plutôt que d'une faille logicielle spécifique.*

**Recommandations :**
*   **Suppression immédiate :** Désinstaller sans délai toute application suspecte liée à "Meta Muse" ou aux outils publicitaires Facebook téléchargée récemment.
*   **Sécurisation du compte :** Se déconnecter de toutes les sessions actives depuis un appareil de confiance, révoquer les accès suspects dans le "Centre des comptes" Meta et modifier le mot de passe.
*   **Vérification de l'éditeur :** Toujours vérifier le nom du développeur sur l'App Store avant le téléchargement. Les outils Meta officiels sont publiés par Meta Platforms, Inc. et non par des tiers obscurs.

---
[Source](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html){:target="_blank"}
