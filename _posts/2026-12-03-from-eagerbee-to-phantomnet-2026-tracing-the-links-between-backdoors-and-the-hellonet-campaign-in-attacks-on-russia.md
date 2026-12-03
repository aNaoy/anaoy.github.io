---
title: 'From EAGERBEE to PhantomNet 2026: tracing the links between backdoors and the HelloNet campaign in attacks on Russia'
date: 2026-12-03
permalink: /posts/2026/12/03/from-eagerbee-to-phantomnet-2026-tracing-the-links-between-backdoors-and-the-hellonet-campaign-in-attacks-on-russia/
tags:
- veille-cyber
- securelist
---
### Analyse des chaînes d'attaques : EAGERBEE, ShadowRelay et PhantomNet

Des recherches récentes ont mis en évidence une interconnexion étroite entre trois backdoors modulaires — **EAGERBEE**, **ShadowRelay** et **PhantomNet** — au sein de la campagne d'espionnage **HelloNet**. Attribuée avec une confiance modérée au groupe russophone **CoughingDown**, cette infrastructure complexe cible principalement des entités gouvernementales, scientifiques et industrielles en Russie et en Biélorussie.

#### Points clés
*   **Évolution des outils :** Découverte du plugin « HiveMind » pour EAGERBEE (plus de 50 commandes) et d'une version 2026 de PhantomNet utilisant un nouveau loader, « WasmLoader ».
*   **Chaîne d'infection :** Les attaquants utilisent PhantomNet ou ShadowRelay pour déployer EAGERBEE, établissant ainsi une persistance multi-niveaux.
*   **Tactiques de dissimulation :** Utilisation intensive du vol de jetons (tokens) de processus légitimes, de tunnels SSH inversés (via plink renommé) et de contournements spécifiques aux protections ViPNet.
*   **Modes opératoires inédits :** PhantomNet introduit des fonctions « Cascade » (relais de trafic entre systèmes compromis) et « HideNet » (injection de shellcode dans des processus système).

#### Vulnérabilités et vecteurs
Bien que l'article n'exploite pas de CVE spécifiques (les attaques reposent sur des techniques post-exploitation avancées et des outils légitimes détournés), les vulnérabilités exploitées concernent :
*   **Logiciels de sécurité :** Contournement des contrôles d'application ViPNet via des outils internes et des appels API non documentés.
*   **Persistance :** Enregistrement de services malveillants masqués sous des noms de composants système (ex: `Ntmssvc`, `Irmon`).
*   **Exécution :** Utilisation de `CreateRemoteThread` et `VirtualAllocEx` pour l'injection de code en mémoire.

#### Recommandations
*   **Surveillance réseau :** Bloquer ou surveiller les connexions sortantes vers les adresses IP/domaines associés (ex: `top.argshipgis[.]com`, `176.32.39[.]195`).
*   **Analyse des services :** Auditer les services Windows enregistrés, en particulier ceux utilisant `svchost.exe` avec des paramètres suspects ou des DLL situées dans des répertoires temporaires (`%TEMP%`, `%PUBLIC%\Libraries`).
*   **Contrôle des processus :** Détecter l'usage détourné de clients SSH (plink, etc.) renommés et surveiller les appels API suspects vers les composants de sécurité (ViPNet).
*   **Gestion des logs :** Rechercher l'exécution de scripts PowerShell ou de commandes `wmic` créant des processus à partir de répertoires non standards.
*   **Segmentation :** Restreindre l'accès sortant depuis les serveurs critiques pour limiter l'efficacité des tunnels de communication (Cascade mode).

---
[Source](https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/){:target="_blank"}
