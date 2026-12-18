---
title: 'Vulnérabilité dans Sonicwall Secure Mobile Access 1000 (18 décembre 2026)'
date: 2026-12-18
permalink: /posts/2026/12/18/vulnerabilite-dans-sonicwall-secure-mobile-access-1000-18-decembre-2026/
tags:
- veille-cyber
- certfr
---
### Vulnérabilité critique dans SonicWall SMA 1000

Une faille de sécurité majeure permet à un attaquant distant non authentifié de contourner l'authentification de l'interface de gestion REST sur les boîtiers SonicWall SMA 1000. L'exploitation réussie donne accès à la configuration de l'appareil et permet potentiellement une prise de contrôle totale du système via SSH. Des tentatives d'exploitation actives ont déjà été rapportées.

**Vulnérabilité**
*   **CVE-2026-152654** : Contournement de l'authentification sur l'API REST des équipements SMA 1000.

**Points clés**
*   **Systèmes affectés** : Modèles SMA 6210, 7210 et 8200v (versions 12.4.x antérieures à 12.4.3-04052).
*   **Impact** : Lecture de configuration, modification des paramètres de sécurité et risque de compromission complète du système d'exploitation.
*   **Exposition** : Risque aggravé si l'interface de gestion ou le service SSH sont accessibles depuis Internet.

**Recommandations**
*   **Application immédiate** : Installer le correctif fourni par SonicWall.
*   **Sécurisation immédiate (si patch impossible)** : 
    *   Restreindre l'accès à l'interface de gestion aux réseaux d'administration de confiance via pare-feu ou ACL.
    *   Bloquer le port TCP 22 (SSH) au niveau du pare-feu amont et restreindre l'accès à des IP sources spécifiques.
*   **Audit de sécurité** : Vérifier les journaux applicatifs et système à la recherche d'activités suspectes : connexions SSH non autorisées, modifications inexpliquées de la configuration, création de comptes ou changements dans les clés SSH autorisées.

---
[Source](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-024/){:target="_blank"}
