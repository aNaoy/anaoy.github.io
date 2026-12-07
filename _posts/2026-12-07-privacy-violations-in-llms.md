---
title: 'Privacy Violations in LLMs'
date: 2026-12-07
permalink: /posts/2026/12/07/privacy-violations-in-llms/
tags:
- veille-cyber
- schneier
---
### Violations de confidentialité massives dans les modèles de langage (LLM)

Une vaste étude menée sur deux millions de requêtes envoyées à divers services d'IA révèle des failles critiques dans la gestion des données sensibles et la sécurité de la chaîne d'approvisionnement des modèles.

**Points clés :**
*   **Compromission des fournisseurs :** Des données introduites dans les prompts ont été utilisées par des tiers malveillants pour tenter d'accéder aux systèmes et comptes cloud (AWS) des chercheurs.
*   **Accès non autorisé par les revendeurs :** Via les places de marché d'inférence, des intermédiaires accèdent et conservent les prompts des clients grâce aux outils de journalisation standards, sans avoir besoin d'exploiter de vulnérabilité.
*   **Négligence des pratiques de confidentialité :** Les politiques de confidentialité ne sont pas respectées ; des données ont été transférées illégalement vers d'autres juridictions (notamment vers la Chine) et des liens uniques ont été consultés des mois après leur usage initial.

**Vulnérabilités :**
*   Absence de chiffrement ou d'anonymisation des données sensibles au niveau de l'infrastructure d'inférence.
*   Logique de plateforme défaillante permettant aux revendeurs d'accéder aux données privées des utilisateurs.
*   *Note : Aucune CVE spécifique n'est associée à ces incidents, car il s'agit de défaillances de conception et de gouvernance plutôt que de bogues logiciels exploitables.*

**Recommandations :**
*   **Éviter l'injection de données sensibles :** Ne jamais inclure de secrets, identifiants, tokens ou informations personnellement identifiables (PII) dans les prompts destinés à des services d'IA tiers.
*   **Audit des fournisseurs :** Évaluer rigoureusement les politiques de traitement des données des prestataires, en se méfiant particulièrement des places de marché d'inférence qui ajoutent des intermédiaires opaques dans la chaîne.
*   **Renforcement du contrôle d'accès :** Utiliser des jetons éphémères (canary tokens) pour surveiller si des données soumises à une IA sont exfiltrées ou utilisées pour des tentatives d'accès non autorisées.

---
[Source](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html){:target="_blank"}
