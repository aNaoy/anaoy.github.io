---
title: 'Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins'
date: 2026-12-23
permalink: /posts/2026/12/23/scylla-attacker-got-back-in-using-stolen-credentials-scylladb-had-already-deleted-from-jenkins/
tags:
- veille-cyber
- hackernews
---
### Réincrustation dans Scylla Cloud : Le danger des jetons non révoqués

L'entreprise ScyllaDB a été victime d'une intrusion persistante dans son service Scylla Cloud. Malgré la suppression des identifiants compromis sur son serveur Jenkins, l'attaquant a pu reprendre le contrôle en utilisant des jetons d'accès qui, bien que supprimés localement, restaient valides au niveau du service fournisseur (AWS).

**Points clés :**
*   **Vecteur initial :** Une faille SSRF (*Server-Side Request Forgery*) sur un outil interne accessible via Internet a permis de dérober un jeton d'administrateur Jenkins.
*   **Escalade :** Via la console de script Jenkins, l'attaquant a pu décrypter et exfiltrer en masse des identifiants (clés d'accès, mots de passe de bases de données, configurations de production).
*   **Impact :** Accès aux données de 11 clients. Aucune modification ou suppression de données n'a été constatée, mais des exfiltrations réseau ont été détectées.
*   **Persistance :** L'attaquant est revenu via des jetons non invalidés par le service tiers, soulignant l'écart critique entre la suppression d'une clé sur un serveur et sa révocation effective au niveau de l'infrastructure d'identité.

**Vulnérabilités :**
*   **SSRF (Server-Side Request Forgery) :** La faille principale permettant l'accès au jeton Jenkins.
*   **Gestion défaillante du cycle de vie des jetons :** Absence de révocation immédiate des identifiants auprès du fournisseur de service (IAM/AWS) après leur compromission.

**Recommandations pour les clients de Scylla Cloud :**
*   **Réinitialisation :** Modifier immédiatement tous les mots de passe des utilisateurs de bases de données.
*   **Nettoyage des accès :** Supprimer les utilisateurs, rôles et permissions non autorisés (notamment `scylla_user` non créé par vos soins).
*   **Audit réseau :** Retirer les adresses IP suspectes (`43.250.54.169`, `43.250.54.165`, `84.201.5.230`) des listes d'autorisation et des règles de pare-feu.
*   **Analyse forensique :** Passer en revue les logs CloudTrail/Audit Logs pour identifier toute activité suspecte des rôles `ScyllaCloud` ou `ScyllaCloudRole` sur la période du 16 au 18 décembre.
*   **Rotation :** Effectuer une rotation systématique de toutes les clés d'accès et rôles délégués configurés au sein de Scylla Cloud.

---
[Source](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html){:target="_blank"}
