---
title: 'Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory'
date: 2026-12-12
permalink: /posts/2026/12/12/microsoft-details-shadowwraith-windows-backdoor-that-compiles-and-runs-c-in-memory/
tags:
- veille-cyber
- hackernews
---
### Analyse du backdoor ShadowWraith : Menace persistante du groupe Turla

Le groupe d'espionnage russe Turla (identifié sous le nom de *Secret Blizzard* par Microsoft) déploie un nouveau backdoor baptisé **ShadowWraith**. Ce logiciel malveillant .NET se distingue par sa capacité à compiler et exécuter dynamiquement du code C# en mémoire, permettant aux attaquants d'adapter le comportement du malware après l'infection.

**Points clés :**
*   **Mécanisme d'exécution :** Le backdoor peut exécuter des blocs de code ponctuellement ou les compiler en modules persistants en mémoire.
*   **Architecture modulaire :** Il utilise des configurations XML pour gérer ses serveurs de commande, avec un chiffrement robuste (AES 32-octets, RSA et signatures numériques).
*   **Cibles :** Le groupe vise principalement les ministères des affaires étrangères, les ambassades, les institutions gouvernementales et le secteur de la défense, principalement en Asie, au Moyen-Orient et en Ukraine.
*   **Écosystème :** ShadowWraith fait partie d'un arsenal plus large incluant d'autres outils comme *Kazuar*, *FrostyStash* (STOCKSTAY) et *FrostyMorph* (K1MORPHER).

**Vulnérabilités :**
*   Aucune CVE spécifique n'est exploitée ; le rapport se concentre sur les capacités techniques du malware lui-même plutôt que sur une faille d'entrée logicielle.

**Recommandations :**
*   **Détection :** Utiliser les solutions Microsoft Defender (identifications : *Backdoor:Win64/ShadowWraith.A!dha* et *Backdoor:MSIL/ShadowWraith.B!dha*).
*   **Analyse :** Microsoft a publié un outil de dés-obfuscation pour *FrostyMorph* sur son dépôt GitHub officiel pour aider les équipes de sécurité à analyser les échantillons capturés (à manipuler exclusivement dans un environnement sandbox sécurisé).
*   **Durcissement :** Configurer les règles de pare-feu pour bloquer ou restreindre strictement les connexions RDP sortantes vers des réseaux publics afin de limiter les capacités de communication des implants.

---
[Source](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html){:target="_blank"}
