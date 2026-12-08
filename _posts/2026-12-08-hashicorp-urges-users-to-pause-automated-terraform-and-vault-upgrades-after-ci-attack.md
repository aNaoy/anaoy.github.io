---
title: 'HashiCorp Urges Users to Pause Automated Terraform and Vault Upgrades After CI Attack'
date: 2026-12-08
permalink: /posts/2026/12/08/hashicorp-urges-users-to-pause-automated-terraform-and-vault-upgrades-after-ci-attack/
tags:
- veille-cyber
- hackernews
---
### Incident de sécurité dans l'environnement CI de HashiCorp

HashiCorp a temporairement restreint les nouvelles versions de ses logiciels suite à une intrusion dans ses systèmes d'intégration continue (CI). Des attaquants ont pris le contrôle de deux comptes d'automatisation légitimes pour exfiltrer des secrets et des identifiants internes via des commits malveillants sur GitHub.

**Points clés :**
* **Nature de l'attaque :** Utilisation de comptes d'automatisation (`hc-github-team-secure-vault-core` et `hashibot-web`) pour injecter du code malveillant dans 12 dépôts GitHub (dont Vault, Packer et des fournisseurs Terraform).
* **Objectif :** Exfiltration de secrets de CI, clés de signature, jetons d'accès (Artifactory, GitHub, Cloud) et identifiants de publication.
* **Impact actuel :** Aucune preuve de compromission des releases communautaires ou entreprise n'a été identifiée. Les attaquants n'ont pas réussi à fusionner de code malveillant, mais les identifiants exposés auraient pu permettre la création de versions frauduleuses.
* **Vulnérabilité :** Compromission de comptes CI à privilèges (pas de CVE spécifique attribuée, il s'agit d'un incident de sécurité opérationnelle).

**Recommandations pour les utilisateurs :**
* **Suspendre les mises à jour automatisées :** Éviter toute montée de version automatique de Terraform, des fournisseurs ou des produits HashiCorp jusqu'à la fin de l'enquête et la rotation des clés de signature.
* **Verrouillage des dépendances :** Utiliser les fichiers de verrouillage des dépendances (*dependency lock files*) pour garantir l'intégrité des fournisseurs utilisés.
* **Vérification des sources :** Télécharger les logiciels uniquement via les canaux officiels (ex: Terraform Registry).
* **Surveillance :** Analyser les journaux d'activité à la recherche d'interactions avec les indicateurs de compromission (IoC) suivants :
    * **Adresses IP :** `154.192.25.245`, `32.197.127.15`, `84.75.40.249`
    * **Domaines :** `euploading[.]com`, `app.lhr[.]life`

---
[Source](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html){:target="_blank"}
