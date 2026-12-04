---
title: 'New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets'
date: 2026-12-04
permalink: /posts/2026/12/04/new-unpatched-zimbra-flaw-lets-hackers-keep-mailbox-access-even-after-password-resets/
tags:
- veille-cyber
- hackernews
---
### Persistance d'accès non autorisés dans Zimbra Collaboration Suite

Des chercheurs de Rapid7 ont identifié une série de neuf vulnérabilités critiques dans Zimbra Collaboration Suite. La plus préoccupante permet à un attaquant de maintenir un accès permanent à une boîte mail, même après que la victime a réinitialisé son mot de passe et révoqué ses sessions actives.

**Points clés :**
* **Persistance de l'accès :** L'exploitation de la fonction de délégation `loginAs` permet à un attaquant de créer une autorisation d'accès permanente. Comme cette délégation utilise ses propres identifiants, le changement de mot de passe du propriétaire légitime ne révoque pas l'accès du pirate.
* **Vecteurs d'entrée :** L'accès initial est généralement obtenu via des failles de type Cross-Site Scripting (XSS) stocké dans les clients web de Zimbra, permettant l'exécution de scripts malveillants lors de la consultation d'e-mails ou de calendriers.
* **Vulnérabilités non corrigées :** Cinq des neuf failles identifiées ne disposent pas encore de correctif public.
* **Discrétion :** Les accès délégués frauduleux ne sont pas visibles dans l'interface de gestion classique des délégués ("Delegates view"), rendant la détection complexe.

**Vulnérabilités majeures (sans correctif au moment du rapport) :**
* **CVE-2026-137843 (CVSS 8.1) :** Contournement de la délégation permettant le maintien d'accès persistant.
* **CVE-2026-93648 (CVSS 9.3) :** XSS stocké dans le planificateur (Classic Scheduler).
* **CVE-2026-93627, CVE-2026-93628, CVE-2026-93629 (CVSS 5.3) :** Failles liées aux calendriers permettant l'altération de réunions, la falsification de réponses (RSVP) ou l'insertion de faux rendez-vous.

**Recommandations :**
* **Mise à jour :** Appliquer immédiatement les dernières versions disponibles, notamment la 10.1.21 qui corrige trois des failles XSS.
* **Audit des permissions :** Inspecter manuellement les listes de contrôle d'accès (ACL) de chaque boîte mail pour identifier et supprimer les attributions de droits `loginAs` suspectes ou non autorisées.
* **Réponse aux incidents :** En cas de compromission avérée, ne pas se limiter à une réinitialisation de mot de passe ; une investigation spécifique sur les droits de délégation est indispensable pour expulser l'attaquant.

---
[Source](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html){:target="_blank"}
