---
title: 'Character.ai Wants to Sell Its Personal Data'
date: 2026-12-10
permalink: /posts/2026/12/10/characterai-wants-to-sell-its-personal-data/
tags:
- veille-cyber
- schneier
---
### La monétisation des données personnelles comme actif de faillite

La faillite de la plateforme Character.ai a déclenché une controverse majeure concernant la vente d'actifs numériques, incluant des millions de conversations privées contenant des informations sensibles, notamment sur la santé mentale. Cette pratique soulève des inquiétudes éthiques et légales croissantes sur le devenir des données utilisateurs lorsque des entreprises font faillite.

**Points clés :**
*   **Données comme actif financier :** Les bases de données clients sont désormais traitées comme des actifs marchands lors des liquidations judiciaires, échappant souvent au contrôle initial des utilisateurs.
*   **Risques de confidentialité :** Les données collectées (santé, échanges privés) sont exposées à des tiers, voire à des gouvernements ou des organisations privées (ex: Palantir), sans consentement explicite des personnes concernées.
*   **Menaces technologiques :** L'émergence du « Client Side Scanning » (CSS) permet à des tiers d'accéder aux contenus en clair sur les appareils, contournant ainsi le chiffrement de bout en bout (E2EE) et rendant les données vulnérables à des interceptions automatisées ou des erreurs d'interprétation judiciaire (faux positifs).

**Vulnérabilités identifiées :**
*   **Défaut de souveraineté sur les données :** L'absence de lien contractuel direct entre l'utilisateur et les sous-traitants (3e ou 4e partie) prive le citoyen de tout recours légal.
*   **Failles du Client Side Scanning :** En scannant les données avant leur chiffrement, le CSS crée une porte dérobée (*backdoor*) structurelle rendant caduque la protection des communications privées.
*   *Note : Aucune CVE spécifique n'est mentionnée, le problème étant systémique et lié à des choix d'architecture et de législation plutôt qu'à un bug logiciel isolé.*

**Recommandations :**
*   **Renforcement du contrôle utilisateur :** Soutenir les initiatives juridiques (comme celles des procureurs généraux) visant à bloquer la vente forcée de données sensibles.
*   **Méfiance vis-à-vis du CSS :** Limiter l'usage d'outils ou d'OS intégrant nativement le scan côté client, car ils transforment mécaniquement les données privées en propriétés exploitables par des tiers.
*   **Vigilance sur les tiers :** Être conscient que les données transmises à des services publics ou privés peuvent être agrégées par des entreprises tierces (type Palantir) au-delà de l'usage initialement prévu.

---
[Source](https://www.schneier.com/blog/archives/2026/12/character-ai-wants-to-sell-its-personal-data.html){:target="_blank"}
