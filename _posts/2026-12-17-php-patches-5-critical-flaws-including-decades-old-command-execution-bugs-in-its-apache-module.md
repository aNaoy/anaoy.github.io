---
title: 'PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs in Its Apache Module'
date: 2026-12-17
permalink: /posts/2026/12/17/php-patches-5-critical-flaws-including-decades-old-command-execution-bugs-in-its-apache-module/
tags:
- veille-cyber
- hackernews
---
### Mise à jour de sécurité critique pour PHP : Correction de failles historiques

L'équipe de développement de PHP a publié des correctifs pour 15 vulnérabilités affectant toutes les versions supportées du langage. Parmi elles, cinq failles critiques ont été identifiées, dont certaines touchent le module Apache de PHP depuis plus de vingt ans.

#### Points clés
* **Versions corrigées :** 8.2.37, 8.3.38, 8.4.29, 8.5.14 et 8.6.1.
* **Impact spécifique :** Les vulnérabilités critiques concernent principalement des configurations spécifiques (notamment `mod_php`). PHP-FPM et PHP-CGI ne sont pas affectés par les failles liées à la gestion des requêtes Apache.
* **Vecteurs d'attaque :** Bien que critiques, ces failles nécessitent des configurations non standards ou des environnements spécifiques (ex: locales multioctets héritées comme GBK/Big5). Aucune exploitation active n'a été signalée à ce jour.

#### Vulnérabilités majeures (CVE)
* **CVE-2026-151070 (Score 9.3) :** Injection SQL via des encodages de caractères spécifiques (gb18030).
* **CVE-2026-150630 (Score 9.2) :** *Use-after-free* dans le module Apache, permettant une exécution de code arbitraire via des includes côté serveur.
* **CVE-2026-151113 (Score 9.2) :** *Use-after-free* permettant un déni de service (DoS) ou l'exécution de code arbitraire via des requêtes malformées.
* **CVE-2026-150691 (Score 9.2) :** Corruption mémoire lors de la compilation OPcache.
* **CVE-2026-128988 (Score 9.2) :** Injection de commandes OS via des fonctions d'échappement (`escapeshellcmd`, `mail()`) exploitant des locales héritées.

#### Recommandations
1. **Priorité absolue :** Mettre à jour vers les versions PHP corrigées citées ci-dessus.
2. **Atténuation immédiate (si la mise à jour est impossible) :**
    * Configurer Apache pour renvoyer des pages d'erreur statiques (`ErrorDocument 400 default`) plutôt que des pages générées par PHP.
    * Désactiver `virtual()` et les *Server Side Includes*.
    * Forcer l'utilisation des locales `C` ou `UTF-8` au niveau du système et de PHP.
    * Migrer les connexions MySQL vers `utf8mb4` ou utiliser des requêtes préparées côté serveur.
    * Désactiver le JIT (*Just-In-Time compilation*).
3. **Migration :** Les utilisateurs de PHP 8.2 doivent prévoir une migration rapide, car le support de sécurité de cette branche prend fin le 31 décembre.

---
[Source](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html){:target="_blank"}
