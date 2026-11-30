---
title: 'Will AI Break Cryptography This Week?'
date: 2026-11-30
permalink: /posts/2026/11/30/will-ai-break-cryptography-this-week/
tags:
- veille-cyber
- schneier
---
### L'impact de l'IA sur la pérennité de la cryptographie

Des rumeurs circulent concernant une percée majeure en cryptanalyse réalisée par des modèles d'IA, menant à la création du *Cryptography Incident Review Group* (CIRG) pour évaluer ces découvertes.

**Points clés :**
* **Distinction entre recherche et opérationnel :** Une percée théorique ne signifie pas nécessairement la fin immédiate du chiffrement opérationnel. Les experts conçoivent des systèmes en anticipant les avancées cryptanalytiques.
* **Vulnérabilité différentielle :** La cryptographie à clé publique, très mathématique, est jugée plus vulnérable que la cryptographie symétrique (ciphers, hash), qui repose sur une complexité non linéaire (« le fouillis ») difficile à modéliser par des méthodes purement mathématiques.
* **Le rôle des LLM :** Les IA pourraient accélérer les découvertes en connectant des domaines mathématiques jusqu'ici isolés. Toutefois, des problèmes anciens comme la factorisation (RSA) restent robustes en raison de décennies d'analyse humaine intensive.
* **Résilience :** En cas de défaillance de la cryptographie à clé publique, le passage vers des systèmes basés sur une cryptographie symétrique (avec gestion de clés centralisée) ou des protocoles « hors-bande » reste une solution viable pour maintenir la sécurité.

**Vulnérabilités :**
* Les algorithmes post-quantiques (basés sur les réseaux euclidiens/lattice) sont considérés comme plus vulnérables que les systèmes classiques (RSA, Diffie-Hellman) car leur fondement mathématique est plus récent et moins éprouvé.

**Recommandations :**
* **Prioriser la cryptographie symétrique :** En cas de crise majeure, augmenter la taille des clés et le nombre de rondes de chiffrement (ex: AES avec 512 bits) demeure la défense la plus solide contre des capacités de calcul « quasi divines ».
* **Diversification des systèmes de confiance :** Envisager des architectures de secours utilisant le partage de secret ou des protocoles de communication où la sécurité ne repose pas exclusivement sur une preuve mathématique universellement attaquable.

---
[Source](https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html){:target="_blank"}
