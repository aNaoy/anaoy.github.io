---
title: 'Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365'
date: 2026-12-21
permalink: /posts/2026/12/21/ivanti-takes-cloud-itsm-offline-after-attackers-use-stolen-credentials-to-access-microsoft-365/
tags:
- veille-cyber
- hackernews
---
### Compromission de la plateforme Cloud ITSM d'Ivanti : Vol d'identifiants et accès Microsoft 365

Ivanti a suspendu préventivement son service Cloud ITSM après la découverte d'une attaque ayant permis d'exfiltrer des identifiants (secrets d'applications, clés API) utilisés pour les intégrations avec les systèmes clients. Les attaquants ont exploité ces identifiants pour accéder aux environnements Microsoft 365 de certains clients, contournant ainsi l'authentification multifacteur (MFA).

**Points clés :**
*   **Vecteur d'attaque :** Utilisation d'identifiants d'intégration volés (secrets d'applications) pour usurper l'identité des services connectés (email, répertoires).
*   **Impact :** Accès non autorisé à des ressources Microsoft Graph (lecture/écriture d'emails, accès aux répertoires) limité aux permissions accordées aux applications compromises.
*   **État du service :** Le service Cloud ITSM est actuellement hors ligne, sans date de rétablissement définie.
*   **Origine de l'attaque :** Activités malveillantes détectées depuis le 12 décembre, potentiellement orchestrées par des outils automatisés (mention de l'outil "ARTEX").

**Vulnérabilités :**
*   Aucune vulnérabilité type Zero-Day n'est suspectée pour cette attaque spécifique.
*   *Note contextuelle :* Bien que Ivanti ait récemment corrigé **CVE-2026-126124** (RCE, CVSS 10.0), aucun lien direct n'a été établi entre cette faille et l'incident actuel.

**Recommandations pour les clients :**
1.  **Rotation immédiate :** Renouveler tous les secrets d'applications, clés API et identifiants de comptes de service partagés avec Ivanti ITSM.
2.  **Audit des logs :** Analyser les journaux de connexion et les requêtes Microsoft Graph depuis le 12 décembre, en ciblant particulièrement les permissions `Mail.ReadWrite`, `Mail.Send`, `User.Read.All` et `Directory.Read.All`.
3.  **Réduction des privilèges :** Appliquer le principe du moindre privilège aux applications intégrées.
4.  **Filtrage réseau :** Bloquer les adresses IP suspectes listées dans l'avis de sécurité d'Ivanti et envisager un géofencing des régions identifiées comme sources d'attaque (Hong Kong, Chine, Singapour).

---
[Source](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html){:target="_blank"}
