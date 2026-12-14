---
title: 'Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication'
date: 2026-12-14
permalink: /posts/2026/12/14/microsoft-365-flaw-let-attackers-spoof-over-100-brands-and-bypass-email-authentication/
tags:
- veille-cyber
- hackernews
---
### Campagne SoftSeal : Vulnérabilité d'usurpation d'identité via Microsoft 365

Une campagne malveillante baptisée **SoftSeal**, active depuis octobre 2026, a permis à des attaquants d'usurper l'identité de plus de 100 grandes marques (GitHub, Cisco, American Airlines, etc.) en exploitant une faille dans l'infrastructure de messagerie de Microsoft 365. Cette technique a permis l'envoi de dizaines de millions d'emails frauduleux contournant les mécanismes d'authentification standards.

**Points clés :**
* **Mécanisme d'attaque :** Les attaquants ont détourné les "connecteurs entrants" (*inbound connectors*) conçus pour les organisations hybrides. En configurant un serveur externe pour relayer des emails via Microsoft 365, les attaquants trompaient le système pour qu'il traite ces messages comme internes.
* **Validation frauduleuse :** Le système Exchange ajoutait une signature de confiance aux emails, faisant croire aux destinataires que les protocoles SPF, DMARC et ARC avaient été validés avec succès, alors que le domaine expéditeur était falsifié.
* **Impact :** La légitimité apparente des emails, relayés par l'infrastructure reconnue de Microsoft, a permis de contourner les filtres de sécurité des systèmes de messagerie destinataires (comme Gmail).

**Vulnérabilités :**
* L'exploitation repose sur une faille logique dans la gestion des **"Enhanced Filtering"** et des **"Inbound Connectors"** d'Exchange Online Protection (référencée sous l'identifiant **ADV260002**).

**Recommandations :**
* **Correctif déployé :** Microsoft a mis en place une règle de confinement mondiale dans *Microsoft Defender for Office 365* pour bloquer les messages utilisant ce schéma d'attaque.
* **Usage des connecteurs :** Microsoft rappelle que les connecteurs entrants de type "OnPremises" ne doivent pas être utilisés pour relayer des emails en masse vers Internet. 
* **Validation :** Pour les organisations ayant un besoin légitime de ces connecteurs, Microsoft impose désormais une procédure de justification métier auprès du support technique pour autoriser leur maintien ou leur création.

---
[Source](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html){:target="_blank"}
