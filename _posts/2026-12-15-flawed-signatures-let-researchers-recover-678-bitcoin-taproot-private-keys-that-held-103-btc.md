---
title: 'Flawed Signatures Let Researchers Recover 678 Bitcoin Taproot Private Keys That Held 103 BTC'
date: 2026-12-15
permalink: /posts/2026/12/15/flawed-signatures-let-researchers-recover-678-bitcoin-taproot-private-keys-that-held-103-btc/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité majeure : Fuite de clés privées via des signatures Taproot défectueuses

Des chercheurs ont découvert une faille dans la génération des signatures Bitcoin Taproot (standard BIP340) qui a permis la récupération de 678 clés privées contrôlant environ 103 BTC. L'analyse de près de 310 millions de signatures a révélé une anomalie appelée "suffixe zéro de 6 bits" dans le *nonce* (nombre aléatoire utilisé lors de la signature), rendant les clés vulnérables après environ 52 signatures.

**Points clés :**
*   **Cause racine :** Un mauvais respect du standard BIP340 par certains logiciels, entraînant un manque d'imprédictibilité du *nonce*.
*   **Lien avec Ledger :** Ledger a confirmé une vulnérabilité dans sa fonction `cx_bn_rng()` au sein de Ledger OS, où les 6 bits de poids faible étaient systématiquement mis à zéro, impactant les versions de l'application Bitcoin antérieures à la 2.6.0.
*   **Impact :** Bien que l'étude porte sur plusieurs sources, les 678 clés Taproot identifiées représentaient 98 % des fonds récupérables dans l'échantillon. Aucun vol n'a été signalé, mais le risque reste critique pour les adresses ayant déjà signé des transactions.

**Recommandations :**
*   **Mise à jour immédiate :** Les utilisateurs de portefeuilles Ledger utilisant des versions de l'application Bitcoin antérieures à la 2.6.0 doivent mettre à jour leur logiciel.
*   **Déplacement des fonds :** Effectuer une transaction pour transférer l'intégralité des fonds vers une **nouvelle phrase de récupération** (seed phrase) ou, à défaut, vers une adresse différente (type `bc1q`) n'utilisant pas le protocole Taproot vulnérable.
*   **Précaution pour les actifs spécifiques :** Les détenteurs d'Ordinals, d'Inscriptions ou de Runes doivent impérativement transférer ces actifs vers une nouvelle phrase de récupération pour éviter toute perte irréversible lors du transfert.
*   **Attention :** Une simple mise à jour du logiciel ne protège pas les fonds d'une adresse ayant déjà émis une signature vulnérable ; le transfert vers une nouvelle clé est indispensable.

---
[Source](https://thehackernews.com/2026/12/flawed-signatures-let-researchers.html){:target="_blank"}
