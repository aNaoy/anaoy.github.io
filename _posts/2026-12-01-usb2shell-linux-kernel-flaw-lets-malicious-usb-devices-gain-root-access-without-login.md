---
title: 'USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access Without Login'
date: 2026-12-01
permalink: /posts/2026/12/01/usb2shell-linux-kernel-flaw-lets-malicious-usb-devices-gain-root-access-without-login/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité USB2Shell : Exécution de code root via USB

La faille **USB2Shell** permet à un périphérique USB malveillant d'exécuter des commandes avec les privilèges root sur un système Linux, sans aucune interaction utilisateur ni authentification. L'attaque exploite une vulnérabilité dans le noyau Linux lors de la phase automatique de détection du matériel.

**Points clés :**
* **Vecteur d'attaque :** Utilisation d'un périphérique USB programmé pour contrefaire des données ATA lors de sa connexion.
* **Mécanisme :** Une erreur de gestion de tampon (buffer overflow) dans le cœur SCSI du noyau permet de lire et de modifier la pile mémoire du noyau. Cela peut mener au contournement du KASLR (Kernel Address Space Layout Randomization) et à l'exécution de code arbitraire.
* **Portée :** Concerne les noyaux Linux depuis la version 6.5. La vulnérabilité est déclenchée dès que le périphérique est branché, rendant les écrans de verrouillage inopérants.
* **Origine :** La faille a été identifiée et corrigée grâce à une collaboration entre des chercheurs de Drivesec et le système d'examen de code par IA "Sashiko".

**Vulnérabilité identifiée :**
* **CVE-2026-98232**

**Recommandations :**
* **Mise à jour :** Installer les correctifs du noyau fournis par les distributions Linux (le correctif officiel est disponible depuis septembre).
* **Restrictions des pilotes :** Désactiver le chargement des pilotes `usb-storage` et `uas` sur les systèmes qui n'utilisent pas de stockage USB.
* **Sécurisation des ports :** Implémenter des listes d'autorisation pour les périphériques USB via des outils comme **USBGuard** ou configurer le paramètre système `authorized_default=0` pour bloquer les nouveaux périphériques par défaut.

---
[Source](https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html){:target="_blank"}
