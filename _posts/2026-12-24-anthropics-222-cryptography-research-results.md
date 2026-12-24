---
title: 'Anthropic’s 222 Cryptography Research Results'
date: 2026-12-24
permalink: /posts/2026/12/24/anthropics-222-cryptography-research-results/
tags:
- veille-cyber
- schneier
---
### Les limites de la recherche cryptographique assistée par IA d'Anthropic

Anthropic a publié un dépôt GitHub contenant 222 notes de recherche en cryptographie formellement vérifiées via l'outil Lean. Bien que l'approche théorique soit prometteuse, l'analyse critique souligne un fossé majeur entre la théorie assistée par IA et la réalité de l'ingénierie logicielle. La quantité massive de documents masque des failles conceptuelles et pratiques importantes.

**Points clés :**
*   **Discrépance entre théorie et pratique :** Si les preuves formelles en Lean sont mathématiquement cohérentes, elles reposent souvent sur des hypothèses irréalistes (clés de taille démesurée, modèles théoriques simplifiés).
*   **Défaillances appliquées :** Les notes portant sur des standards NIST et du code Rust présentent des problèmes critiques de performance et de sécurité, contredisant les promesses de robustesse affichées.
*   **Risque de communication :** La publication en volume élevé favorise la propagation de titres accrocheurs ("prouvé par Lean") au détriment d'une vérification rigoureuse des conditions limites et du contexte matériel.

**Vulnérabilités identifiées :**
*   **Fuite de secrets (000003) :** Fuite de clés ML-KEM sur processeurs Apple M2, malgré des preuves de temps constant.
*   **Fragilité des preuves (000005) :** Protocoles de mots de passe quantiques s'effondrant après 80 700 tentatives.
*   **Non-forgerabilité compromise (000006) :** Modifications des finalistes NIST ignorant les risques réels de falsification.
*   **Inefficacité extrême (000007) :** Réductions quantiques plus lentes que le simple déchiffrement par force brute.
*   **Lacunes documentaires (000014) :** Présence estimée de 80 à 170 omissions non documentées dans la bibliothèque de spécifications.
*(Note : Aucune référence CVE spécifique n'est associée à ces notes de recherche expérimentales à ce jour.)*

**Recommandations :**
*   **Ne pas se fier aveuglément aux preuves formelles :** La vérification automatique (type Lean) garantit la logique interne, mais ne valide pas la pertinence des hypothèses face au matériel réel.
*   **Privilégier le jugement cryptographique expert :** L'évaluation de la sécurité doit inclure une analyse des conditions de déploiement, de la performance réelle et de la viabilité des paramètres choisis, domaines où l'IA actuelle montre des lacunes critiques.
*   **Vigilance sur les publications en masse :** Une approche par volume peut masquer des erreurs de conception structurelles ; chaque implémentation doit être auditée individuellement par des experts humains.

---
[Source](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html){:target="_blank"}
