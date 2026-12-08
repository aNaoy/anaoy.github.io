---
title: 'What Apple Knows About Its Users'
date: 2026-12-08
permalink: /posts/2026/12/08/what-apple-knows-about-its-users/
tags:
- veille-cyber
- schneier
---
### L'infrastructure de profilage comportemental sur macOS

Les ordinateurs Apple intègrent deux processus en arrière-plan (« daemons ») chargés de générer un graphe relationnel détaillé de l'utilisateur. Ce système centralise des données comportementales issues de multiples applications locales (Contacts, Calendrier, Photos, Messages, Mail, localisation, Temps d'écran) pour créer un profil exploitable, notamment par les modèles de langage (LLM) intégrés. Bien que cette collecte soit documentée comme étant limitée au stockage local, le manque de transparence sur le fonctionnement réel de ce mécanisme soulève des inquiétudes majeures concernant la vie privée.

**Points clés :**
*   **Profilage exhaustif :** Construction d'un graphe social et comportemental recensant les interactions, les déplacements et les habitudes.
*   **Base de données interrogable :** Les données collectées servent de source d'information pour les LLM locaux.
*   **Opacité technique :** Absence de documentation claire sur le fonctionnement de ces daemons et sur la manière dont les données sont traitées ou partagées avec les modèles d'IA.

**Vulnérabilités :**
*   Aucune CVE n'est associée, le mécanisme étant présenté comme une fonctionnalité intégrée au système et non comme une faille logicielle. Le risque réside ici dans la "confidentialité par conception" (privacy by design) et le contrôle de l'utilisateur sur son propre graphe comportemental.

**Recommandations :**
*   **Audit de confidentialité :** Vérifier les paramètres de partage de données et les autorisations accordées aux applications dans les réglages système.
*   **Veille de sécurité :** Surveiller les futures mises à jour macOS concernant les politiques de confidentialité liées à l'intégration des LLM.
*   **Prudence :** Limiter l'accès aux données personnelles pour les services Apple qui ne sont pas strictement nécessaires, en attendant une plus grande transparence de l'éditeur.

---
[Source](https://www.schneier.com/blog/archives/2026/12/what-apple-knows-about-its-users.html){:target="_blank"}
