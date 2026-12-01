---
title: 'Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical'
date: 2026-12-01
permalink: /posts/2026/12/01/claude-ai-finds-quantum-attack-on-ml-kem-and-ml-dsa-math-but-it-is-far-from-practical/
tags:
- veille-cyber
- hackernews
---
### Évaluation de la sécurité des standards post-quantiques ML-KEM et ML-DSA face à l'IA

**Points clés**
*   Anthropic a utilisé ses modèles Claude pour découvrir un nouvel algorithme quantique théorique capable de résoudre certains problèmes mathématiques (réseaux structurés) sous-jacents aux standards **ML-KEM** (FIPS 203) et **ML-DSA** (FIPS 204).
*   Un groupe indépendant d'experts (CIRG) a confirmé que cette découverte ne constitue aucune menace pratique pour les systèmes actuels. Le coût computationnel de cette attaque est jugé « galactique » et largement supérieur aux méthodes déjà connues.
*   L'étude remet toutefois en question la solidité à très long terme des réseaux structurés (Ring-LWE et Module-LWE) par rapport aux réseaux non structurés.

**Vulnérabilités**
*   Aucune CVE n'est associée à cette découverte, car il ne s'agit pas d'une faille exploitable mais d'une avancée théorique.
*   La vulnérabilité identifiée concerne la structure mathématique des réseaux utilisés par les standards, suggérant une montée en sécurité plus lente que prévu si les paramètres étaient redimensionnés.

**Recommandations pour la migration post-quantique**
*   **Poursuivre la migration :** Ne pas retarder le passage aux standards post-quantiques, car les méthodes de cassage actuelles sont bien moins coûteuses que cette nouvelle approche théorique.
*   **Renforcer la robustesse :** Choisir les niveaux de sécurité les plus élevés disponibles pour chaque application.
*   **Adopter des approches hybrides :** Combiner plusieurs schémas cryptographiques basés sur des fondements mathématiques différents.
*   **Assurer l'agilité cryptographique :** Concevoir les systèmes de manière à pouvoir remplacer rapidement un algorithme si une faille réelle venait à être découverte.
*   **Diversifier les standards :** Encourager la normalisation de systèmes aux designs variés, même au prix d'une efficacité moindre.

---
[Source](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html){:target="_blank"}
