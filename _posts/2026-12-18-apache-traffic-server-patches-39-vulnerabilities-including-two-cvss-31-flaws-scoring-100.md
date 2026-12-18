---
title: 'Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 3.1 Flaws Scoring 10.0'
date: 2026-12-18
permalink: /posts/2026/12/18/apache-traffic-server-patches-39-vulnerabilities-including-two-cvss-31-flaws-scoring-100/
tags:
- veille-cyber
- hackernews
---
### Correction de vulnérabilités critiques dans Apache Traffic Server

L'Apache Software Foundation a publié des correctifs pour 39 vulnérabilités affectant Apache Traffic Server, un proxy de mise en cache open-source. Bien qu'aucune exploitation active ne soit rapportée, huit de ces failles présentent un score critique (supérieur ou égal à 9.0).

**Points clés :**
*   Les correctifs concernent principalement des problématiques de "request smuggling" (dissimulation de requêtes) et des contournements de règles d'accès.
*   Les versions corrigées sont la **9.2.17** et la **10.2.2**.
*   Le projet classe deux failles comme ayant un score CVSS 3.1 de 10.0, bien que leur criticité soit pondérée à 7.8 sous CVSS 4.0.

**Vulnérabilités majeures :**
*   **CVE-2026-150577 (CVSS 10.0) :** Vulnérabilité de *request smuggling* causée par la duplication des en-têtes `Transfer-Encoding: chunked`, permettant à des requêtes malveillantes de contourner les inspections du proxy.
*   **CVE-2026-150536 (CVSS 9.3) :** *Request smuggling* lié à une collision de hachage dans l'identification des en-têtes, affectant une large gamme de versions (9.x et 10.x).
*   **CVE-2026-150543 (CVSS 10.0) :** Contournement des règles d'accès (ACL) basées sur l'IP lorsque les configurations exigent une vérification via un plugin qui ne fournit pas d'adresse client valide.

**Recommandations :**
*   **Mise à jour immédiate :** Les utilisateurs doivent migrer vers les versions **9.2.17** (pour la branche 9.x) ou **10.2.2** (pour les branches 10.1.x et 10.2.x).
*   **Mesures palliatives :** Pour les déploiements ne pouvant être mis à jour immédiatement, il est recommandé de supprimer les plugins optionnels inutilisés et de configurer un pare-feu d'application web (WAF) ou un proxy frontal pour rejeter les requêtes contenant plusieurs en-têtes `Transfer-Encoding` ou des valeurs `chunked` répétées.

---
[Source](https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html){:target="_blank"}
