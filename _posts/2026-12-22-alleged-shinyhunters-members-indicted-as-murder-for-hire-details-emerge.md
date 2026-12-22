---
title: 'Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge'
date: 2026-12-22
permalink: /posts/2026/12/22/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/
tags:
- veille-cyber
- krebs
---
### Démantèlement et dérives criminelles du gang ShinyHunters

Le ministère de la Justice américain a inculpé deux ressortissants français, Adel Zohair El Mainy et Raphael Lenoir, pour leur rôle fondateur au sein du groupe cybercriminel **ShinyHunters**. Parallèlement, le leader présumé du groupe, Pepijn van der Stap, fait face à des accusations de complot en vue de meurtre aux Pays-Bas.

**Points clés :**
*   **Évolution du groupe :** ShinyHunters est passé d'un noyau de hackers français à un réseau décentralisé (souvent sous l'alias "SLSH") ayant absorbé des membres des groupes *Scattered Spider* et *Lapsus$*.
*   **Modus Operandi :** Le groupe utilise l'ingénierie sociale (vishing), le vol de données dans des bases cloud (Snowflake, Salesforce, Salesloft) et l'extorsion sous menace de publication.
*   **Escalade de la violence :** Le groupe est passé de l'extorsion financière au harcèlement physique et aux menaces de mort ("hitman-for-hire") contre des chercheurs en sécurité et des agents du FBI.
*   **Infiltration :** Des chercheurs (Google/Mandiant) ont infiltré le groupe, contribuant à identifier ses membres et à perturber leurs opérations.

**Vulnérabilités exploitées :**
L'article ne mentionne pas de CVE spécifiques, mais souligne les vecteurs d'attaque suivants :
*   **Ingénierie sociale :** Utilisation du "vishing" pour usurper l'identité du support technique.
*   **Outils malveillants :** Installation de versions corrompues d'outils légitimes (ex: *Salesforce Data Loader*).
*   **Configuration Cloud :** Exploitation des intégrations entre plateformes (ex: *Salesloft Drift* vers *Salesforce*).

**Recommandations de sécurité :**
*   **Protection des identités :** Renforcer la vigilance face aux appels de support technique et sensibiliser les employés au *vishing*.
*   **Sécurisation des accès :** Appliquer le principe du moindre privilège, particulièrement pour les outils d'administration et les intégrations API entre services cloud.
*   **Gestion des intégrations :** Auditer régulièrement les autorisations accordées aux applications tierces connectées à des bases de données sensibles.
*   **Détection :** Surveiller activement les activités inhabituelles sur les forums cybercriminels et les mentions de menaces ciblées contre le personnel de sécurité.

---
[Source](https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/){:target="_blank"}
