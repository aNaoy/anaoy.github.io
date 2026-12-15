---
title: 'Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs'
date: 2026-12-15
permalink: /posts/2026/12/15/bex-supply-chain-attack-dumps-production-secrets-into-public-github-actions-logs/
tags:
- veille-cyber
- hackernews
---
### Compromission de la Supply Chain : Bex détourne les logs GitHub Actions

Une attaque de type "supply chain" a visé le dépôt open-source **bex-co/bex**, compromettant les workflows d'intégration continue (CI) pour exfiltrer des secrets de production vers les logs publics de GitHub Actions. Les attaquants ont réussi à injecter du code malveillant directement sur la branche principale en usurpant l'identité du mainteneur.

**Points clés :**
*   **Méthode d'exfiltration :** Au lieu d'utiliser des connexions sortantes (détectables), les attaquants ont encodé les secrets (kubeconfig, tokens API, clés privées) en formats HEX, REV et DOT. Ces données sont imprimées dans les logs de build publics, contournant ainsi le système de masquage automatique des secrets de GitHub.
*   **Phases de l'attaque :**
    1.  Envoi de données vers un serveur distant.
    2.  Modification du redacteur de logs du projet pour autoriser l'affichage des secrets dans les logs publics.
    3.  Utilisation de l'application GitHub officielle du projet pour créer des branches éphémères contenant des scripts d'exfiltration supplémentaires.
*   **Impact :** L'attaque a outrepassé les contrôles des environnements protégés en s'exécutant au sein de workflows jugés "fiables".

**Vulnérabilités :**
*   Il ne s'agit pas d'une vulnérabilité logicielle classique (CVE), mais d'une **faille de conception dans le modèle de confiance des CI**. L'utilisation de logs publics pour des processus de build manipulés permet de rendre les secrets accessibles à n'importe qui, même si GitHub tente de les masquer, puisque l'encodage transforme la signature des données.

**Recommandations :**
*   **Audit des logs :** Rechercher dans les journaux de build la présence de chaînes suspectes comme `EXFILB64::` ou de longues séquences encodées en Base64.
*   **Intégrer les logs dans la menace :** Considérer les logs de build comme un canal d'exfiltration potentiel. Ne jamais supposer que le masquage automatique de secrets est une sécurité infaillible contre l'encodage de données.
*   **Sécurisation CI/CD :** Appliquer strictement le principe du moindre privilège aux jetons utilisés par les workflows et limiter l'accès aux secrets sensibles aux seuls workflows explicitement approuvés avec une revue de code rigoureuse (interdiction des poussées directes sur `main`).

---
[Source](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html){:target="_blank"}
