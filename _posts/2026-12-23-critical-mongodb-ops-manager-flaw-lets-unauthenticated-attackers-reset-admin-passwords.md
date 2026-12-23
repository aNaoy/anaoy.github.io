---
title: 'Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords'
date: 2026-12-23
permalink: /posts/2026/12/23/critical-mongodb-ops-manager-flaw-lets-unauthenticated-attackers-reset-admin-passwords/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans MongoDB Ops Manager : Risque de prise de contrôle totale

Une faille critique dans MongoDB Ops Manager permet à un attaquant non authentifié de réinitialiser le mot de passe de n'importe quel utilisateur, y compris celui du « Global Owner » (l'administrateur suprême). Cette vulnérabilité repose sur une erreur de traitement des caractères Unicode (insensibilité à la casse) lors de la réinitialisation de mot de passe, permettant à un compte « jumeau » de détourner les accès.

**Points clés :**
*   **Gravité :** Critique (Score CVSS 9.8).
*   **Impact :** L'attaquant peut obtenir un contrôle administratif complet, modifier des données sur l'ensemble des organisations et projets, et évincer les propriétaires légitimes.
*   **Origine :** Une mauvaise gestion de la casse des caractères lors de la réinitialisation du mot de passe.
*   **Cibles :** Installations d'Ops Manager où l'inscription libre des utilisateurs est activée (paramètre par défaut). Les versions 8.0.29 et 9.0.3 sont confirmées comme vulnérables.

**Vulnérabilité identifiée :**
*   **CVE-2026-155101**

**Recommandations :**
*   **Restreindre les inscriptions :** Désactiver l'inscription libre en définissant le paramètre `mms.user.invitationOnly` sur `true`. Bien que cela ne garantisse pas une protection totale contre l'exploitation, cela limite considérablement la surface d'attaque.
*   **Surveillance des logs :** Auditer régulièrement les journaux d'événements pour détecter toute activité suspecte liée aux événements `PASSWORD_RESET_EMAIL_SENT_AUDIT`, `PASSWORD_RESET_AUDIT` ou `PASSWORD_UPDATED_AUDIT`.
*   **Contact fournisseur :** Étant donné qu'aucun correctif public n'est encore répertorié, les administrateurs doivent contacter directement le support MongoDB pour confirmer la disponibilité d'un correctif ou d'un hotfix spécifique à leur installation.

---
[Source](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html){:target="_blank"}
