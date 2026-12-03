---
title: 'Iran-Linked Hackers Escalate Campaign Targeting U.S. and U.K. Water and Energy Systems'
date: 2026-12-03
permalink: /posts/2026/12/03/iran-linked-hackers-escalate-campaign-targeting-us-and-uk-water-and-energy-systems/
tags:
- veille-cyber
- hackernews
---
### Escalade des cyberattaques iraniennes contre les infrastructures critiques occidentales

Un groupe lié à l'Iran, identifié sous diverses appellations dont **TGR-STA-1128** (ou Cyber Av3ngers, GreenJuliett), mène une campagne sophistiquée ciblant les systèmes de contrôle industriel (ICS) dans les secteurs de l'eau et de l'énergie aux États-Unis et au Royaume-Uni. Ce collectif, opérant sous l'égide du Corps des gardiens de la révolution islamique, est passé d'attaques opportunistes de défiguration à des intrusions méthodiques visant à paralyser les services essentiels et mener une guerre psychologique.

**Points clés :**
*   **Stratégie multi-vendeurs :** Les attaquants exploitent des appareils exposés sur Internet, utilisant des protocoles industriels légitimes (comme le CIP) pour dissimuler leurs activités.
*   **Utilisation de l'IA :** Le sous-groupe *GreenJuliett* intègre l'IA pour automatiser la découverte de vulnérabilités, tester des identifiants et générer des scripts d'attaque.
*   **Infrastructure résiliente :** Le groupe utilise des serveurs VPS loués en Europe et clone des images disque pour maintenir une présence permanente.
*   **Sabotage physique :** Des preuves démontrent des manipulations de systèmes de réfrigération en France, visant à dégrader les stocks alimentaires par des cycles de chauffe forcés.

**Vulnérabilités et vecteurs d'attaque :**
*   **Exposition ICS/OT :** Cible prioritaire via des automates programmables (PLC) et des passerelles SCADA non sécurisés ou exposés sur le Web.
*   **Fortinet FortiGate :** Des tentatives d'exploitation de ces pare-feux ont été relevées dans plusieurs pays (Israël, pays du Golfe).
*   **Note :** L'article souligne une approche basée sur l'abus de logiciels légitimes des constructeurs pour contourner les solutions de sécurité traditionnelles.

**Recommandations :**
*   **Réduction de la surface d'attaque :** Isoler impérativement les systèmes de contrôle industriel (OT/ICS) des réseaux publics (Internet).
*   **Durcissement des accès :** Appliquer une authentification forte et restreindre l'accès aux interfaces de gestion des automates et passerelles.
*   **Surveillance réseau :** Détecter les transactions suspectes utilisant des protocoles industriels (EtherNet/IP, OPC) à partir de sources non autorisées.
*   **Gestion des correctifs :** Mettre à jour prioritairement les équipements réseau exposés (ex: firewalls) et surveiller les comportements anormaux sur les consoles d'ingénierie.

---
[Source](https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html){:target="_blank"}
