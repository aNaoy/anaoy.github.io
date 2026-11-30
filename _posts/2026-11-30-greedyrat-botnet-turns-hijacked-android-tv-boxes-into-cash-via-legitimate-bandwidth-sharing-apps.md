---
title: 'GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps'
date: 2026-11-30
permalink: /posts/2026/11/30/greedyrat-botnet-turns-hijacked-android-tv-boxes-into-cash-via-legitimate-bandwidth-sharing-apps/
tags:
- veille-cyber
- hackernews
---
### Le botnet GreedyRat : La monétisation illicite des box Android TV

Le botnet **GreedyRat** détourne des centaines de milliers de boîtiers Android TV et de projecteurs bas de gamme pour générer des revenus illégaux. En exploitant des services légitimes de partage de bande passante (tels que Honeygain, Pawns.app ou Repocket), les attaquants utilisent les connexions résidentielles des victimes comme serveurs proxy pour un profit estimé à plus de 500 000 RMB par mois.

#### Points clés
*   **Étendue :** Plus de 100 000 nœuds actifs quotidiennement, avec un pic historique observé à 450 000 appareils.
*   **Méthodes de monétisation :** Vente de bande passante résidentielle, clics publicitaires frauduleux, revente de proxy et location d'appareils sous forme de "fermes de téléphones cloud" (usurpation d'identité, IMEI et localisation GPS).
*   **Infection initiale :** Certains appareils sont infectés dès l'usine ou via des mises à jour de firmware malveillantes. Des boîtiers sont même commercialisés pré-infectés avec le slogan : « les boîtiers des autres dépensent de l'argent, les nôtres en gagnent ».
*   **Capacités malveillantes :** Au-delà du partage de bande passante, le malware permet d'exécuter des attaques DDoS, d'installer/supprimer des applications et d'ouvrir des accès via Android Debug Bridge (ADB).

#### Vulnérabilités et vecteurs
*   **Firmware compromis :** Utilisation de canaux de mise à jour légitimes pour pousser des charges malveillantes (ex: échantillon `daemon12138`).
*   **Persistance :** Processus camouflés (ex: `systemServer7`) qui redémarrent automatiquement s'ils sont terminés.
*   **CVE :** Aucune CVE spécifique n'est mentionnée, car l'attaque repose sur des portes dérobées intégrées au niveau du firmware ou des applications préinstallées.

#### Recommandations pour les utilisateurs
*   **Vérification des adresses MAC :** Inspectez si l'adresse MAC de votre appareil commence par l'un des préfixes OUI suivants (souvent associés au matériel compromis) :
    *   `c4:2a:fe`
    *   `cc:f3:05`
    *   `00:1a:79`
    *   `68:1d:ef`
*   **Vigilance matérielle :** Soyez attentif aux comportements suspects, tels que des ralentissements inexpliqués, des blocages de l'appareil ou une surconsommation de bande passante.
*   **Modèles à risque :** Une prudence accrue est recommandée pour les modèles T95MAX, T95N, MXQ PRO, A95X F3, HK1 RBOX et les projecteurs hy320 utilisant le firmware TXCZ.

---
[Source](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html){:target="_blank"}
