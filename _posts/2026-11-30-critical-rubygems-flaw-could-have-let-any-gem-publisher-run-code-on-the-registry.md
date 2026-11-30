---
title: 'Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry'
date: 2026-11-30
permalink: /posts/2026/11/30/critical-rubygems-flaw-could-have-let-any-gem-publisher-run-code-on-the-registry/
tags:
- veille-cyber
- hackernews
---
### Vulnérabilité critique dans le registre RubyGems corrigée

Une faille critique sur RubyGems.org permettait à tout utilisateur possédant une clé API de publication d'injecter des expressions régulières malveillantes dans les métadonnées de gemmes. En exploitant une corruption mémoire dans le moteur de rendu YAML (Psych), cette vulnérabilité pouvait mener à une exécution de code à distance (RCE) sur le serveur.

**Points clés :**
*   **Nature de la faille :** Le validateur de métadonnées ignorait le tag `!ruby/regexp`, permettant à des expressions arbitraires d'être compilées.
*   **Impact :** Risque de RCE, de déni de service (plantage du worker) ou d'épuisement mémoire.
*   **Portée :** Aucune preuve d'exploitation active n'a été constatée sur la période examinée, bien que les logs limités ne permettent pas de certifier l'absence d'attaques passées.
*   **Référence :** GHSA-7h7w-m82c-x2xg (Score CVSS 9.0).

**Recommandations :**
*   **Utilisateurs de gemmes :** Aucune action requise, le registre hébergé a été corrigé.
*   **Auto-hébergeurs (RubyGems.org software) :** Mettre à jour vers une version intégrant le correctif (validation stricte des métadonnées et utilisation d'un loader YAML restreint).
*   **Développeurs Ruby :** Appliquer les correctifs de sécurité du langage (Ruby 4.0.10, 3.4.13 ou 3.3.14) pour remédier aux vulnérabilités sous-jacentes du moteur d'expressions régulières.

---
[Source](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html){:target="_blank"}
