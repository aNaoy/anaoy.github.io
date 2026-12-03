---
title: 'NSA Urging Rapid Transition to Post-Quantum Cryptography'
date: 2026-12-03
permalink: /posts/2026/12/03/nsa-urging-rapid-transition-to-post-quantum-cryptography/
tags:
- veille-cyber
- schneier
---
### Urgence de la transition vers la cryptographie post-quantique

La NSA a émis une recommandation pressante visant à migrer les systèmes critiques vers la cryptographie post-quantique (PQC). Cette directive fait suite à des avancées dans les capacités de cryptanalyse, notamment liées à l'intelligence artificielle, qui affaiblissent considérablement les fondements actuels de la sécurité numérique. Bien que les agences officielles tempèrent l'alarme, les experts confirment un affaiblissement critique des courbes elliptiques standardisées.

**Points clés :**
* **Menace immédiate :** Les adversaires collectent massivement des données chiffrées aujourd'hui pour les déchiffrer dès que les capacités techniques (quantiques ou IA) seront pleinement opérationnelles.
* **Vulnérabilité spécifique :** Les courbes elliptiques utilisant des paramètres de 256 bits, tels que P-256, X25519, Ed25519 et les systèmes basés sur les paires (pairing-based), sont ciblées par les nouvelles directives comme étant compromises ou insuffisamment robustes.
* **Stratégie de défense :** La transition vers les standards NIST PQC devient une priorité absolue pour protéger les infrastructures nationales.
* **Hybridisation :** Pour accélérer la transition, la NSA autorise temporairement l'utilisation de méthodes hybrides (ex: X25519MLKEM768), une approche jusque-là évitée pour privilégier la sécurité pure.

**Vulnérabilités :**
* **Cryptographie sur courbes elliptiques (ECC) :** Les systèmes basés sur P-256, Ed25519 et X25519 sont considérés comme affaiblis. (Aucune CVE spécifique n'est associée, il s'agit d'une rupture théorique des paramètres cryptographiques plutôt que d'une faille logicielle).

**Recommandations :**
* **Inventaire :** Recenser immédiatement tous les algorithmes utilisés pour l'échange de clés, les signatures et les certificats au sein des systèmes.
* **Migration accélérée :** Remplacer les algorithmes non approuvés (CNSA 1.0/2.0) par des solutions conformes aux nouveaux standards PQC du NIST.
* **Adoption d'approches hybrides :** En cas d'impossibilité de migration complète, implémenter des configurations d'échange de clés hybrides (selon la RFC 10024) pour renforcer la résilience face à la cryptanalyse avancée.

---
[Source](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html){:target="_blank"}
