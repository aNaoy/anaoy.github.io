---
title: 'When a "significant" cryptographic weakness is not a critical cyber security issue, (Tue, Dec 1st)'
date: 2026-12-01
permalink: /posts/2026/12/01/when-a-significant-cryptographic-weakness-is-not-a-critical-cyber-security-issue-tue-dec-1st/
tags:
- veille-cyber
- sans-isc
---
### L'IA et le risque cryptographique : entre spéculation et réalité

L'utilisation de l'IA pour la recherche en vulnérabilités progresse rapidement, comme l'illustrent les avancées sur le noyau Linux, PHP ou des preuves mathématiques majeures. Toutefois, cette montée en puissance s'accompagne d'un marketing agressif et de spéculations médiatiques, souvent déconnectées de la réalité opérationnelle immédiate.

**Points clés**
*   **Désinformation médiatique :** Une rumeur non fondée a affirmé qu'une IA avait brisé le chiffrement RSA-2048, provoquant des mouvements boursiers et une panique injustifiée, amplifiée par des personnalités publiques.
*   **Réalité de la découverte :** Anthropic a effectivement publié une recherche sur les réseaux euclidiens (lattices), mais celle-ci porte sur des algorithmes post-quantiques (ML-KEM et ML-DSA), et non sur le RSA.
*   **Impact opérationnel quasi nul :** Bien que l'algorithme découvert soit asymptotiquement plus rapide, il nécessite des ressources computationnelles inaccessibles à ce jour (plus de 2^1000 opérations quantiques requises). Pour un responsable cybersécurité, le risque immédiat est inexistant.

**Vulnérabilités**
*   Aucune vulnérabilité exploitable n'a été identifiée dans les standards actuels (RSA-2048).
*   La découverte concerne une faiblesse théorique sur les fondements mathématiques des standards post-quantiques (ML-KEM, ML-DSA), sans impact pratique pour le moment.

**Recommandations**
*   **Vérification des sources :** Face à l'annonce de "percées" majeures, privilégier l'analyse des sources primaires plutôt que de céder à l'alarmisme médiatique.
*   **Continuité de la stratégie :** Maintenir la transition vers la cryptographie post-quantique, conformément aux recommandations des experts en cryptographie, malgré les avancées théoriques.
*   **Analyse du risque :** Distinguer les découvertes cryptanalytiques (souvent à très long terme) des menaces immédiates pour l'infrastructure, afin d'allouer les ressources de défense de manière pertinente.

---
[Source](https://isc.sans.edu/diary/rss/33562){:target="_blank"}
