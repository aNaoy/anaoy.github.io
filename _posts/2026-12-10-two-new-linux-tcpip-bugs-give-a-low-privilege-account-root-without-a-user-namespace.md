---
title: 'Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace'
date: 2026-12-10
permalink: /posts/2026/12/10/two-new-linux-tcpip-bugs-give-a-low-privilege-account-root-without-a-user-namespace/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités Linux : "Use-After-Rebirth" permet une élévation de privilèges

Deux vulnérabilités critiques affectant la pile réseau TCP/IP du noyau Linux ont été identifiées par le chercheur Hyunwoo Kim. Ces failles permettent à un utilisateur local non privilégié d'obtenir des droits d'administrateur (root) et présentent un risque d'évasion de conteneurs.

**Points clés :**
* **Nature des failles :** Il s'agit de vulnérabilités de type "use-after-free" (UAF) liées à la gestion des sockets réseau. Le noyau réutilise de manière incorrecte des zones mémoire déjà libérées après un changement de rôle ou de famille d'adresse d'un socket.
* **Contournement des défenses :** Contrairement à de nombreuses exploitations de privilèges locaux, ces attaques ne nécessitent pas l'accès aux "user namespaces", rendant les mesures de restriction classiques inefficaces.
* **Impact :** Les failles ont été démontrées avec succès sur Ubuntu (desktop) et sur des terminaux Android (Samsung Galaxy).
* **Changements techniques :** Les correctifs modifient le comportement de l'interface utilisateur du noyau (UAPI), ce qui peut nécessiter une mise à jour ou une réécriture des logiciels dépendant des transitions TCP ou de l'option `IPV6_ADDRFORM` désormais supprimée.

**Vulnérabilités identifiées :**
* **CVE-2026-143204** (Score CVSS : 7.8)
* **CVE-2026-143466** (Score CVSS : 7.8)

**Recommandations :**
* **Mise à jour immédiate :** Appliquer les correctifs du noyau fournis par les distributions Linux dès qu'ils sont disponibles.
* **Priorisation :** Les systèmes multi-utilisateurs, les hôtes de conteneurs et les environnements d'intégration continue (CI) doivent être patchés en priorité, car ils offrent déjà le point d'entrée local nécessaire à l'exploitation.
* **Vérification :** Redémarrer les systèmes après la mise à jour et vérifier la version du noyau actif.
* **Aucun contournement possible :** La restriction des espaces de noms utilisateur (user namespaces) ne protège pas contre ces vulnérabilités.

---
[Source](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html){:target="_blank"}
