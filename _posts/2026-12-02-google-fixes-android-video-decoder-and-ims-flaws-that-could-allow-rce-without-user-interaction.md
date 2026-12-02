---
title: 'Google Fixes Android Video Decoder and IMS Flaws That Could Allow RCE Without User Interaction'
date: 2026-12-02
permalink: /posts/2026/12/02/google-fixes-android-video-decoder-and-ims-flaws-that-could-allow-rce-without-user-interaction/
tags:
- veille-cyber
- hackernews
---
### Correctifs de sécurité critiques pour Android 17 QPR2

Google a publié une mise à jour de sécurité corrigeant 85 vulnérabilités dans Android 17 QPR2. Parmi celles-ci, trois failles majeures permettent l'exécution de code à distance (RCE) sans aucune interaction de l'utilisateur. Aucune exploitation active n'a été signalée à ce jour.

**Points clés :**
* La mise à jour concerne 23 modèles de Pixel (du 6a au 11 Pro Fold).
* Le niveau de correctif de sécurité requis est le **2026-12-01 ou ultérieur**.
* Aucune solution de contournement spécifique n'est disponible ; les mesures de protection intégrées (Play Protect) sont les seules défenses pour les appareils non mis à jour.

**Vulnérabilités majeures (RCE) :**
* **CVE-2026-59024 :** Erreur de logique dans le décodeur vidéo MPEG-2 entraînant un débordement mémoire (Score CISA : 9.8/10).
* **CVE-2026-59039 :** Condition de concurrence (race condition) dans le sous-système IP Multimedia Subsystem (IMS) provoquant une corruption mémoire.
* **CVE-2026-49928 :** Dépassement d'entier (integer overflow) permettant l'exécution de code à proximité physique de l'appareil.

**Autres vulnérabilités notables :**
* **CVE-2026-45530 :** Contournement de permission dans le format APEX (accès local requis).
* **CVE-2026-58897 :** Erreur logique permettant un contournement de permission à distance (Score CISA : 9.8/10).

**Recommandations :**
* Vérifiez la version du correctif de sécurité dans les paramètres de votre appareil.
* Installez la mise à jour système de décembre 2026 dès qu'elle est proposée sur votre terminal.
* Activez les fonctionnalités de protection avancée (USB protection, désactivation de la reconnexion automatique aux Wi-Fi non sécurisés) incluses dans la nouvelle version.

---
[Source](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html){:target="_blank"}
