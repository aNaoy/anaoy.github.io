---
title: 'Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups'
date: 2026-12-10
permalink: /posts/2026/12/10/apache-patches-critical-http2-flaw-that-could-allow-rce-on-servers-using-reverse-dns-lookups/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans le module HTTP/2 d'Apache

L'Apache Software Foundation a corrigé une faille critique dans le serveur HTTP Apache, affectant le module `mod_http2` utilisé pour la gestion du trafic HTTP/2. Cette vulnérabilité permet à un attaquant distant de corrompre la mémoire du serveur, provoquant le plantage des processus enfants et ouvrant la voie à une exécution de code à distance (RCE).

**Points clés :**
*   **Conditions d'exploitation :** La vulnérabilité nécessite que le serveur ait le protocole HTTP/2 activé et qu'il effectue des recherches DNS inversées (reverse DNS lookups) sur l'adresse IP du client (notamment via la directive `Require host`).
*   **Historique :** Le bug affecte les versions 2.4.17 à 2.4.71, couvrant plus d'une décennie de déploiements.
*   **Autres risques :** La mise à jour corrige également une vulnérabilité « use-after-free » dans `mod_ssl` (CVE-2026-130807) pouvant entraîner le plantage du serveur ou une exécution de code via une erreur TLS.

**Vulnérabilités identifiées :**
*   **CVE-2026-137827 :** Faille critique dans `mod_http2` liée à une mauvaise gestion des requêtes parallèles lors de résolutions DNS inverses.
*   **CVE-2026-130807 :** Faille importante dans `mod_ssl` permettant un crash ou une exécution de code via une erreur TLS.

**Recommandations :**
*   **Mise à jour immédiate :** Passer à la version **2.4.72**, qui corrige cette faille ainsi que 13 autres vulnérabilités.
*   **Distribution Linux :** Surveiller les correctifs fournis par les gestionnaires de paquets de votre distribution (ex: Debian 12 dispose déjà d'un package corrigé).
*   **Atténuation :** Bien que la désactivation de HTTP/2 empêche l'exploitation de la CVE-2026-137827, la mise à jour reste indispensable pour protéger le serveur contre les autres vulnérabilités traitées dans la même version. Il n'existe pas de solution de contournement temporaire recommandée sans risque pour la sécurité.

---
[Source](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html){:target="_blank"}
