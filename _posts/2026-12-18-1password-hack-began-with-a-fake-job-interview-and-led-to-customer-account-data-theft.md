---
title: '1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft'
date: 2026-12-18
permalink: /posts/2026/12/18/1password-hack-began-with-a-fake-job-interview-and-led-to-customer-account-data-theft/
tags:
- veille-cyber
- hackernews
---
### Analyse de l'incident de sécurité chez 1Password

1Password a subi une compromission de ses systèmes internes après qu'un développeur ait été piégé par une fausse offre d'emploi. L'attaquant a utilisé un exercice de codage malveillant pour dérober un jeton d'accès GitHub, permettant l'injection de code non révisé dans un service de production. Bien que des données de compte aient été extraites, les coffres-forts chiffrés des utilisateurs restent sécurisés.

**Points clés :**
*   **Vecteur d'attaque :** Ingénierie sociale via une fausse proposition d'emploi sur LinkedIn menant à l'exécution d'un code malveillant.
*   **Mouvement latéral :** L'attaquant a accédé au poste de travail Linux du développeur via une connexion SSH existante.
*   **Exploitation du pipeline :** Une faille dans le processus de déploiement permettait de publier du code sans revue humaine si celui-ci était tagué comme une "release".
*   **Données compromises :** Informations d'identification des utilisateurs (noms, emails, préférences) et métadonnées de fichiers. Aucun mot de passe ni contenu de coffre-fort n'a été exposé.
*   **Persistance :** L'attaquant a tenté de maintenir l'accès en extrayant des clés privées GitHub App après la révocation de son jeton initial.

**Vulnérabilités :**
*   **Absence de contrôle sur le pipeline CI/CD :** Déploiement automatique de code non vérifié basé uniquement sur des tags.
*   **Configuration insuffisante des terminaux :** Le poste de travail Linux utilisé ne respectait pas l'intégralité des politiques de sécurité (outillage partiel).
*   **1Leak (indépendant de l'incident) :** Une vulnérabilité dans l'extension de navigateur permettait à des sites web malveillants d'inférer des données autofournies (noms, emails, numéros de carte bancaire).

**Recommandations :**
*   **Sécurisation CI/CD :** Imposer une revue obligatoire pour chaque *pull request* et limiter les permissions des jetons à des tâches spécifiques et limitées dans le temps.
*   **Durcissement des terminaux :** Appliquer strictement l'intégralité de la suite de sécurité sur tous les postes de travail et interdire les accès distants non autorisés.
*   **Hygiène utilisateur :** Se méfier des sollicitations de recrutement inattendues incluant des tests techniques.
*   **Mise à jour de l'extension :** Mettre à jour l'extension 1Password vers la version 8.12.50.20 ou supérieure et désactiver l'affichage des emails/noms dans les suggestions d'autoremplissage pour contrer la faille *1Leak*.

---
[Source](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html){:target="_blank"}
