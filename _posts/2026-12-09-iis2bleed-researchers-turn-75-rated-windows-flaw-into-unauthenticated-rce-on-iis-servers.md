---
title: 'IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers'
date: 2026-12-09
permalink: /posts/2026/12/09/iis2bleed-researchers-turn-75-rated-windows-flaw-into-unauthenticated-rce-on-iis-servers/
tags:
- veille-cyber
- hackernews
---
### IIS2Bleed : Vulnérabilité critique d'exécution de code sur IIS

Une faille de sécurité dans le pilote Windows **HTTP.sys**, nommée **IIS2Bleed**, permet à un attaquant non authentifié de lire la mémoire vive (heap) d'un serveur IIS et, dans certains cas, d'exécuter du code à distance (RCE).

**Points clés :**
*   **Mécanisme :** La vulnérabilité exploite une erreur de gestion des requêtes HTTP/2 et HTTP/3 portant sur plusieurs segments d'un même fichier. Le pilote renvoie des données situées au-delà de la fin du fichier, incluant des fragments de mémoire du processus serveur.
*   **Impact :** La fuite peut révéler des informations sensibles (clés de chiffrement `machineKey`, mots de passe de base de données). L'utilisation de ces clés permet de forger des données d'authentification et de prendre le contrôle du serveur.
*   **Risque accru :** Bien que Microsoft ait attribué un score de 7.5 (fuite d'informations), la chaîne d'attaque complète pour obtenir une RCE est jugée critique par les chercheurs. Une seule requête malveillante peut également provoquer le plantage du serveur.

**Vulnérabilité identifiée :**
*   **CVE-2026-145705** : Fuite de mémoire dans HTTP.sys affectant IIS et tout service Windows utilisant HTTP/2 ou HTTP/3.

**Recommandations :**
1.  **Application des correctifs :** Installer immédiatement les mises à jour de sécurité publiées par Microsoft.
2.  **Atténuation temporaire :** Si le patch ne peut être appliqué immédiatement, désactiver les protocoles HTTP/2 et HTTP/3 dans `HTTP.sys` et redémarrer le serveur.
3.  **Rotation des secrets :** Une fois le système corrigé, procéder impérativement à une rotation des `machineKeys` ASP.NET et des mots de passe présents dans les fichiers de configuration, car ils auraient pu être compromis avant le déploiement du correctif.
4.  **Audit :** En cas de suspicion d'exploitation (détection d'erreurs 404 sur les noms courts 8.3 comme `WEB~1.CON` suivies de réponses 206, ou crashs répétés de `HTTP.sys`), le serveur doit être considéré comme compromis et faire l'objet d'une analyse forensique complète.

---
[Source](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html){:target="_blank"}
