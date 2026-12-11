---
title: 'Sanctioned Exchange Cryptomus Rebrands, Embraces Botnet Model'
date: 2026-12-11
permalink: /posts/2026/12/11/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/
tags:
- veille-cyber
- krebs
---
### Mutation et résilience opérationnelle de Cryptomus : vers un modèle de botnet financier

La plateforme de paiement en cryptomonnaies **Cryptomus**, sous le coup de sanctions britanniques et canadiennes pour son rôle dans le blanchiment d'argent et le financement d'activités illicites (ransomwares, exploitation d'enfants), multiplie les réincarnations pour échapper aux régulations. Actuellement en transition vers la marque « **Enigmoss** » (après avoir opéré sous les noms de Xeltox, Certa Payments et Heleket), l'organisation a adopté une infrastructure hautement résiliente, semblable à un réseau de botnets, capable de contourner les saisies de domaines en temps réel.

**Points clés :**
*   **Stratégie de survie :** En cas de blocage ou de saisie d'un domaine, les SDK (kits de développement logiciel) fournis aux commerçants interrogent automatiquement un domaine de secours (`tavrion[.]org`) pour récupérer une nouvelle interface de paiement fonctionnelle.
*   **Infrastructure automatisée :** L'organisation enregistre des dizaines de domaines en rafale via des fournisseurs tiers et utilise des serveurs délocalisés pour maintenir ses services.
*   **Continuité illicite :** Malgré les sanctions et les amendes records (notamment 176 millions CAD au Canada), Cryptomus continue de traiter des volumes de transactions massifs (plus de 7 milliards USD identifiés par TRM Labs) en proposant des services sans vérification d'identité (no-KYC).
*   **Obstacles à la recherche :** La difficulté d'enquêter sur ces réseaux réside dans les contraintes réglementaires imposées aux entreprises d'analyse blockchain, empêchant la réalisation de transactions tests nécessaires pour identifier les nouveaux alias des entités sanctionnées.

**Vulnérabilités identifiées :**
*   Le modèle de résilience repose sur des domaines de secours centralisés, dont `tavrion[.]org`, hébergés sur des serveurs identifiés.
*   La réutilisation systématique d'infrastructures techniques (registrars, serveurs, code source identique sur GitHub) facilite le traçage entre les différentes identités de la plateforme.
*   *Note : Aucune CVE spécifique n'est associée à cette activité, celle-ci relevant de la cybercriminalité financière et de l'ingénierie d'infrastructure plutôt que de l'exploitation de failles logicielles documentées.*

**Recommandations :**
*   **Surveillance accrue des domaines de secours :** Les autorités et plateformes de sécurité doivent bloquer préventivement les domaines identifiés comme serveurs de mise à jour/fallback dans les SDK de paiement.
*   **Collaboration public-privé :** Il est impératif de faciliter les autorisations légales pour les chercheurs en cybersécurité afin qu'ils puissent effectuer des transactions tests sans risquer de poursuites, permettant ainsi une attribution rapide des nouveaux alias.
*   **Signalement des SDK :** Les plateformes d'hébergement de code (GitHub, npm, PyPI) devraient suspendre les paquets intégrant des fonctionnalités de redirection automatique vers des domaines liés à des entités sanctionnées.
*   **Due diligence renforcée :** Les entreprises utilisant des services de paiement tiers doivent auditer leurs intégrations pour s'assurer qu'elles ne dépendent pas d'API appartenant à des réseaux sanctionnés dissimulés sous de nouvelles marques.

---
[Source](https://krebsonsecurity.com/2026/12/sanctioned-exchange-cryptomus-rebrands-embraces-botnet-model/){:target="_blank"}
