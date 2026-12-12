---
title: 'NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access'
date: 2026-12-12
permalink: /posts/2026/12/12/nemesiis-hackers-use-artex-ai-to-hunt-for-aspnet-keys-that-could-preserve-post-patch-access/
tags:
- veille-cyber
- hackernews
---
### Exploitation massive de la vulnérabilité NemesIIS via le framework ARTEX AI

Des attaquants exploitent activement la faille critique **NemesIIS** pour compromettre des serveurs IIS utilisant le framework ASP.NET classique. Les assaillants déploient le framework d'IA offensive **ARTEX** pour automatiser la recherche de secrets (clés machine, identifiants de bases de données, jetons) et maintenir une persistance sur les systèmes, même après l'application des correctifs de sécurité.

**Points clés :**
* **Automatisation :** ARTEX utilise des agents autonomes pour explorer les fichiers de configuration, effectuer des requêtes de base de données et tenter une élévation de privilèges (ex: utilisation des outils GodPotato ou PrintSpoofer).
* **Persistance :** Le simple déploiement du correctif ne suffit pas si les clés de chiffrement (machine keys) ont été dérobées. Les attaquants peuvent les utiliser pour forger des jetons d'authentification et reprendre l'accès.
* **Cible :** Les versions classiques d'ASP.NET sont touchées. ASP.NET Core et .NET 5+ ne sont pas concernés.

**Vulnérabilités :**
* **CVE-2026-142748 (NemesIIS) :** Permet à un attaquant non authentifié d'exécuter du code à distance avec les permissions de l'application web via une simple requête.
* **CVE-2026-105519 :** Faille IIS critique permettant de contourner les restrictions d'accès et, dans certains cas, d'exécuter du code.

**Recommandations :**
1. **Appliquer les correctifs :** Installer impérativement la mise à jour .NET Framework pour CVE-2026-142748 et la mise à jour IIS pour CVE-2026-105519.
2. **Redémarrer :** Un redémarrage du serveur est nécessaire pour finaliser la sécurisation.
3. **Réinitialiser les secrets :** En cas de suspicion de compromission, générer de nouvelles **clés machine** (machine keys) sur l'ensemble de la ferme de serveurs et invalider les identifiants/jetons exposés dans les fichiers de configuration.
4. **Audit post-incident :** Rechercher des comptes administrateurs locaux suspects, des tâches planifiées inconnues et la présence de web shells (ex: `sh.aspx`).
5. **Protection temporaire :** Pour les systèmes ne pouvant être mis à jour, restreindre l'accès réseau et désactiver la gestion des chemins hérités (legacy path handling). En cas d'impossibilité de patching, mettre les sites hors ligne.

---
[Source](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html){:target="_blank"}
