---
title: 'Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP'
date: 2026-12-19
permalink: /posts/2026/12/19/google-finds-new-way-to-trigger-critical-linux-kernel-flaw-without-multipath-tcp/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique du noyau Linux : au-delà du Multipath TCP

Une faille critique dans la gestion des connexions TCP du noyau Linux, initialement associée à l'utilisation du protocole Multipath TCP (MPTCP), s'avère être exploitable via des connexions TCP classiques. Une démonstration technique de Google Project Zero confirme que cette vulnérabilité peut être déclenchée sur n'importe quel système acceptant des connexions IPv4, invalidant ainsi l'idée que désactiver MPTCP constitue une protection suffisante.

**Points clés :**
*   **Nature de la faille :** Il s'agit d'une condition de concurrence (race condition) menant à une vulnérabilité de type *use-after-free* lors de l'initialisation des connexions IPv4.
*   **Mécanisme :** En manipulant des paquets IP fragmentés, un attaquant peut forcer le traitement d'une même connexion sur deux cœurs de processeur distincts, provoquant l'accès à une zone mémoire déjà libérée.
*   **Impact :** La vulnérabilité est notée 9.8/10 sur l'échelle CVSS. Bien que les preuves d'exploitation réelle soient absentes, le risque théorique inclut l'exécution de code arbitraire avec des privilèges root.

**Vulnérabilité :**
*   **CVE-2026-98432** : Présente depuis le noyau 4.4, elle affecte les systèmes traitant des connexions TCP entrantes.

**Recommandations :**
*   **Mise à jour immédiate :** Appliquer les correctifs du noyau fournis par les distributions (ex: versions 5.10.272, 6.1.190, 6.12.113, 7.2.10 et supérieures).
*   **Reboot obligatoire :** L'installation du correctif ne prend effet qu'après un redémarrage du système sur le nouveau noyau.
*   **Atténuation temporaire :** En cas d'impossibilité de redémarrage immédiat, Red Hat recommande d'utiliser des règles `nftables` pour bloquer les paquets IPv4 TCP contenant des options d'en-tête, bien que cette mesure ne soit pas exhaustive et puisse impacter le trafic réseau légitime.

---
[Source](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html){:target="_blank"}
