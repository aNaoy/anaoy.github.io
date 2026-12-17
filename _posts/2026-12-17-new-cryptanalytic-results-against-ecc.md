---
title: 'New Cryptanalytic Results Against ECC'
date: 2026-12-17
permalink: /posts/2026/12/17/new-cryptanalytic-results-against-ecc/
tags:
- veille-cyber
- schneier
---
### Avancées récentes en cryptanalyse de la cryptographie sur les courbes elliptiques (ECC)

Des chercheurs ont récemment publié des résultats cryptanalytiques significatifs visant à fragiliser la sécurité de l'ECC. Ces travaux, menés par Kaiya Zhang puis améliorés par Eike Kiltz, proposent une nouvelle approche pour résoudre le problème du logarithme discret, pierre angulaire de la robustesse des courbes elliptiques.

**Points clés**
*   **Accélération théorique :** Les travaux réduisent la constante mathématique nécessaire pour surpasser l'algorithme de Pollard-rho, jusqu'ici considéré comme la limite de référence pour les attaques par force brute sur ECC.
*   **Seuil critique :** Si la constante de l'attaque est abaissée à $c=2$ (au lieu de $\sqrt{12}$ actuellement), des courbes standardisées telles que P-256 et secp256k1 pourraient devenir vulnérables en pratique.
*   **Immaturité actuelle :** Bien que l'évolution soit fulgurante, la complexité des calculs demeure trop élevée pour rendre ces attaques exploitables dans un contexte réel aujourd'hui.

**Vulnérabilités**
*   Aucune CVE n'est associée à ces découvertes, car il s'agit d'avancées théoriques en cryptanalyse et non d'une faille logicielle spécifique. La menace concerne la structure mathématique même des courbes P-256 et secp256k1.

**Recommandations**
*   **Veille active :** Surveiller l'évolution des recherches académiques sur ces constantes cryptanalytiques. 
*   **Agilité cryptographique :** Anticiper une possible obsolescence des courbes ECC actuelles en préparant la transition vers des solutions de cryptographie post-quantique ou des primitives de chiffrement alternatives, conformément aux directives de l'ANSSI ou du NIST.

---
[Source](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html){:target="_blank"}
