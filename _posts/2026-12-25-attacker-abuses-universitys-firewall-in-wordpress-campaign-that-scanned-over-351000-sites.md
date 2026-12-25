---
title: 'Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites'
date: 2026-12-25
permalink: /posts/2026/12/25/attacker-abuses-universitys-firewall-in-wordpress-campaign-that-scanned-over-351000-sites/
tags:
- veille-cyber
- hackernews
---
### Campagne d'attaques WordPress assistée par IA via un pare-feu détourné

Des cyberattaquants ont utilisé l'infrastructure réseau d'une université indonésienne, plus précisément un pare-feu OPNsense, pour mener une campagne massive de scan et d'exploitation ciblant des sites WordPress. L'opération a visé plus de 350 000 sites afin d'exploiter des vulnérabilités dans des extensions populaires, dans le but d'installer des « web shells » pour un accès persistant.

**Points clés :**
* **Infrastructure détournée :** L'attaquant a utilisé un pare-feu FreeBSD compromis pour héberger des scripts de scan, des payloads de type « web shell » et des serveurs de rappel.
* **Méthodologie :** Exploitation automatisée d'extensions WordPress vulnérables pour obtenir un accès distant, avec des techniques de contournement pour maintenir la persistance (copie des shells dans différents répertoires, modification de fichiers `.htaccess`).
* **Assistance par IA :** L'usage d'agents de codage open-source (OpenCode) et de frameworks offensifs autonomes (AOF) a été détecté, permettant une itération rapide et automatisée des scripts d'attaque.
* **Origine probable :** Des chemins de fichiers et des fuseaux horaires (UTC+03:30) pointent vers un acteur possiblement basé en Iran.

**Vulnérabilités exploitées (liste non exhaustive) :**
* **CVE-2026-5718** (Drag and Drop Multiple File Upload for Contact Form 7)
* **CVE-2026-15748** (Forminator)
* **CVE-2026-0740** (Ninja Forms)
* **CVE-2026-32475** (Elementor Pro)
* **CVE-2026-18351** (Drag and Drop File Upload for Elementor Forms)
* **CVE-2026-87902** (WordPress Core)
* *Note : De nombreuses extensions sans CVE ont également été ciblées (ex: File Manager, Bricksforge).*

**Recommandations :**
* **Mise à jour immédiate :** Appliquer les correctifs pour toutes les extensions WordPress et le noyau du CMS.
* **Nettoyage et surveillance :** Vérifier l'intégrité des répertoires `/wp-content/` et la présence de fichiers suspects (`.php` non autorisés, `.htaccess` modifiés).
* **Durcissement :** Restreindre l'exécution de scripts PHP dans les dossiers de téléchargement de médias.
* **Automatisation défensive :** Adopter des systèmes de défense automatisés capables de réagir plus rapidement que les agents offensifs, les attaques par IA pouvant compromettre des domaines en moins de trois heures.
* **Gestion de la surface d'attaque :** Surveiller les accès publics aux infrastructures réseau pour éviter qu'elles ne soient détournées en points de rebond par des tiers.

---
[Source](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html){:target="_blank"}
