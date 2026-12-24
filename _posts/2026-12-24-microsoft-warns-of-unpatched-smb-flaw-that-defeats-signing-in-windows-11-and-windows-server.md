---
title: 'Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server'
date: 2026-12-24
permalink: /posts/2026/12/24/microsoft-warns-of-unpatched-smb-flaw-that-defeats-signing-in-windows-11-and-windows-server/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans le protocole SMB de Windows

Une faille de sécurité non corrigée dans le protocole SMB (Server Message Block) affecte les versions récentes de Windows 11 et Windows Server. Cette vulnérabilité permet à un attaquant d'intercepter une session signée avec l'algorithme AES-GMAC, de forger du trafic et d'accéder, modifier ou supprimer des fichiers sans authentification préalable.

**Points clés :**
* **Origine de la faille :** Un problème de réutilisation de "nonce" (valeur unique) dans l'algorithme AES-GMAC lors de la liaison de sessions via SMB Multichannel.
* **Nature :** Il s'agit d'une faiblesse du protocole SMB 3.1.1, également présente dans les implémentations Samba.
* **État :** Aucune exploitation active n'a été signalée, mais la vulnérabilité est publique. Microsoft travaille actuellement sur un correctif.
* **Risques spécifiques :** Sur les systèmes utilisant SMB sur RDMA, certaines mesures de contournement peuvent provoquer un arrêt critique du système (écran bleu).

**Vulnérabilité identifiée :**
* **CVE-2026-126983** (Score CVSS : 7.4 selon Microsoft, 8.1 selon Samba).

**Recommandations pour les administrateurs :**
En attendant la mise à jour officielle, Microsoft propose trois mesures de contournement, à choisir selon la configuration du serveur :

1.  **Exiger le chiffrement SMB :** La solution la plus recommandée et la seule compatible avec les systèmes utilisant SMB sur RDMA. Nécessite des clients compatibles SMB 3.0 ou supérieur.
2.  **Supprimer AES-GMAC des algorithmes de signature :** Force l'utilisation d'AES-CMAC. *Attention : ne pas appliquer sur les systèmes RDMA sous peine de crash système.*
3.  **Désactiver SMB Multichannel :** Une mesure impactant les performances réseau, mais efficace pour limiter l'exposition.

**Mesure complémentaire :** Si aucune des options précédentes n'est applicable, restreindre l'accès au port TCP 445 aux segments réseau de confiance pour limiter les risques d'interception.

---
[Source](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html){:target="_blank"}
