---
title: 'DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers'
date: 2026-12-23
permalink: /posts/2026/12/23/dnssec-flaw-let-attackers-trick-major-dns-resolvers-into-authenticating-forged-answers/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité majeure dans la validation DNSSEC des résolveurs DNS

Une faille critique a été identifiée dans la manière dont certains résolveurs DNS traitent la validation DNSSEC. Cette vulnérabilité permet à un attaquant de tromper un résolveur pour qu'il génère et authentifie de fausses réponses pour des noms de domaine inexistants, en utilisant le mécanisme de "synthèse agressive" (*aggressive synthesis*).

**Points clés :**
*   **Mécanisme d'attaque :** En exploitant la façon dont les preuves de non-existence (NSEC) sont traitées, un attaquant possédant un domaine signé DNSSEC peut forcer un résolveur vulnérable à accepter une fausse adresse comme authentique (flag AD activé).
*   **Impact :** Le résolveur marque ces réponses falsifiées comme validées par DNSSEC, ce qui peut induire en erreur les logiciels clients et les utilisateurs, car l'adresse n'a jamais été publiée par le propriétaire légitime de la zone parente.
*   **Portée :** La vulnérabilité concerne principalement les résolveurs utilisant la synthèse agressive, activée par défaut dans les solutions majeures du marché.

**Vulnérabilités identifiées :**
*   **BIND 9 :** CVE-2026-11721
*   **Unbound :** CVE-2026-44690
*   **PowerDNS Recursor :** CVE-2026-52688
*   **Knot Resolver :** Aucune CVE attribuée (correctifs disponibles).

**Recommandations :**
*   **Mise à jour immédiate :** Appliquer les correctifs publiés par les éditeurs dès que possible. Vérifier les versions spécifiques indiquées dans les avis de sécurité (le 22 juillet 2026).
*   **Vigilance sur les distributions :** Certaines distributions (notamment Debian 12) peuvent accuser un retard dans la mise à jour des paquets ; assurez-vous de disposer des versions corrigées fournies par les mainteneurs officiels.
*   **Maintenir DNSSEC :** Il est fortement déconseillé de désactiver DNSSEC. La résolution du problème repose sur l'application des correctifs logiciels et, à terme, sur une évolution des normes IETF pour mieux encadrer la validation des signatures au sein des zones parentes.

---
[Source](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html){:target="_blank"}
