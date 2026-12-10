---
title: 'Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws'
date: 2026-12-10
permalink: /posts/2026/12/10/python-library-with-238-million-monthly-downloads-has-unpatched-code-execution-flaws/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités critiques dans la bibliothèque Python orjson

La bibliothèque JSON **orjson** (plus de 238 millions de téléchargements mensuels) est affectée par plusieurs vulnérabilités critiques non corrigées permettant l'exécution de code arbitraire et la corruption de données. Les recherches menées par Trail of Bits et OpenAI révèlent une absence de réactivité du mainteneur face à ces failles, pour lesquelles aucune mise à jour officielle n'est disponible.

**Points clés :**
*   **Risque majeur :** Les vulnérabilités permettent à un attaquant de manipuler la sérialisation/désérialisation de données pour injecter du code ou modifier des jetons d'authentification (ex: privilèges élevés via JWT).
*   **Absence de correctif :** Le mainteneur du projet n'a pas répondu aux alertes, et les versions récentes (jusqu'à 3.13.0) demeurent vulnérables.
*   **Impact :** Crash, fuite de données entre requêtes utilisateurs, et exécution de code à distance (RCE).

**Vulnérabilités identifiées :**
*   **Substitution de clé (CVE-2026-111182) :** Utilisation d'un cache à faible hash persistant, permettant d'écraser des données de session entre utilisateurs.
*   **Débordements de tampon (Heap Buffer Overflows) :** Liés à la sérialisation de tableaux imbriqués (CVE-2026-120505/120506) et de tableaux mixtes (CVE-2026-111186).
*   **Lecture "Use-after-free" (CVE-2026-111189) :** Manipulation incorrecte de la mémoire via `memoryview`, pouvant entraîner des fuites d'informations.

**Recommandations :**
1.  **Migration prioritaire :** Remplacer immédiatement `orjson` par la bibliothèque standard `json` de Python ou `pydantic_core` pour traiter les données provenant de sources non fiables.
2.  **Utilisation du fork temporaire :** Pour les systèmes ne pouvant migrer immédiatement, utiliser le fork sécurisé **meteorjson** publié par Trail of Bits (supporté jusqu'en mai 2027).
3.  **Atténuation (si le maintien de la bibliothèque est inévitable) :**
    *   Valider strictement les données d'entrée.
    *   Limiter la profondeur d'imbrication des structures JSON à moins de 200 niveaux.
    *   Isoler `orjson` dans un environnement restreint (sandbox) avec des privilèges minimaux.
    *   Vérifier les tableaux NumPy avant toute sérialisation.

---
[Source](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html){:target="_blank"}
