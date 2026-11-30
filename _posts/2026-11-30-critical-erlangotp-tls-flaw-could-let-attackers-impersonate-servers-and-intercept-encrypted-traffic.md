---
title: 'Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic'
date: 2026-11-30
permalink: /posts/2026/11/30/critical-erlangotp-tls-flaw-could-let-attackers-impersonate-servers-and-intercept-encrypted-traffic/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans l'implémentation TLS d'Erlang/OTP

Une faille de sécurité critique affecte le client TLS d'Erlang/OTP, permettant à un attaquant en position d'intercepteur (AitM) d'usurper l'identité d'un serveur légitime et d'intercepter ou de modifier des communications chiffrées, même lorsque l'authentification serveur est activée.

**Points clés :**
*   **Mécanisme :** La vulnérabilité permet de contourner les vérifications d'authentification lors d'une négociation TLS 1.2 en omettant l'envoi du certificat numérique. Le client accepte alors indûment la connexion comme authentifiée.
*   **Impact :** Risque élevé de compromission des données sensibles et de détournement de sessions TLS.

**Vulnérabilité identifiée :**
*   **CVE-2026-124286** (Score CVSS : 9.1/10).
*   **Versions affectées :** Erlang/OTP >= 17.0 et ssl >= 5.3.4.

**Recommandations :**
*   **Priorité absolue :** Mettre à jour vers les versions corrigées (OTP 29.0.3, 28.5.0.9, 27.3.4.14 ou versions ssl équivalentes).
*   **Solution alternative :** Restreindre les connexions au protocole **TLS 1.3**, qui n'est pas vulnérable à cette faille.
*   **Solution de dernier recours :** Si TLS 1.2 est impératif sans mise à jour possible, limiter le client aux suites de chiffrement RSA statiques. Cette méthode est déconseillée car elle prive de la confidentialité persistante (*forward secrecy*) et peut entraîner des échecs de connexion avec de nombreux serveurs modernes.

---
[Source](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html){:target="_blank"}
