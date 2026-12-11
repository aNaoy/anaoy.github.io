---
title: 'Stealing Cryptocurrency Using Look-Alike Addresses'
date: 2026-12-11
permalink: /posts/2026/12/11/stealing-cryptocurrency-using-look-alike-addresses/
tags:
- veille-cyber
- schneier
---
### Fraude par usurpation d'adresses de portefeuille crypto

Les attaquants exploitent la nature irréversible des transactions en cryptomonnaies et la complexité des adresses de portefeuilles pour détourner des fonds. En générant des adresses "sosies" (partageant les premiers et derniers caractères d'une adresse habituelle), les escrocs envoient des transactions insignifiantes aux victimes. Ces adresses apparaissent alors dans l'historique récent de la victime, qui, par simple copier-coller, effectue par erreur des virements vers le compte frauduleux.

**Points clés :**
*   **Ampleur financière :** Plus de 89 millions d'USDT détournés en moins de trois ans.
*   **Mode opératoire :** Ciblage basé sur l'analyse de la blockchain publique pour identifier les destinataires fréquents, suivi de la génération d'adresses miroir.
*   **Cibles :** Les transactions les plus importantes (supérieures à 100 000 USDT) représentent 62 % des pertes totales.
*   **Réactivité :** 49 % des erreurs surviennent dans les 24 heures suivant l'apparition de l'adresse piégée dans l'historique.

**Vulnérabilités :**
*   Absence de mécanisme d'annulation de transaction.
*   Conception des adresses cryptographiques (longues chaînes alphanumériques illisibles) incitant les utilisateurs à copier-coller sans vérifier l'adresse complète.
*   Transparence totale de la blockchain permettant l'analyse des flux de transactions par des tiers malveillants.
*   *Note : Il ne s'agit pas d'une faille logicielle spécifique (CVE), mais d'une exploitation de l'interface utilisateur et de l'architecture des portefeuilles.*

**Recommandations :**
*   **Vérification rigoureuse :** Ne jamais se fier uniquement aux premiers ou derniers caractères d'une adresse. Vérifiez l'intégralité de la chaîne avant de valider un transfert.
*   **Utilisation de carnets d'adresses sécurisés :** Enregistrez manuellement les adresses de confiance et utilisez ces entrées plutôt que de copier des données directement depuis l'historique des transactions.
*   **Test de transaction :** En cas de doute ou pour des montants importants, effectuez toujours un virement de test avec une somme négligeable avant d'envoyer la totalité des fonds.
*   **Prudence accrue :** Soyez vigilant face à toute activité inattendue ou "lure" (transaction entrante minime) apparaissant soudainement dans votre historique.

---
[Source](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html){:target="_blank"}
