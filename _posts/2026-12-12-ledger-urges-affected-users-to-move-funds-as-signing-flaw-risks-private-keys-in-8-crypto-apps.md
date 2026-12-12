---
title: 'Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps'
date: 2026-12-12
permalink: /posts/2026/12/12/ledger-urges-affected-users-to-move-funds-as-signing-flaw-risks-private-keys-in-8-crypto-apps/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique des portefeuilles Ledger : Risque d'exposition des clés privées

Une faille de sécurité majeure affectant certains portefeuilles Ledger permet à un attaquant de déduire la clé privée d'un utilisateur après un nombre suffisant de transactions signées. Cette vulnérabilité provient d'un défaut dans l'API de génération de nombres aléatoires du kit de développement logiciel (SDK) de l'entreprise, entraînant un biais dans les signatures.

**Points clés :**
*   **Origine :** Mauvaise implémentation de l'aléa lors de la conversion des données par le SDK lors du processus de signature.
*   **Périmètre :**
    *   Comptes **Bitcoin Taproot** utilisant une version de l'application Bitcoin antérieure à la **2.6.0**.
    *   Sept autres applications : **Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi et Solar**.
*   **Impact :** L'exploitation nécessite de nombreuses signatures provenant de la même clé. Les adresses n'ayant jamais envoyé de fonds ne sont pas vulnérables. Des preuves d'exploitation ont été observées sur la blockchain, avec des centaines d'adresses Taproot vidées récemment.
*   **Sécurité :** La phrase de récupération (seed) n'est pas compromise. Les autres types de comptes Bitcoin (SegWit, Legacy) ne sont pas affectés.

**Recommandations pour les utilisateurs :**
1.  **Mise à jour :** Mettre immédiatement à jour le firmware de l'appareil (si nécessaire) et l'application Bitcoin vers la version **2.6.0** (ou la plus récente pour les autres applications concernées).
2.  **Migration des fonds :**
    *   **Pour les comptes Taproot :** Déplacer les fonds vers un nouveau portefeuille (nouvelle seed phrase) ou, au minimum, vers un nouveau compte de type Native SegWit (bc1q). Ne plus utiliser l'ancienne adresse.
    *   **Pour les 7 autres applications :** Si de nombreuses transactions ont été signées, transférer les fonds vers un nouveau compte créé après la mise à jour.
3.  **Ordinals/Runes :** Transférer d'abord ces actifs vers une nouvelle phrase de récupération via un portefeuille compatible pour éviter toute perte permanente.
4.  **Précautions :** N'effectuer les mises à jour que via l'interface officielle "Ledger Wallet". Ledger ne demandera jamais la phrase de récupération ou ne contactera pas les utilisateurs par message privé.

---
[Source](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html){:target="_blank"}
