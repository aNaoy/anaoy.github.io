---
title: 'Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts'
date: 2026-12-18
permalink: /posts/2026/12/18/critical-vmware-flaws-could-enable-vm-escape-and-arbitrary-code-execution-on-hosts/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilités critiques affectant les solutions VMware

Broadcom a publié des correctifs pour 13 vulnérabilités touchant VMware ESXi, vCenter, Workstation, Fusion et Remote Console. Plusieurs failles critiques permettent à un attaquant disposant de privilèges administratifs au sein d'une machine virtuelle (VM) d'exécuter du code sur l'hôte physique ou de s'en échapper.

#### Points clés
*   **Évasion de VM :** Plusieurs failles critiques permettent une évasion complète de la machine virtuelle vers l'hôte.
*   **Vecteurs d'attaque :** Les vulnérabilités concernent principalement les périphériques virtuels (graphiques 3D, réseau VMXNET3) et les fonctionnalités de partage de fichiers (9PFS, HGFS).
*   **Vecteur vCenter :** Une faille d'injection de commande dans les workflows SMB de vCenter permet une exécution arbitraire de code via la manipulation des sauvegardes.

#### Vulnérabilités majeures
*   **CVE-2026-149556 (CVSS 9.3) :** Accès mémoire hors limites dans le périphérique graphique SVGA (risque d'évasion de VM).
*   **CVE-2026-149557 (CVSS 9.3) :** Dépassement de tampon dans la fonction de dossiers partagés (9PFS).
*   **CVE-2026-149558 (CVSS 9.3) :** Écriture hors limites dans l'adaptateur réseau virtuel VMXNET3.
*   **CVE-2026-149559 (CVSS 8.1) :** Abus de points de reparse dans HGFS, permettant d'accéder à des fichiers hors des dossiers partagés sur l'hôte.
*   **CVE-2026-149565 (CVSS 8.8) :** Injection de commande dans le workflow SMB de vCenter.
*   **CVE-2026-149568 (CVSS 8.8) :** Écriture hors limites via un lien malveillant.

#### Recommandations
*   **Mise à jour immédiate :** Appliquer les correctifs fournis par Broadcom pour les versions concernées (ESXi 8.0/9.x, Workstation 26H2, Fusion 26H2, vCenter 8.0 U3n, etc.).
*   **Durcissement des configurations :**
    *   Désactiver l'accélération graphique 3D sur les VM qui ne le nécessitent pas.
    *   Désactiver la fonctionnalité 9PFS si elle n'est pas utilisée.
*   **Sécurisation de vCenter :** Restreindre strictement les accès en écriture au répertoire de sauvegarde de vCenter aux seuls comptes de service et administrateurs autorisés.

---
[Source](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html){:target="_blank"}
