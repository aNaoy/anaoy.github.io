---
title: 'New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA'
date: 2026-12-22
permalink: /posts/2026/12/22/new-demon-cookies-phishing-kit-enables-microsoft-365-account-takeover-despite-mfa/
tags:
- veille-cyber
- hackernews
---
### Découverte du kit de phishing « Demon Cookies » ciblant Microsoft 365

**Points clés :**
*   **Nouvelle menace :** Le kit « Demon Cookies » utilise une technique d'interception (AitM - *Adversary-in-the-Middle*) pour contourner l'authentification multifacteur (MFA) sur Microsoft 365.
*   **Mode opératoire :** Les victimes sont leurrées par de faux documents (ex: Adobe Sign). Le kit utilise une validation locale dans le navigateur pour simuler un code de vérification, avant de rediriger l'utilisateur vers une page de connexion Microsoft 365 frauduleuse pour récolter les identifiants et les jetons de session.
*   **Infrastructures :** Le kit utilise des panneaux d'administration (v3.5.9) déployés mondialement, développés avec l'assistance d'IA.
*   **Tendances observées :** Une multiplication des plateformes de *Phishing-as-a-Service* (PhaaS) sophistiquées, intégrant parfois des outils de *vishing* (phishing vocal) via Telegram, ainsi que des techniques de dissimulation avancées (vérifications côté serveur et pages leurres).

**Vulnérabilités :**
*   Il ne s'agit pas d'une vulnérabilité logicielle spécifique (CVE), mais d'une exploitation de la confiance utilisateur et du détournement de jetons de session (session hijacking), rendant le MFA traditionnel inefficace contre l'interception en temps réel.

**Recommandations :**
*   **Formation des utilisateurs :** Sensibiliser à la vigilance face aux invitations de calendrier ou documents inattendus, même s'ils semblent provenir de services légitimes (Adobe, Microsoft).
*   **Authentification robuste :** Privilégier les clés de sécurité matérielles (FIDO2/WebAuthn), qui sont résistantes au phishing AitM, contrairement aux codes OTP ou aux notifications push.
*   **Accès conditionnel :** Mettre en œuvre des politiques d'accès conditionnel strictes dans Microsoft 365 pour limiter les connexions basées sur des critères de conformité des appareils et des localisations géographiques.
*   **Surveillance :** Surveiller les comportements anormaux, comme des connexions successives provenant de zones géographiques incohérentes ou des enregistrements d'appareils non autorisés.

---
[Source](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html){:target="_blank"}
