---
title: 'Detecting Police Cars Using Wi-Fi and Bluetooth'
date: 2026-12-04
permalink: /posts/2026/12/04/detecting-police-cars-using-wi-fi-and-bluetooth/
tags:
- veille-cyber
- schneier
---
### Détection de véhicules officiels par analyse du spectre sans fil

L'application Android SØPHIA permet d'identifier la présence de véhicules de police banalisés en détectant les émissions électromagnétiques générées par leurs équipements électroniques embarqués (caméras, routeurs, systèmes télématiques).

**Points clés :**
* **Fonctionnement :** L'application analyse les signaux Wi-Fi et Bluetooth émis par les périphériques de communication intégrés aux véhicules.
* **Limites :** La détection repose sur des correspondances de signaux ou de fabricants et ne garantit pas l'identité du propriétaire ou l'usage précis de l'appareil.
* **Nature du risque :** Les véhicules modernes agissent comme des nœuds réseau mobiles, rendant leur signature électronique difficile à masquer malgré une apparence extérieure anonyme.

**Vulnérabilités :**
* Aucune CVE spécifique n'est associée à cette technologie, car il s'agit d'une exploitation de la **fuite d'informations par émission radio (RF leakage)** inhérente aux protocoles de connexion sans fil (Wi-Fi/Bluetooth) toujours actifs.

**Recommandations :**
* **Pour les flottes :** Désactiver les interfaces de découverte automatique (Bluetooth/Wi-Fi) des équipements embarqués lorsqu'ils ne sont pas activement utilisés.
* **Sécurisation réseau :** Utiliser des configurations masquant les identifiants de diffusion (SSID) ou restreindre la visibilité des adresses MAC pour limiter la signature électronique des véhicules.
* **Confidentialité :** Les utilisateurs de ce type d'outil doivent garder à l'esprit que la détection d'un signal ne constitue pas une preuve formelle d'activité policière, mais une simple corrélation contextuelle.

---
[Source](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html){:target="_blank"}
