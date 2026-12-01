---
title: 'Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot'
date: 2026-12-01
permalink: /posts/2026/12/01/google-and-anthropic-ai-found-an-18-year-old-uefi-flaw-that-can-bypass-secure-boot/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans l'UEFI : Le contournement du Secure Boot via le PXE

Des chercheurs de Google et d'Anthropic ont découvert une faille critique présente depuis 18 ans dans le code EDK II, utilisé par la majorité des constructeurs pour concevoir le firmware UEFI des serveurs et ordinateurs.

**Points clés :**
* **Nature de la faille :** Une vulnérabilité de dépassement de tampon dans le pilote PXE (utilisé pour le démarrage réseau), permettant une exécution de code avant le chargement du système d'exploitation.
* **Impact :** La faille permet de contourner le mécanisme **Secure Boot**, rendant possible l'exécution de systèmes d'exploitation non signés.
* **Complexité :** L'attaque nécessite une position sur le réseau cible pendant la phase de démarrage réseau et la connaissance de la version spécifique du firmware.
* **Découverte par IA :** La faille a été identifiée indépendamment par les modèles d'IA de Google (Gemini) et d'Anthropic (Claude), soulignant la capacité croissante de l'IA à découvrir des vulnérabilités complexes dans du code non maintenu.
* **Statut :** Bien que le correctif existe dans le code source EDK II, le déploiement réel dépend des fabricants de matériel (BIOS/firmware). La mise à jour des packages logiciels ne suffit pas à sécuriser les serveurs physiques.

**Vulnérabilité identifiée :**
* **CVE-2026-97631** (Score : 9.5/10)

**Recommandations :**
1. **Mises à jour du firmware :** Appliquer les mises à jour BIOS/UEFI fournies par les constructeurs (HPE, Supermicro, etc.) dès leur disponibilité.
2. **Désactivation du PXE :** Désactiver la fonction de démarrage réseau (PXE) dans le BIOS si elle n'est pas nécessaire.
3. **Segmentation réseau :** Maintenir les réseaux de provisionnement isolés pour limiter l'exposition.
4. **Filtrage ICMP :** Mettre en place des filtres sur les messages d'erreur ICMP surdimensionnés pouvant être utilisés pour l'exploitation, tout en restant vigilant sur l'impact potentiel sur la découverte de MTU.
5. **Surveillance :** Anticiper un délai de déploiement des correctifs pouvant s'étendre sur plusieurs mois.

---
[Source](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html){:target="_blank"}
