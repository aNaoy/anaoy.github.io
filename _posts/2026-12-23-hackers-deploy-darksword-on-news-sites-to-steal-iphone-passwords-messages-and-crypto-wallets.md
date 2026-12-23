---
title: 'Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets'
date: 2026-12-23
permalink: /posts/2026/12/23/hackers-deploy-darksword-on-news-sites-to-steal-iphone-passwords-messages-and-crypto-wallets/
tags:
- veille-cyber
- hackernews
---
### Propagation de kits d'exploitation DarkSword et Coruna via des sites d'actualité

Des cybercriminels utilisent des sites d'information légitimes (notamment *Khaleej Times* et des sites utilisant le framework Optimizely) pour propager des kits d'exploitation sophistiqués, **DarkSword** et **Coruna**, visant les utilisateurs d'iPhone. Ces attaques reposent sur l'injection de scripts malveillants via des CDN ou des sites compromis pour cibler les appareils exécutant des versions obsolètes d'iOS.

**Points clés :**
*   **Mode opératoire :** Les attaquants injectent des iframes invisibles dans le code des sites web. Si un utilisateur visite le site depuis un iPhone vulnérable, il est redirigé pour recevoir une charge utile malveillante.
*   **Cibles :** Les iPhone tournant sous iOS 18.7.2 ou versions antérieures sont les plus exposés. Les versions 26 et supérieures ne sont pas visées.
*   **Objectifs :** Vol de données sensibles (iMessage, WhatsApp, Telegram, photos cachées, historique, Wi-Fi) et de cryptomonnaies via des portefeuilles numériques. Le malware peut également détourner des comptes Instagram et Telegram.
*   **Industrialisation :** Ce kit d'exploitation est vendu comme un service ("delivery service"), permettant à des groupes cybercriminels peu spécialisés de déployer des outils autrefois réservés à l'espionnage d'État.

**Vulnérabilités exploitées :**
*   **iOS :** Diverses vulnérabilités de type "n-day" sur les anciennes versions d'iOS (jusqu'à la 18.7.2).
*   **CMS :** Exploitation de failles connues dans des systèmes de gestion de contenu obsolètes, notamment **CVE-2025-2746**, **CVE-2025-2747** et **CVE-2025-2749** (système Kentico).

**Recommandations :**
*   **Pour les utilisateurs :**
    *   Mettre à jour immédiatement votre iPhone vers la version la plus récente d'iOS.
    *   Activer le **mode isolement (Lockdown Mode)** pour les utilisateurs à haut risque.
*   **Pour les administrateurs de sites web :**
    *   Auditer les modèles de pages, thèmes et plugins à la recherche de scripts suspects (rechercher des termes comme "weifile" ou des URLs de routage inhabituelles).
    *   Mettre à jour tous les composants CMS, thèmes et plugins.
    *   Réinitialiser les mots de passe administrateur et supprimer tout compte suspect.
    *   Sécuriser les chemins d'accès initiaux vers les serveurs (CDN et hébergement).

---
[Source](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html){:target="_blank"}
