---
title: 'How we use ML tools to detect lateral movement'
date: 2026-12-11
permalink: /posts/2026/12/11/how-we-use-ml-tools-to-detect-lateral-movement/
tags:
- veille-cyber
- securelist
---
### Détection du mouvement latéral par l'apprentissage automatique

Le mouvement latéral (MITRE ATT&CK TA0008) est une tactique complexe à identifier car les attaquants utilisent des outils légitimes (RDP, SMB, WinRM) pour se déplacer dans le réseau. Pour contrer cela, une approche basée sur l'apprentissage automatique (ML) a été développée pour isoler les comportements anormaux parmi des millions d'événements de connexion Windows (ID 4624/4625).

**Points clés** :
*   **Approche hybride** : Combinaison d'une logique algorithmique naïve (basée sur des listes blanches et des seuils) et de modèles d'apprentissage non supervisés (*Isolation Forest*).
*   **Agrégation de données** : Optimisation via Redis pour stocker l'historique des connexions par compte utilisateur et calculer quotidiennement des scores d'anomalie (Z-score ou *RelScore*).
*   **Enrichissement par LLM** : Utilisation d'un modèle de langage pour générer automatiquement une pré-investigation à partir des journaux d'événements (via l'outil `event2text`), permettant une priorisation des alertes basée sur un score de suspicion (1 à 5).
*   **Collaboration métier** : L'efficacité du système repose sur un retour d'expérience constant entre les équipes SOC et Data Science.

**Défis et vulnérabilités identifiés** :
*   **Collisions d'identifiants** : L'utilisation du nom d'utilisateur provoque des faux positifs dans des infrastructures complexes ; l'utilisation du *TargetUserSid* est impérative.
*   **Données éparses** : La rareté des connexions vers de nouveaux hôtes rend les méthodes statistiques classiques (Z-score) inefficaces ; l'usage du *RelScore* (avec lissage de Laplace) est nécessaire.
*   **Bruit des adresses IP** : La détection basée sur les nouvelles adresses IP génère trop de faux positifs (VPN, DHCP, serveurs mandataires).
*   **Biais de données** : Inclure la valeur suspecte dans le calcul statistique du jour peut masquer l'anomalie (il faut exclure la valeur testée du calcul quotidien).

**Recommandations** :
*   **Prioriser les connexions réussies (4624)** : Les échecs de connexion (4625) génèrent trop de bruit (brute force, erreurs de configuration) et masquent le mouvement latéral réel.
*   **Intégrer le contexte Kerberos** : Utiliser les événements 4768 et 4769 pour enrichir la visibilité sur les adresses IP.
*   **Filtrer par rôle** : Exclure systématiquement les contrôleurs de domaine des alertes de mouvement latéral pour réduire les faux positifs.
*   **Automatiser le contexte** : Convertir les journaux bruts en formats lisibles (Markdown) pour que l'IA puisse fournir des synthèses exploitables immédiatement aux analystes.
*   **Priorisation intelligente** : Ne pas se limiter à la détection, mais utiliser des scores de suspicion générés par LLM pour classer les alertes à investiguer en priorité.

---
[Source](https://securelist.com/ml-algorithm-for-detecting-lateral-movement/122219/){:target="_blank"}
