---
title: 'Lawmakers Probe Data Security at ID Verification Firms'
date: 2026-12-02
permalink: /posts/2026/12/02/lawmakers-probe-data-security-at-id-verification-firms/
tags:
- veille-cyber
- krebs
---
### Enquête parlementaire sur les failles de sécurité des entreprises de vérification d'identité

Le secteur de la vérification d'identité est sous le feu des critiques après la compromission massive des serveurs de la société **IDScan.net**, ayant exposé les scans de 153 millions de permis de conduire. Ces données ont alimenté un service de vente d'identités volées sur le darknet ("Nexus"), incluant des documents de hauts responsables gouvernementaux américains. Une enquête parlementaire bipartite a été ouverte pour auditer les pratiques de conservation et de sécurité de plusieurs acteurs majeurs du marché.

**Points clés :**
*   **Architecture défaillante :** Le problème central réside dans le modèle économique par défaut qui privilégie l'archivage systématique des scans d'identité plutôt qu'un traitement éphémère (validation "oui/non").
*   **Pratiques opaques :** Une analyse de 26 fournisseurs montre qu'une grande partie ne publie aucune politique claire sur la rétention des images.
*   **Barrières tarifaires :** Les fonctionnalités de sécurité avancées, comme la tokenisation (suppression des données après vérification), sont souvent réservées aux offres premium, incitant les clients à opter par défaut pour un stockage à risque.
*   **Vide juridique :** Si de nombreuses lois imposent désormais une vérification d'identité (notamment pour l'âge), très peu encadrent le "devoir de destruction" des données collectées.

**Vulnérabilités :**
*   Le rapport n'identifie pas une CVE spécifique, mais pointe une **vulnérabilité architecturale** : le stockage centralisé et persistant de données hautement sensibles (scans incluant des éléments de sécurité biométriques et infrarouges) dans des environnements cloud vulnérables aux accès non autorisés.

**Recommandations :**
*   **Adopter une architecture "Zero-Trust"** pour limiter les accès aux données critiques.
*   **Promouvoir le "Privacy by Design"** : faire de la non-conservation des données le standard par défaut (mode pass-through ou tokenisation).
*   **Réduire l'exposition des données :** Minimiser la collecte, limiter strictement les périodes de rétention des documents et supprimer les scans dès que la vérification est effectuée.
*   **Réglementation :** Les législateurs doivent compléter les obligations de vérification par des obligations strictes de destruction des preuves d'identité collectées.

---
[Source](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/){:target="_blank"}
