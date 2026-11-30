---
title: 'New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware'
date: 2026-11-30
permalink: /posts/2026/11/30/new-weight2shell-attack-hides-ai-backdoors-that-activate-on-specific-hardware/
tags:
- veille-cyber
- hackernews
---
### Weight2Shell : L'instabilité des calculs en virgule flottante comme vecteur d'attaque AI

La technique **Weight2Shell** démontre que deux machines utilisant des poids identiques pour un même modèle d'intelligence artificielle peuvent produire des comportements radicalement différents. Cette disparité est exploitée pour dissimuler des portes dérobées (backdoors) qui ne s'activent que sur des environnements matériels spécifiques.

**Points clés :**
* **Incohérence matérielle :** Le problème provient des différences de traitement des nombres "subnormaux" dans l'arithmétique en virgule flottante (FP). Une opération mathématique peut donner un résultat nul sur une architecture (Apple Silicon) et une valeur non nulle sur une autre (NVIDIA A100).
* **Manipulation des portes (Gates) :** Les modèles de type LLM utilisent des portes logiques (gated MLP) pour filtrer l'information. Si le calcul de la porte est affecté par une erreur d'arrondi matérielle, cela peut activer ou désactiver des neurones artificiels, modifiant ainsi la décision finale du modèle.
* **Risque Supply-Chain :** Un attaquant peut distribuer un modèle dont la porte dérobée reste dormante lors des phases de test (sur l'environnement de l'auditeur) pour ne s'activer que dans l'environnement de production. La vérification du hash du fichier est insuffisante pour garantir un comportement identique.

**Vulnérabilités :**
* Il ne s'agit pas d'une vulnérabilité logicielle classique répertoriée par un CVE, mais d'une **faille de conception** liée à l'instabilité numérique des formats de calcul (comme le BF16) et à l'hétérogénéité des stacks d'inférence matérielle.

**Recommandations :**
* **Audits en environnement réel :** Tester impérativement les modèles sur l'infrastructure exacte de déploiement, et non uniquement dans un environnement de test isolé.
* **Validation comportementale :** Réaliser des audits de comportement sur la stack complète (modèle + adaptateurs).
* **Surveillance des outils :** Contrôler rigoureusement les appels d'outils générés par l'IA et les faire correspondre aux logs d'exécution.
* **Suivi des changements :** Réitérer les tests de validation à chaque modification de la stack d'inférence ou de l'environnement matériel.

---
[Source](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html){:target="_blank"}
