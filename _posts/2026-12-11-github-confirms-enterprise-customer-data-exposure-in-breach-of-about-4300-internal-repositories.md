---
title: 'GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories'
date: 2026-12-11
permalink: /posts/2026/12/11/github-confirms-enterprise-customer-data-exposure-in-breach-of-about-4300-internal-repositories/
tags:
- veille-cyber
- hackernews
---
### Violation de données chez GitHub : Analyse de l'incident de mai 2026

GitHub a confirmé une intrusion survenue en mai 2026 ayant entraîné l'exfiltration d'environ 4 300 de ses dépôts internes. L'enquête révèle que les données compromises concernent principalement des informations opérationnelles et administratives de clients entreprises (configuration, support, contacts). Bien que des clés de signature de logiciels aient été dérobées, GitHub affirme qu'aucune donnée hébergée directement par les clients n'a été exposée.

**Points clés :**
*   **Vecteur d'attaque :** Attaque par chaîne d'approvisionnement (supply chain) via une extension Visual Studio Code (Nx Console) compromise.
*   **Déroulement :** Une version malveillante de l'extension a infecté le poste d'un employé, permettant le vol d'un jeton OAuth GitHub CLI et de jetons de bots pour accéder aux dépôts internes.
*   **Impact :** Copie de 4 300 dépôts, exfiltration de jetons de workflow et vol d'une clé privée de signature pour les mises à jour de *GitHub Enterprise Server*.
*   **Statut :** L'intrusion a été contenue le 23 mai. Aucune utilisation malveillante des clés volées n'a été détectée à ce jour.

**Vulnérabilité identifiée :**
*   **CVE-2026-48027 :** Extension malveillante (Score CVSS : 9.3), répertoriée dans le catalogue des vulnérabilités exploitées (KEV) de la CISA.

**Recommandations :**
*   **Pour les administrateurs :** Si ce n'est déjà fait, effectuer immédiatement le renouvellement (rotation) de la clé de signature pour *GitHub Enterprise Server* selon les instructions officielles.
*   **Pour les utilisateurs de Nx Console :** S'assurer d'utiliser une version ultérieure à la 18.95.0 (version propre à partir de 18.100.0).
*   **Hygiène de sécurité :** Toute machine ayant eu la version compromise (18.95.0) installée doit impérativement faire l'objet d'une rotation de tous les identifiants et jetons accessibles depuis ce poste.
*   **Renforcement :** GitHub préconise désormais de "piner" (fixer) les actions GitHub tierces à leurs empreintes de commit (SHA) complètes pour prévenir toute injection malveillante.

---
[Source](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html){:target="_blank"}
