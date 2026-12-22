---
title: 'Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes'
date: 2026-12-22
permalink: /posts/2026/12/22/hacker-breaches-w3c-via-critical-html-validator-flaw-steals-account-password-hashes/
tags:
- veille-cyber
- hackernews
---
### Violation de sécurité majeure du W3C via le validateur HTML Nu

Le World Wide Web Consortium (W3C) a été victime d'une intrusion informatique majeure exploitant une faille critique dans son outil public de validation HTML. L'attaquant a conservé un accès au réseau interne pendant 32 heures, lui permettant de dérober des bases de données d'utilisateurs (hachages de mots de passe), des documents internes, des courriels et des clés d'accès.

**Points clés :**
*   **Vecteur d'attaque :** Utilisation de la vulnérabilité du service de validation pour exécuter des commandes à distance sur les serveurs, permettant un mouvement latéral via des identifiants et clés SSH trouvés sur place.
*   **Données compromises :** Hachages de mots de passe, accès aux boîtes mail du personnel et du conseil, documents internes, code source et identifiants techniques.
*   **Motivation présumée :** Financière (recherche de mots-clés liés aux paiements et aux virements bancaires).
*   **État actuel :** Tous les mots de passe ont été réinitialisés. Les services de validation restent hors ligne par mesure de précaution.

**Vulnérabilités :**
*   **Référence :** GHSA-h42g-x9f9-rgvr (Score CVSS : 9.8).
*   **Nature :** Injection de commandes et accès arbitraire aux fichiers via une mauvaise gestion des schémas (Schematron) dans l'outil *Nu HTML Checker*. Cette faille permettait d'exécuter du code Java malveillant sans authentification.

**Recommandations :**
*   **Pour les utilisateurs du W3C :** Réinitialiser immédiatement le mot de passe sur le site du W3C et sur tout autre service utilisant le même mot de passe. Rester vigilant face au phishing (le W3C ne demande jamais de mot de passe par courriel).
*   **Pour les administrateurs de serveurs (utilisateurs de Nu HTML Checker) :**
    *   Mettre à jour vers la **version 26.12.22** ou supérieure, qui supprime le support de Schematron et ne contient plus Saxon (source de l'exécution de code).
    *   Considérer tout serveur exposé comme potentiellement compromis : auditer les logs, révoquer et renouveler l'ensemble des identifiants et certificats auxquels le compte de service avait accès.
    *   En cas d'impossibilité de mise à jour, isoler le service derrière un proxy inverse filtrant strictement les paramètres des requêtes.

---
[Source](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html){:target="_blank"}
