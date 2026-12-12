---
title: 'HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains Offline'
date: 2026-12-12
permalink: /posts/2026/12/12/hashicorp-confirms-hcp-terraform-breach-impacted-customers-as-service-remains-offline/
tags:
- veille-cyber
- hackernews
---
### Incident de sécurité sur HCP Terraform : HashiCorp confirme l'impact sur ses clients

HashiCorp a confirmé un accès non autorisé à son service **HCP Terraform**, entraînant une interruption prolongée de la plateforme. Bien que le service soit actuellement suspendu pour renforcement sécuritaire, l'entreprise précise que les installations auto-hébergées (on-premises) des produits HashiCorp ne sont pas affectées.

**Points clés :**
*   **Périmètre :** Un sous-ensemble limité de clients HCP Terraform a été directement notifié. L'incident concerne le service managé et a entraîné une indisponibilité de HCP Terraform et HCP Waypoint.
*   **Contexte lié :** L'incident fait suite à une attaque distincte sur les systèmes d'intégration continue (CI) de HashiCorp, durant laquelle du code malveillant a été poussé vers certains dépôts GitHub, bien qu'aucune compromission des clés de signature (Signore1) n'ait été constatée.
*   **Données exposées :** HCP Terraform peut contenir des données sensibles (fichiers d'état, identifiants, jetons). La nature exacte des données potentiellement compromises n'a pas été confirmée.

**Vulnérabilités :**
*   Aucune CVE spécifique n'a été attribuée à cet incident, celui-ci résultant d'un accès non autorisé via des comptes d'automatisation compromis.

**Recommandations pour les clients :**
*   **Vérification :** Surveiller les communications directes de HashiCorp pour savoir si votre organisation est impactée.
*   **Audit :** Examiner les journaux d'activité (logs) et les logs d'audit cloud à la recherche de comportements anormaux.
*   **Sécurisation :** Inventorier les secrets stockés (variables d'espace de travail, jetons d'accès, identifiants) afin de pouvoir effectuer une rotation rapide si nécessaire.
*   **Mesures préventives :** 
    *   Utiliser des fichiers de verrouillage (lock files) pour épingler les dépendances Terraform.
    *   S'assurer que les providers proviennent exclusivement du registre officiel Terraform.
    *   Suspendre temporairement les mises à jour automatisées des logiciels HashiCorp en attendant le rétablissement complet des services.

---
[Source](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html){:target="_blank"}
