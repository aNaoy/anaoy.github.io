---
title: 'Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL'
date: 2026-12-25
permalink: /posts/2026/12/25/leaked-adoptium-key-used-to-sign-temurin-17-marketplace-listing-with-altered-download-url/
tags:
- veille-cyber
- hackernews
---
### Compromission de la chaîne d'approvisionnement : Eclipse Adoptium

Le projet Eclipse Adoptium a subi une compromission majeure suite au vol de secrets CI (Intégration Continue) via des comptes bots (`adoptium-bot` et `eclipse-temurin-bot`). Ces secrets ont été exposés dans des logs publics GitHub, permettant à des attaquants de détourner temporairement un lien de téléchargement sur le marketplace pour une version de Temurin 17 Linux vers un serveur tiers malveillant.

**Points clés :**
*   **Vecteur d'attaque :** Utilisation de workflows CI malveillants pour exfiltrer des jetons d'accès et des secrets (clés de signature, identifiants Artifactory, Docker Hub, etc.) vers des logs publics.
*   **Impact limité :** Bien que la clé de signature du marketplace ait été compromise, les fichiers binaires de Temurin eux-mêmes n'ont pas été modifiés. Le lien piégé conservait le nom d'archive et le checksum SHA-256 originaux, permettant à tout client vérifiant l'intégrité de rejeter le fichier malveillant.
*   **Réponse :** Eclipse Adoptium a mis hors ligne son API, révoqué tous les secrets compromis et mène une enquête approfondie sur ses systèmes de build.

**Vulnérabilités :**
*   **Fuite de secrets par logs CI :** Les workflows ont converti les secrets en formats non masqués par GitHub Actions, les rendant lisibles dans les logs publics.
*   **Absence de revue systématique :** Les changements sur le dépôt `marketplace-data` ont été validés automatiquement par un bot sans intervention humaine suffisante.
*   **CVE :** Aucune CVE spécifique n'a été attribuée à cet incident à ce jour.

**Recommandations :**
*   **Vérification :** Pour tout téléchargement effectué durant l'incident, comparer rigoureusement le SHA-256 et la signature GPG avec les releases officielles.
*   **Filtrage réseau :** Bloquer les requêtes vers le domaine `*.dnslog.cn` au niveau des machines de développement et des serveurs de build.
*   **Durcissement CI :** 
    *   Activer systématiquement la vérification des signatures (`verify-signature: true`) dans les actions GitHub (ex: `setup-java`).
    *   Pour les gestionnaires de paquets (`apt`, `rpm`, `zypper`), s'assurer que les options de vérification des signatures (`gpgcheck=1`) sont activées.
*   **Précautions :** Suspendre les mises à jour provenant des dépôts `packages.adoptium.net` jusqu'à confirmation de la fin de l'audit de sécurité.
*   **Conteneurs :** Utiliser des digests (hashes) fixes pour les images Docker plutôt que des tags variables (comme `latest`) pour éviter l'exécution de versions potentiellement compromises.

---
[Source](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html){:target="_blank"}
