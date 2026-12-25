---
title: 'iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap'
date: 2026-12-25
permalink: /posts/2026/12/25/ios-certificate-flaw-could-let-nearby-attackers-force-iphones-to-open-airdrop-pdfs-without-a-tap/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans AirDrop : contournement de l'authentification iOS

Une faille dans la bibliothèque BoringSSL utilisée par Apple permettait à un attaquant à proximité d'usurper l'identité du propriétaire d'un iPhone via AirDrop. Cette vulnérabilité autorisait l'envoi automatique de fichiers (comme des PDF) qui s'ouvraient sans aucune interaction de l'utilisateur, même lorsque le réglage de réception était limité aux contacts.

**Points clés :**
*   **Mécanisme d'attaque :** En exploitant une erreur de traitement des certificats lors du handshake TLS, l'attaquant forçait l'appareil à croire que l'expéditeur était le propriétaire légitime (le même compte Apple), déclenchant ainsi l'acceptation automatique.
*   **Risque accru :** L'ouverture automatique du fichier n'était que la première étape. Les chercheurs ont démontré qu'une telle faille pouvait être chaînée avec d'autres exploits (exécution de code, évasion de bac à sable) pour prendre le contrôle total de l'appareil.
*   **Persistance des risques :** Bien que le correctif logiciel soit disponible, le vol de clés privées RSA (non stockées dans la Secure Enclave) permet toujours des attaques indépendantes de cette faille spécifique.

**Vulnérabilité identifiée :**
*   **CVE-2026-114015** (Score CVSS 8.1) : Erreur de parsing dans l'implémentation de BoringSSL sur iOS.

**Recommandations :**
*   **Mise à jour immédiate :** Installer iOS 27.3.1 (ou les versions correctives correspondantes pour les appareils plus anciens) sur **tous** les appareils liés au même compte Apple.
*   **Durcissement :** Désactiver complètement AirDrop ("Réception désactivée") sur les appareils ne pouvant pas être mis à jour ou en cas de compromission suspectée.
*   **Prudence :** Refuser systématiquement toute demande AirDrop inattendue, même si le nom de l'expéditeur semble familier.
*   **Protection :** Le mode "Isolement" (Lockdown Mode) bloque l'acceptation automatique des fichiers AirDrop et constitue une mesure de défense efficace.

---
[Source](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html){:target="_blank"}
