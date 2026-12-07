---
title: 'Vulnérabilité dans Microsoft Exchange Server Subscription Edition RTM (07 décembre 2026)'
date: 2026-12-07
permalink: /posts/2026/12/07/vulnerabilite-dans-microsoft-exchange-server-subscription-edition-rtm-07-decembre-2026/
tags:
- veille-cyber
- certfr
---
### Vulnérabilité critique active sur Microsoft Exchange Server

Microsoft a identifié une vulnérabilité critique affectant Exchange Server Subscription Edition RTM, actuellement exploitée par des attaquants. Par ailleurs, les versions 2016 et 2019 ne sont plus supportées et présentent un risque élevé.

**Points clés :**
*   **Vulnérabilité :** CVE-2026-145693.
*   **Impact :** Injection de code indirecte (XSS) et contournement de politique de sécurité via Outlook Web Access.
*   **Statut :** Exploitation active détectée.
*   **Obsolescence :** Exchange Server 2016 et 2019 sont en fin de vie et vulnérables.

**Recommandations :**
*   **Activation des mesures d'urgence :** S'assurer que le service *Exchange Emergency Mitigation Service* est opérationnel via le script de vérification fourni par Microsoft.
*   **Environnements déconnectés :** Appliquer manuellement la procédure de contournement spécifique détaillée par l'éditeur.
*   **Veille de sécurité :** Surveiller activement les publications de Microsoft pour le déploiement immédiat du correctif officiel dès sa sortie.

---
[Source](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-019/){:target="_blank"}
