---
title: 'Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track'
date: 2026-12-25
permalink: /posts/2026/12/25/researcher-finds-3-wolfssl-client-certificate-bypasses-all-patched-with-no-cves-to-track/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités critiques de contournement de l'authentification dans wolfSSL

Le chercheur en sécurité Abhinav Agarwal a identifié trois failles permettant de contourner l'authentification par certificat client (mTLS) dans la bibliothèque TLS **wolfSSL**. Ces vulnérabilités, bien que corrigées, ne font l'objet d'aucun identifiant CVE officiel, rendant leur suivi difficile pour les équipes de sécurité.

#### Points clés
*   **Impact :** Les failles permettent à des clients non autorisés de s'authentifier avec succès, contournant les contrôles d'accès TLS.
*   **Absence de CVE :** Le fournisseur (wolfSSL) n'a pas attribué de CVE à ces correctifs, ce qui signifie que les outils de scan de vulnérabilités automatisés ne détecteront pas l'exposition.
*   **Contexte :** Les tests ont été réalisés sur le serveur web nginx (intégré avec wolfSSL).

#### Vulnérabilités identifiées
1.  **Persistance de confiance non autorisée :** Une autorité de certification fournie par le client restait "approuvée" par le serveur après une tentative de connexion échouée, permettant aux requêtes suivantes d'être acceptées.
2.  **Confusion de chaîne de certificats :** Les certificats de la propre chaîne du serveur étaient incorrectement considérés comme des émetteurs de confiance pour les clients.
3.  **Défaut de reprise de session TLS 1.3 :** Une session reprise acceptait l'identité d'un client sans vérifier la possession de la clé privée correspondante.

#### Recommandations
*   **Mise à jour immédiate :** Passer à la version **wolfSSL 5.9.6** ou supérieure, qui corrige l'ensemble de ces vulnérabilités. Une simple mise à jour vers la 5.9.4 ne suffit pas, car elle ne corrige pas la faille de persistance de la confiance.
*   **Audit d'inventaire :** Identifier tous les services utilisant wolfSSL pour vérifier les certificats clients (mTLS). Ne pas se fier aux versions de nginx, mais vérifier spécifiquement la version de la bibliothèque liée.
*   **Redéploiement complet :** Après la mise à jour de la bibliothèque, il est impératif de reconstruire les applications et les images de conteneurs (si liés statiquement) et de redémarrer les services pour s'assurer que les anciens processus de travail (worker processes) soient terminés.

---
[Source](https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html){:target="_blank"}
