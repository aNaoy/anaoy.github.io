---
title: 'Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself'
date: 2026-12-16
permalink: /posts/2026/12/16/germany-sends-security-alerts-to-keenadu-infected-android-devices-using-the-backdoor-itself/
tags:
- veille-cyber
- hackernews
---
### Intervention de l'État allemand contre la porte dérobée Keenadu

L'Office fédéral de la sécurité de l'information (BSI) en Allemagne déploie une méthode inédite pour alerter les utilisateurs de tablettes Android infectées par le logiciel malveillant **Keenadu**. En utilisant une technique de « sinkholing » (détournement de trafic) autorisée par la loi, l'agence intercepte les communications entre les appareils infectés et les serveurs des attaquants pour afficher directement une notification d'avertissement sur l'écran des utilisateurs.

**Points clés :**
*   **Origine :** Keenadu est une porte dérobée préinstallée au niveau du firmware sur des tablettes Android bon marché, lors de la production ou via des mises à jour OTA.
*   **Mécanisme :** Le malware s'injecte dans le processus `Zygote`, lui octroyant un contrôle quasi total sur l'appareil (vol de données, activation de caméra/micro, fraude publicitaire).
*   **Portée :** Plus de 220 000 appareils infectés ont été identifiés par Kaspersky. Le malware résiste aux réinitialisations d'usine et aux antivirus classiques.
*   **Action du BSI :** L'agence a redirigé le trafic des appareils infectés vers ses propres serveurs pour bloquer les serveurs de commande des pirates et notifier les victimes.

**Vulnérabilités :**
*   **Type :** Attaque de la chaîne d'approvisionnement (Supply-chain attack) affectant le firmware.
*   **CVE :** Aucune CVE spécifique attribuée, car il s'agit d'une compromission logicielle intégrée au système par les fabricants.

**Recommandations :**
*   **Cesser l'utilisation :** Ne pas saisir de mots de passe, informations bancaires ou données sensibles sur les appareils suspects.
*   **Sécurisation immédiate :** Couper la connexion Wi-Fi et les données mobiles de l'appareil.
*   **Nettoyage :** Contacter le fabricant pour obtenir une mise à jour officielle du firmware (propre).
*   **Réinitialisation des accès :** Modifier tous les mots de passe (Google, banques, e-mail) depuis un appareil sain.
*   **Mise au rebut :** Si aucune mise à jour de firmware propre n'est disponible auprès du constructeur, l'appareil doit être considéré comme inutilisable et remplacé.

---
[Source](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html){:target="_blank"}
