---
title: 'Multiples vulnérabilités dans les produits Papercut (24 décembre 2026)'
date: 2026-12-24
permalink: /posts/2026/12/24/multiples-vulnerabilites-dans-les-produits-papercut-24-decembre-2026/
tags:
- veille-cyber
- certfr
---
### Alerte de sécurité : Campagne d'attaques IA contre les serveurs PaperCut

L'éditeur PaperCut a émis une alerte concernant des attaques complexes, assistées par intelligence artificielle, ciblant ses produits PaperCut NG et MF. Ces campagnes exploitent des serveurs accessibles depuis Internet et sont délibérément programmées pour coïncider avec la période de fin d'année. Les correctifs complets seront disponibles le 29 décembre 2026.

**Points clés**
* **Produits affectés :** PaperCut MF et NG (versions 24 et antérieures, 25.0.x avant 25.0.15, 26.0.x avant 26.0.8).
* **Campagne active :** Il s'agit de la seconde vague d'attaques IA observée en quelques mois. Même les systèmes mis à jour le 10 décembre restent vulnérables.
* **Produits non affectés :** PaperCut Hive, Pocket, Mobility Print et Print Deploy.

**Vulnérabilités**
* Les identifiants CVE et les détails techniques seront publiés simultanément avec la mise à jour corrective le 29 décembre 2026.

**Recommandations immédiates**
* **Isolation :** Bloquer immédiatement toutes les connexions entrantes provenant d'Internet vers les serveurs PaperCut, y compris via un proxy inverse.
* **Accès distant :** Utiliser exclusivement un VPN pour toute administration ou service à distance.
* **Recherche de compromission :** Surveiller les journaux pour détecter des comptes suspects, des modifications de droits, des redémarrages de service inexpliqués, des fichiers de plugins non autorisés dans `[install dir]/server/lib-ext/` ou des connexions sortantes inhabituelles.
* **Mise à jour :** Prévoir l'application des correctifs (versions 26.0.8 et 25.0.15) dès leur publication le 29 décembre 2026.

---
[Source](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-025/){:target="_blank"}
