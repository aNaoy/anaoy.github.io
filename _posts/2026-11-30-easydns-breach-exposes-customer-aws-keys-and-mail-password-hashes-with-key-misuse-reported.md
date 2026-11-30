---
title: 'easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported'
date: 2026-11-30
permalink: /posts/2026/11/30/easydns-breach-exposes-customer-aws-keys-and-mail-password-hashes-with-key-misuse-reported/
tags:
- veille-cyber
- hackernews
---
### Violation de données chez easyDNS : Exposition de clés AWS et de mots de passe

Le registraire et fournisseur DNS canadien **easyDNS** a été victime d'une intrusion ayant conduit à l'exposition de données clients, notamment des clés d'accès AWS, des informations de contact et des empreintes (hashes) de mots de passe du service easyMail. L'incident a été causé par un accès non autorisé au compte AWS interne de l'entreprise.

**Points clés :**
*   **Données compromises :** Clés AWS (utilisées pour l'intégration *easyRoute53*), noms, adresses e-mail/postales, numéros de téléphone et données de facturation partielles.
*   **Données sécurisées :** Aucun numéro de carte bancaire complet, mot de passe du panneau de contrôle, jeton d'authentification REST API ou question de sécurité n'a été dérobé.
*   **Vulnérabilité de stockage :** Les mots de passe easyMail étaient stockés sous forme de hashes **SHA-256 sans sel (unsalted)**, rendant les mots de passe faibles vulnérables aux attaques par force brute hors ligne. 
*   **Contexte :** Il n'existe pas de CVE spécifique liée à cet incident, celui-ci résultant d'une compromission directe des systèmes de l'entreprise et d'une gestion sous-optimale des secrets tiers.

**Recommandations immédiates :**
1.  **Rotation des clés AWS :** Tous les clients utilisant l'intégration *easyRoute53* doivent impérativement supprimer leurs anciennes clés AWS et en générer de nouvelles.
2.  **Audit de sécurité AWS :** Examiner l'historique *CloudTrail* et la configuration *IAM* pour détecter toute activité non autorisée, rôle ou politique créé récemment dans les comptes liés.
3.  **Réinitialisation des mots de passe :** Changer le mot de passe du service easyMail et de tout autre service utilisant le même mot de passe.
4.  **Bonnes pratiques :** Privilégier l'utilisation de **rôles IAM et d'identifiants temporaires** plutôt que des clés d'accès longue durée pour accorder des permissions à des services tiers, conformément aux recommandations de sécurité d'AWS.

---
[Source](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html){:target="_blank"}
