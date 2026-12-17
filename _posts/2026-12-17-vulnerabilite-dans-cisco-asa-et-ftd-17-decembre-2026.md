---
title: 'Vulnérabilité dans Cisco ASA et FTD (17 décembre 2026)'
date: 2026-12-17
permalink: /posts/2026/12/17/vulnerabilite-dans-cisco-asa-et-ftd-17-decembre-2026/
tags:
- veille-cyber
- certfr
---
### Vulnérabilité critique dans Cisco ASA et FTD

**Points clés**
* Une vulnérabilité critique affecte le serveur Web du VPN des équipements Cisco ASA et FTD.
* Elle permet à un attaquant non authentifié de provoquer un déni de service (DoS) ou d'exécuter du code arbitraire avec les privilèges *root*.
* L'exploitation active de cette faille a été confirmée par Cisco.
* Les équipements sont exposés si les services « VPN d'accès distant IKEv2 » ou « VPN SSL » sont activés.

**Vulnérabilité**
* **CVE-2026-131524** : Exécution de code arbitraire et déni de service à distance.

**Recommandations**
* **Mise à jour immédiate** : Appliquer les correctifs fournis par Cisco en mettant à jour vers la version la plus récente disponible pour les gammes ASA (versions 9.16.x à 9.24.x) et FTD (versions 7.0.x à 10.1.x).
* **Durcissement** : Se référer au guide de durcissement Cisco ASA et FTD publié en septembre 2026.
* **Veille de sécurité** : Consulter l'avis CERTFR-2026-AVI-1742 pour prendre en compte d'autres vulnérabilités connexes affectant ces mêmes équipements.

---
[Source](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-023/){:target="_blank"}
