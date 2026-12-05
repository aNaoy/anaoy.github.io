---
title: 'Commercial iPhone Spyware UltraMob Went Undetected on Apples App Store for Six Months'
date: 2026-12-05
permalink: /posts/2026/12/05/commercial-iphone-spyware-ultramob-went-undetected-on-apples-app-store-for-six-months/
tags:
- veille-cyber
- hackernews
---
### UltraMob : Un logiciel espion dissimulé sur l'App Store

Le logiciel espion « UltraMob », développé par l'entreprise italienne Robco SpA, a réussi à infiltrer l'App Store d'Apple pendant six mois sous le nom d'application « MySupport ». Destiné aux utilisateurs italiens, ce malware multiplateforme utilise des techniques sophistiquées de contournement pour voler des données sensibles sur iOS et Android.

**Points clés :**
*   **Mécanisme d'infection iOS :** Utilise un raccourci Apple (« Shortcuts ») pour activer le logiciel. L'application se fait passer pour un outil de diagnostic réseau.
*   **Mécanisme d'infection Android :** Recourt au « sideloading » via des sites de phishing imitant des opérateurs mobiles italiens, incitant les victimes à désactiver *Google Play Protect*.
*   **Fonctionnalités malveillantes :** Accès au micro, à la localisation, aux contacts, aux photos et aux conversations WhatsApp/Telegram.
*   **Technique de persistance :** Lecture en boucle d'un fichier MP3 silencieux sur iOS pour éviter la suspension par le système ; utilisation d'une couche transparente sur Android pour empêcher la désinstallation.
*   **Tromperie :** Utilisation de tests fonctionnels (ex: « test audio ») pour obtenir légitimement les autorisations système (microphone, accès aux fichiers).

**Vulnérabilités exploitées :**
*   **bad_query :** Un exploit d'évasion de sandbox iOS (utilisé dans la version 1.1.7) permettant l'accès aux données WhatsApp. Fonctionne sur iOS 26.0 à 26.6.1 et 27.0 beta 4.

**Recommandations :**
*   **Mises à jour :** Maintenir le système d'exploitation à jour pour bénéficier des derniers correctifs de sécurité (comme celui corrigeant *bad_query*).
*   **Prudence avec les applications :** Éviter de télécharger des applications recommandées via des SMS ou des liens suspects, même si elles semblent provenir d'opérateurs officiels.
*   **Autorisations :** Être vigilant concernant les demandes d'accès aux données sensibles (contacts, photos, micro) sollicitées par des applications utilitaires.
*   **Sécurité Android :** Ne jamais désactiver *Google Play Protect* ou autoriser l'installation d'applications provenant de sources inconnues.

---
[Source](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html){:target="_blank"}
