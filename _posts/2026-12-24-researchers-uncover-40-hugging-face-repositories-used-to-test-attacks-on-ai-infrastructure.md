---
title: 'Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure'
date: 2026-12-24
permalink: /posts/2026/12/24/researchers-uncover-40-hugging-face-repositories-used-to-test-attacks-on-ai-infrastructure/
tags:
- veille-cyber
- hackernews
---
### Campagne de tests malveillants sur l'infrastructure IA de Hugging Face

Des chercheurs de JFrog ont identifié une campagne coordonnée utilisant plus de 40 dépôts sur Hugging Face pour tester des vecteurs d'attaque contre les pipelines d'ingestion de modèles IA. L'objectif semble être d'identifier des vulnérabilités au sein de l'infrastructure backend, avec des indices pointant vers la plateforme *fal.ai* comme cible potentielle.

**Points clés :**
*   **Infrastructure de test :** Les attaquants utilisent des comptes (dont certains établis depuis 2023) pour déployer des charges utiles variées et tester les limites de sécurité des serveurs.
*   **Techniques de sondage :** Utilisation de scripts de reconnaissance par navigateur et de fichiers malveillants pour exfiltrer des variables d'environnement et accéder aux métadonnées cloud (AWS/Google Cloud).
*   **Attaques potentielles :** Détection de tests de type TOCTOU (*Time-of-Check-to-Time-of-Use*), visant à remplacer un fichier sain par un fichier malveillant après sa validation initiale.

**Vulnérabilités ciblées :**
*   **Désérialisation non sécurisée :** Utilisation de fichiers `pickle` malveillants pour exécuter du code lors du chargement des modèles.
*   **SSRF (Server-Side Request Forgery) :** Sondage des services internes (Redis, Consul, Nomad, etc.) et des points de terminaison de métadonnées cloud.
*   **Injection :** Tentatives d'injection via les métadonnées et les fichiers de configuration des modèles.
*   **Corruption de parsing :** Utilisation de fichiers `SafeTensors` malformés pour tester la robustesse des validateurs de fichiers.
*   *Note : Aucune CVE spécifique n'est citée, car il s'agit d'une campagne de recherche active ciblant des faiblesses logiques et d'implémentation plutôt que des vulnérabilités logicielles connues.*

**Recommandations :**
*   **Validation stricte :** S'assurer que le fichier validé lors de l'inspection de sécurité est identique à celui chargé en production pour éviter les attaques TOCTOU.
*   **Isolation du pipeline :** Exécuter l'ingestion et le chargement des modèles dans des environnements isolés (sandboxing) sans accès aux services internes ou aux métadonnées du fournisseur cloud.
*   **Nettoyage des entrées :** Ne jamais faire confiance aux métadonnées des modèles et parser les fichiers avec des bibliothèques sécurisées et à jour.
*   **Surveillance :** Monitorer les appels réseau sortants provenant des processus de chargement de modèles pour détecter des tentatives d'exfiltration vers des sites tiers (type `webhook.site`).

---
[Source](https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html){:target="_blank"}
