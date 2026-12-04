---
title: 'Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin'
date: 2026-12-04
permalink: /posts/2026/12/04/hackers-target-russia-and-belarus-with-eagerbee-backdoor-featuring-52-command-spy-plugin/
tags:
- veille-cyber
- hackernews
---
### Campagne d'espionnage cybernétique : EAGERBEE et ses plugins ciblent la Russie et la Biélorussie

Des chercheurs en cybersécurité ont identifié une recrudescence d'attaques ciblant des entités gouvernementales, scientifiques et commerciales en Russie et en Biélorussie. Ces campagnes utilisent une suite d'outils modulaires sophistiqués, principalement associés à des groupes de menace liés à la Chine.

**Points clés :**
*   **Backdoor EAGERBEE :** Découverte fin 2023, elle est utilisée pour la reconnaissance système et le déploiement de charges utiles secondaires.
*   **Plugin HiveMind :** Un module ajouté à EAGERBEE supportant 52 commandes, permettant une prise de contrôle totale (exfiltration, exécution de shell interactif, proxy SOCKS, manipulation de certificats).
*   **Infrastructure modulaire :** Les attaquants utilisent également **ShadowRelay** (implant furtif avec injection de paquets) et **PhantomNet** (backdoor historique).
*   **Techniques de persistance :** Utilisation de loaders spécifiques comme *WasmLoader* (mscoree.dll) et *Typhoon Loader*.
*   **Vecteurs d'attaque :** La compromission initiale a été observée via le détournement de mécanismes de mise à jour (ex: suite ViPNet), le sideloading de DLL, et l'exploitation de vulnérabilités sur serveurs Microsoft Exchange.

**Vulnérabilité exploitée :**
*   **CVE-2020-0688 :** Vulnérabilité de désérialisation dans le paramètre `VIEWSTATE` des serveurs ASP.NET, permettant une exécution de code à distance.

**Recommandations :**
*   **Mise à jour des systèmes :** Corriger impérativement les vulnérabilités connues sur les serveurs Microsoft Exchange et les applications ASP.NET.
*   **Surveillance des logs :** Détecter l'usage de processus légitimes détournés, notamment l'outil `plink.exe` renommé ou utilisé pour établir des tunnels SSH inversés.
*   **Gestion des mises à jour :** Vérifier l'intégrité des processus de mise à jour logicielle tiers (supply chain) pour éviter les attaques de type *HelloNet*.
*   **Filtrage réseau :** Surveiller les communications sortantes vers des adresses IP suspectes et limiter les flux proxy SOCKS non autorisés.
*   **Analyse mémoire :** Rechercher des injections de shellcode suspectes dans `cmd.exe` et `powershell.exe`, ainsi que la présence de modules chargés en mémoire (ShadowRelay).

---
[Source](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html){:target="_blank"}
