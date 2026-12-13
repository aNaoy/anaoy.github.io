---
title: 'China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200'
date: 2026-12-13
permalink: /posts/2026/12/13/china-linked-hackers-use-nepal-tibet-flood-lures-in-sliver-phishing-campaign-targeting-over-200/
tags:
- veille-cyber
- hackernews
---
### Espionnage cybernétique : La campagne StormBamboo cible la communauté tibétaine

Le groupe de cyber-espionnage **StormBamboo** (lié à la Chine) a orchestré des campagnes de hameçonnage ciblées en exploitant les inondations survenues au Népal et au Tibet en août 2026. Plus de 200 organisations, principalement tibétaines et népalaises, ont été visées par des emails frauduleux envoyés depuis des comptes compromis d'entités gouvernementales, contenant des liens vers des sites web indiens légitimes également piratés.

**Points clés :**
*   **Mode opératoire :** Utilisation d'archives imbriquées (ZIP dans un TAR.GZ) pour contourner les protections de sécurité Windows (Mark of the Web) et déployer le logiciel malveillant **HEADACHE** (dropper/loader).
*   **Charge utile :** HEADACHE télécharge et exécute le framework d'implant **Sliver** pour prendre le contrôle des systèmes.
*   **Techniques variées :** Le groupe utilise aussi le chargement latéral de DLL (DLL sideloading), des documents Word contenant des objets OLE malveillants et de faux sites VPN pour distribuer divers backdoors (VShell, NIMPLANT).
*   **Outils diversifiés :** L'arsenal comprend une vaste gamme de logiciels malveillants (MACMA, Nightdoor, POCOSTICK, etc.) ciblant Windows, Linux et Android.

**Vulnérabilités et vecteurs d'attaque :**
*   **Contournement MoTW (Mark of the Web) :** L'extraction de fichiers via des archives imbriquées permet d'éviter l'avertissement de *Microsoft Defender SmartScreen*.
*   **Compromission d'infrastructure :** Utilisation de sites web gouvernementaux légitimes pour héberger des malwares, augmentant la crédibilité des leurres.
*   **Aucune CVE spécifique n'est mentionnée**, l'attaque reposant principalement sur l'ingénierie sociale et l'abus de fonctionnalités système légitimes.

**Recommandations :**
*   **Sensibilisation :** Former les utilisateurs à la méfiance envers les pièces jointes non sollicitées, même lorsqu'elles semblent provenir de sources officielles ou gouvernementales.
*   **Filtrage des archives :** Restreindre ou analyser rigoureusement les fichiers compressés imbriqués (ex: ZIP dans TAR.GZ) sur les passerelles de messagerie et au niveau des terminaux.
*   **Gestion des accès :** Appliquer le principe du moindre privilège pour empêcher l'exécution de droppers comme HEADACHE.
*   **Surveillance réseau :** Surveiller les communications vers des domaines suspects ou non classés et détecter les comportements anormaux liés au chargement latéral de DLL (sideloading).
*   **Mise à jour des outils de sécurité :** Maintenir les solutions EDR à jour pour détecter les signatures des backdoors mentionnés (Sliver, VShell, etc.).

---
[Source](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html){:target="_blank"}
