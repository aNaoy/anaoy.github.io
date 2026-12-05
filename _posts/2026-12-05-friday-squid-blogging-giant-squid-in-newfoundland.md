---
title: 'Friday Squid Blogging: Giant Squid in Newfoundland'
date: 2026-12-05
permalink: /posts/2026/12/05/friday-squid-blogging-giant-squid-in-newfoundland/
tags:
- veille-cyber
- schneier
---
### Évolutions de la cryptographie et vulnérabilités RSA

**Points clés**
*   **Migration vers le post-quantique :** Proton déploie la cryptographie post-quantique pour l'ensemble de ses comptes (y compris gratuits) et migre ses infrastructures vers le standard OpenPGP V6.
*   **Nouvelles recherches sur RSA 1024-bit :** Google Research a publié des travaux sur des méthodes de cryptanalyse concernant les clés RSA 1024 bits.
*   **Surveillance du Web :** Des discussions soulignent que la sécurité ne repose pas uniquement sur le chiffrement, mais aussi sur la gestion des trackers web et la nécessité de minimiser l'exécution de JavaScript.

**Vulnérabilités identifiées**
*   **Falsification de signature RSA 1024-bit :** Une technique réduit le coût de falsification de signature si l'attaquant dispose d'un accès à un oracle de signature et peut contrôler des portions significatives du message.
*   **Factorisation par lots (Batch Factorization) :** Une nouvelle approche, inspirée des travaux de Don Coppersmith, permet de factoriser des modules RSA 1024 bits de manière groupée, réduisant le coût unitaire de l'opération à environ 1,7 % du coût d'une factorisation classique.

**Recommandations**
*   **Obsolescence de RSA 1024-bit :** Les applications utilisant encore des clés RSA 1024 bits doivent être considérées comme non sécurisées et doivent migrer vers des standards plus robustes (ex: RSA 2048/4096 bits ou courbes elliptiques).
*   **Veille technologique :** Suivre les implémentations de cryptographie post-quantique pour les services de messagerie et de communication.
*   **Sécurité à la navigation :** Maintenir une posture de vigilance face au pistage numérique, en limitant l'exécution de scripts tiers pour réduire la surface d'attaque globale.

---
[Source](https://www.schneier.com/blog/archives/2026/12/friday-squid-blogging-giant-squid-in-newfoundland-2.html){:target="_blank"}
