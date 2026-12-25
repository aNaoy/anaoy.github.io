---
title: 'Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian'
date: 2026-12-25
permalink: /posts/2026/12/25/google-uncovers-linux-backdoor-hidden-in-anacron-package-shipped-with-ubuntu-and-debian/
tags:
- veille-cyber
- hackernews
---
### Découverte d'une porte dérobée critique dans Anacron

Des chercheurs de Google ont identifié une porte dérobée (backdoor) insérée malicieusement dans le paquet `anacron` des distributions Debian et Ubuntu. Introduite en décembre 2025 sous couvert d'une correction de bug, cette vulnérabilité permet à un attaquant local d'exécuter du code arbitraire avec les privilèges `root`.

**Points clés :**
*   **Mécanisme :** Le code malveillant vérifie l'existence d'un fichier spécifique dans `/tmp` (taille de 4 Ko). Si ce fichier correspond à un hash SHA-256 prédéfini, le système l'exécute comme une commande avec les droits administrateur.
*   **Dissimulation :** La porte dérobée était cachée dans le fichier `readtab.c` et contournait la journalisation système pour rester invisible dans les logs.
*   **Contexte :** Cet incident souligne la vulnérabilité des chaînes d'approvisionnement logicielles, rappelant l'affaire XZ Utils.

**Vulnérabilité :**
*   **CVE-2026-159651** (Score CVSS : 7.0)
*   **Versions affectées :** Anacron 2.3-46 à 2.3-53 (incluant 2.3-50ubuntu1).

**Recommandations :**
*   **Mise à jour immédiate :** Appliquer les correctifs fournis par les gestionnaires de paquets. La version **2.3-53.1** pour Debian et la version **2.3-50ubuntu1.1** pour Ubuntu corrigent cette faille en supprimant le code malveillant.
*   **Vigilance :** Bien que l'exploitation nécessite un accès local, il est recommandé de surveiller les accès inhabituels au répertoire `/tmp` sur les systèmes serveurs et postes de travail.

---
[Source](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html){:target="_blank"}
