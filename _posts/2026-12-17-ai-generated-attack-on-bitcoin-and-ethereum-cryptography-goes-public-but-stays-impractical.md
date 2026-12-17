---
title: 'AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical'
date: 2026-12-17
permalink: /posts/2026/12/17/ai-generated-attack-on-bitcoin-and-ethereum-cryptography-goes-public-but-stays-impractical/
tags:
- veille-cyber
- hackernews
---
### Menaces sur la cryptographie elliptique : Entre IA et urgence post-quantique

Un nouvel algorithme généré par une IA, prétendant résoudre le problème du logarithme discret sur les courbes elliptiques (utilisé par Bitcoin et Ethereum), a été rendu public. Bien que cette découverte soit présentée comme une avancée théorique, elle reste actuellement inexploitable pour briser les clés réelles, étant moins efficace que les attaques existantes. Le manque de vérification humaine et l'absence de preuves formelles complètes limitent sa crédibilité immédiate.

#### Points clés
* **Origine controversée :** L'algorithme a été généré par OpenAI Codex sans relecture humaine approfondie.
* **Faisabilité technique :** Le coût de calcul estimé (2^151 opérations) dépasse largement les capacités actuelles des attaquants et des machines.
* **Contexte de vulnérabilité :** Plusieurs entreprises (OpenAI, Anthropic) et la Fondation Ethereum signalent séparément des faiblesses inédites dans la cryptographie actuelle, poussant vers une accélération de la transition post-quantique.
* **Risque spécifique :** La courbe BN254 est jugée vulnérable, entraînant des appels au retrait immédiat des fonds pour les utilisateurs de protocoles comme Tornado Cash.

#### Vulnérabilités identifiées
* **Courbe BN254 :** Jugée non sécurisée contre des ordinateurs classiques, nécessitant une migration urgente des actifs.
* **Fragilité des signatures :** Les adresses ayant déjà révélé leur clé publique sont les plus exposées lors d'une transaction, car elles sont théoriquement vulnérables à une future attaque algorithmique performante.

#### Recommandations
* **Utilisateurs de Tornado Cash / BN254 :** Retirer les fonds de manière calme vers de nouvelles adresses, sans partager de clés privées.
* **Institutions et détenteurs de grands volumes :** Cartographier les clés à longue durée de vie et anticiper une migration vers des standards post-quantiques pour le premier semestre 2027.
* **Utilisateurs standards :** Ne rien faire pour le moment ; éviter les services tiers prétendant sécuriser les portefeuilles "post-quantique" (risques d'arnaques par phishing).
* **Développeurs :** Accélérer l'adoption des standards de cryptographie post-quantique recommandés par le NIST.

---
[Source](https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html){:target="_blank"}
