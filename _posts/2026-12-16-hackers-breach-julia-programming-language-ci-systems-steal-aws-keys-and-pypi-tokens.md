---
title: 'Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens'
date: 2026-12-16
permalink: /posts/2026/12/16/hackers-breach-julia-programming-language-ci-systems-steal-aws-keys-and-pypi-tokens/
tags:
- veille-cyber
- hackernews
---
### Compromission des systèmes CI du langage Julia : fuite de secrets et jetons d'accès

Les systèmes d'intégration continue (CI) du langage de programmation Julia ont été compromis, entraînant le vol de plusieurs secrets sensibles, notamment des clés AWS, des jetons de publication PyPI et des clés SSH. Cette intrusion fait suite à une précédente faille survenue en mai, les attaquants ayant exploité une clé de scellement réutilisée par erreur à travers l'écosystème.

**Points clés :**
* **Origine :** Une clé de scellement exposée accidentellement a permis aux attaquants d'accéder à un large éventail de secrets utilisés par les systèmes CI.
* **Impact :** Bien que des données sensibles aient été dérobées, aucune preuve de falsification d'artefacts ou de diffusion de paquets malveillants n'a été détectée.
* **Objectif de l'attaquant :** L'exploitation des ressources AWS (notamment AWS Bedrock) pour des tâches liées à l'IA, en utilisant des infrastructures détournées (routeurs domestiques).
* **Réaction :** L'équipe de sécurité a révoqué l'ensemble des clés et jetons compromis et a utilisé l'IA pour cartographier l'étendue de l'incident.

**Vulnérabilités :**
* **Gestion des secrets :** Mauvaise segmentation des secrets et réutilisation de clés de chiffrement/scellement après une compromission initiale.
* **Configuration CI/CD :** Exposition accidentelle de secrets dans des dépôts de code (hardcoded keys).
* **Failles antérieures :** L'incident initial découlait d'une vulnérabilité d'exécution de code arbitraire (pas de CVE spécifique mentionnée dans l'article, mais liée à une faille identifiée en mai).

**Recommandations :**
* **Mise à jour immédiate :** Les utilisateurs sont invités à passer aux dernières versions de Julia (1.13.5 et 1.10.14), signées avec des clés sécurisées.
* **Sécurisation des accès :** Abandonner les jetons d'API longue durée au profit de l'authentification OIDC (OpenID Connect) ou de l'authentification par clé publique.
* **Hygiène des secrets :** Assurer une séparation stricte des clés entre les différents environnements et automatiser la rotation des secrets pour limiter l'impact en cas de fuite.

---
[Source](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html){:target="_blank"}
