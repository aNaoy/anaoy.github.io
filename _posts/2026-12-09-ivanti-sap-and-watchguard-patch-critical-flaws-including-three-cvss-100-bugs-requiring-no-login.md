---
title: 'Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login'
date: 2026-12-09
permalink: /posts/2026/12/09/ivanti-sap-and-watchguard-patch-critical-flaws-including-three-cvss-100-bugs-requiring-no-login/
tags:
- veille-cyber
- hackernews
---
### Alertes de sécurité critiques : Ivanti, SAP et WatchGuard corrigent des failles majeures

Les éditeurs Ivanti, SAP et WatchGuard ont récemment publié des correctifs pour des vulnérabilités critiques, dont trois affichant un score CVSS maximal de 10.0, permettant une exploitation sans authentification préalable.

#### Points clés
*   **Gravité exceptionnelle :** Plusieurs failles critiques permettent l'exécution de code à distance ou l'accès non autorisé à des données sensibles sans identifiants.
*   **Usage de l'IA :** Les éditeurs ont utilisé des modèles d'IA pour identifier certaines de ces vulnérabilités complexes, complétant les outils de test traditionnels.
*   **Urgence :** Bien qu'aucune exploitation active ne soit signalée pour Ivanti et WatchGuard, le risque lié aux accès non authentifiés impose une mise à jour immédiate des systèmes concernés.

#### Vulnérabilités majeures
*   **Ivanti ITSM :** `CVE-2026-126124` (CVSS 10.0) – Désérialisation de données non fiables permettant l'exécution de code à distance.
*   **SAP Commerce Cloud :** `CVE-2026-120171` (CVSS 10.0) – Accès non autorisé via les modules yForms suite à un problème de configuration.
*   **SAP BTP Kyma :** `CVE-2026-120164` (CVSS 10.0) – Contournement de l'autorisation dans l'API Gateway via des règles APIRule v2 contradictoires.
*   **Ivanti Virtual Traffic Manager :** `CVE-2026-141275` (CVSS 9.8) – Contournement de l'authentification administrateur.
*   **WatchGuard System Manager :** `CVE-2026-142511` (CVSS 9.9) – Accès non authentifié à la configuration et aux paramètres du serveur.
*   **WatchGuard Firebox :** `CVE-2026-93887` et `CVE-2026-133164` (CVSS 9.3) – Corruption de mémoire dans le processus VPN permettant l'exécution de code.

#### Recommandations
1.  **Application des correctifs :** Installez les mises à jour logicielles les plus récentes fournies par chaque éditeur (versions 2026.x ou correctifs spécifiques mentionnés dans les bulletins de sécurité).
2.  **Procédures post-patch :** Pour SAP Commerce Cloud, il est impératif de reconstruire et redéployer les applications après l'application du correctif.
3.  **Durcissement réseau :** Pour les produits comme le Virtual Traffic Manager, limitez l'accès à l'interface d'administration aux seules adresses IP de confiance et isolez-la sur un réseau interne dédié en attendant la mise à jour complète.
4.  **Audit des firewalls :** Soyez vigilant sur les modèles anciens (ex: WatchGuard T15/T35) pour lesquels des correctifs complets ne sont pas toujours disponibles pour certaines vulnérabilités.

---
[Source](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html){:target="_blank"}
