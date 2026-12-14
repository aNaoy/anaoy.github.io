---
title: 'AI Solves J.O. Mauborgone’s 1915 Cipher'
date: 2026-12-14
permalink: /posts/2026/12/14/ai-solves-jo-mauborgones-1915-cipher/
tags:
- veille-cyber
- schneier
---
### Résolution du chiffrement historique de J.O. Mauborgne par l'IA

Le chiffrement de 1915 du lieutenant J.O. Mauborgne, resté indéchiffré pendant plus d'un siècle en l'absence du texte clair original et de la clé, vient d'être résolu grâce à l'intelligence artificielle.

**Points clés :**
*   **Contexte :** Le message original, composé de 499 lettres, avait été envoyé de Manille en 1915. Aucune copie du texte clair n'avait survécu aux archives.
*   **Méthode de chiffrement :** Il s'agissait d'un système à "clé courante" (running key) utilisant des décalages impairs, garantissant que chaque lettre chiffrée possède une parité alphabétique opposée à celle du texte clair.
*   **Rôle de l'IA :** L'outil *Claude Fable 5.2* a réussi à identifier le texte source de la clé (un extrait modifié de l' *Engineer Field Manual*) et à reconstruire le message clair à partir du seul texte chiffré.
*   **Validation :** Le modèle a permis de reproduire 489 des 499 lettres originales, confirmant la robustesse de l'IA dans l'analyse cryptographique historique.

**Vulnérabilités :**
*   **Faiblesse de l'algorithme :** Le système de clé courante, bien que novateur à l'époque, présentait une structure déterministe prévisible dès lors que la source du texte de la clé est identifiée.
*   **Absence de CVE :** Ce cas d'étude ne concerne pas une vulnérabilité logicielle moderne, mais démontre la fragilité des anciens systèmes cryptographiques face aux capacités de traitement de données massives et de reconnaissance de motifs des IA actuelles.

**Recommandations :**
*   **Évolution cryptographique :** Cet exploit illustre l'obsolescence inévitable des méthodes de chiffrement basées sur des clés statiques ou textuelles simples face à la puissance de calcul moderne. 
*   **Sécurité des données :** Il est impératif d'utiliser des algorithmes de chiffrement standardisés et robustes (AES, etc.) plutôt que des méthodes propriétaires ou artisanales, lesquelles sont vulnérables à la puissance d'analyse de l'IA.

---
[Source](https://www.schneier.com/blog/archives/2026/12/ai-solves-j-o-mauborgones-1915-cipher.html){:target="_blank"}
