---
title: 'How I taught a fly to detect vishing emails'
date: 2026-12-22
permalink: /posts/2026/12/22/how-i-taught-a-fly-to-detect-vishing-emails/
tags:
- veille-cyber
- securelist
---
### Analyse du connectome de la drosophile pour la détection de phishing

Cette étude explore l'utilisation du connectome (carte neuronale) de la mouche drosophile pour identifier les attaques de type TOAD (*Telephone-Oriented Attack Delivery*), une variante de vishing où un e-mail incite la victime à appeler un numéro frauduleux.

**Points clés :**
*   **Approche expérimentale :** Le connectome est utilisé comme un réseau de neurones récurrents via le *reservoir computing*. Seule la couche de lecture est entraînée, les poids synaptiques du cerveau de la mouche restant fixes.
*   **Limites initiales :** Le modèle de base était inefficace en raison d'un goulot d'étranglement au niveau des neurones de sortie (MBON) et d'une perte de mémoire rapide du réseau sur les textes longs (les informations du début de l'e-mail disparaissent).
*   **Optimisation :** L'intégration des cellules de Kenyon dans la couche de lecture et l'utilisation de fenêtres glissantes avec calcul de moyennes et de maximums ont permis d'atteindre une précision de 0,94.
*   **Verdict technique :** Bien que les performances soient comparables à la méthode classique TF-IDF, la vitesse de traitement est bien trop lente pour un déploiement en production industrielle.

**Vulnérabilités ciblées :**
*   **Attaques TOAD :** Phishing utilisant l'ingénierie sociale pour détourner l'utilisateur vers un canal téléphonique afin d'extraire des informations bancaires ou d'installer des logiciels malveillants. (Aucune CVE spécifique n'est associée, car il s'agit d'une technique d'ingénierie sociale et non d'une faille logicielle).

**Recommandations :**
*   **Privilégier les solutions dédiées :** L'expérimentation démontre que les modèles biologiques, bien qu'intéressants d'un point de vue académique, ne sont pas adaptés à la cybersécurité opérationnelle.
*   **Sécurité des serveurs de messagerie :** Utiliser des solutions de sécurité spécialisées pour le filtrage des e-mails, capables de traiter des flux massifs de données avec une latence minimale, contrairement aux modèles de réseaux neuronaux biologiques complexes.

---
[Source](https://securelist.com/fruit-fly-connectome-versus-vishing-emails/122441/){:target="_blank"}
