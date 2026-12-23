---
title: 'The signed checkpoint that told two different stories: the Verus-Ethereum incident'
date: 2026-12-23
permalink: /posts/2026/12/23/the-signed-checkpoint-that-told-two-different-stories-the-verus-ethereum-incident/
tags:
- veille-cyber
- securelist
---
# Analyse de l'incident du pont Verus-Ethereum

En juillet 2026, le pont inter-chaînes (bridge) entre Verus et Ethereum a subi un piratage estimé entre 7,32 et 7,54 millions de dollars. L'attaque n'a pas exploité de clé volée ou de signature falsifiée, mais a tiré profit d'une divergence d'interprétation des données signées entre les deux réseaux.

### Points clés
*   **Incohérence d'interprétation :** Les deux systèmes utilisaient des logiques de parsing différentes pour traiter les mêmes données notariales. Verus conservait la première occurrence d'une racine d'état, tandis qu'Ethereum remplaçait la valeur par la dernière occurrence trouvée dans le message.
*   **Fabrication de preuve :** L'attaquant a inséré des racines malveillantes dans les notarisations. Une fois qu'Ethereum a accepté la racine falsifiée, l'attaquant a soumis une demande d'importation (payout) ne correspondant à aucune valeur réelle sur la chaîne source, contournant les vérifications de cohérence du contrat `VerusProof`.
*   **Processus en deux temps :** L'attaquant a d'abord effectué une transaction légitime de faible valeur pour obtenir la confiance du bridge, avant d'injecter des données conflictuelles via des mises à jour d'état (`setLatestData`).

### Vulnérabilités identifiées
*   **Désynchronisation logique (Logic Mismatch) :** Absence d'un standard strict et unifié pour le décodage des messages signés entre les systèmes, permettant à des données dupliquées d'être interprétées différemment.
*   **Défaut de vérification de l'adossement (Backing Validation Failure) :** Le contrat intelligent ne vérifiait pas indépendamment si la demande de retrait était réellement corrélée à une valeur transférée et bloquée sur la chaîne source, se contentant de valider la structure de la preuve.

### Recommandations
*   **Implémenter des tests différentiels :** Utiliser des harnais de tests pour comparer les résultats de parsing de différents environnements (Verus vs Ethereum vs référence) face à des données mutées, afin de détecter les divergences d'interprétation.
*   **Renforcer la validation des messages :** Rejeter systématiquement les notarisations contenant des entrées en double pour une même identité système (ID) plutôt que de laisser le parser choisir une valeur par défaut.
*   **Monitoring indépendant et circuit-breaker :** Déployer une couche de surveillance externe qui calcule l'adossement réel des fonds (comparaison entre les exports source et les payouts destination) et bloque automatiquement les transactions en cas d'anomalie.
*   **Validation complète du cycle de vie :** S'assurer que le contrat de destination vérifie non seulement la validité cryptographique de la preuve, mais également la correspondance économique exacte entre l'export source et l'import destination (montant, identifiant d'actif, frais, etc.).

---
[Source](https://securelist.com/a-dfir-look-on-the-verus-ethereum-cross-chain-incident/122509/){:target="_blank"}
