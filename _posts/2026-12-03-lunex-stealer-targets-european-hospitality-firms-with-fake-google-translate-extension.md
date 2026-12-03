---
title: 'Lunex Stealer Targets European Hospitality Firms With Fake Google Translate Extension'
date: 2026-12-03
permalink: /posts/2026/12/03/lunex-stealer-targets-european-hospitality-firms-with-fake-google-translate-extension/
tags:
- veille-cyber
- hackernews
---
### Menace Lunex Stealer : Campagne visant le secteur hôtelier européen

Le logiciel malveillant « Lunex Stealer » (ou Psychedelic Stealer) s'est perfectionné en abandonnant les installateurs MSI au profit de fichiers JavaScript hautement obfusqués pour infecter les entreprises hôtelières en Europe. Ce malware, proposé sous forme de service (MaaS), utilise des techniques sophistiquées pour voler des données sensibles et prendre le contrôle des navigateurs des victimes.

**Points clés :**
*   **Chaîne d'infection complexe :** Un fichier JScript de 22 Mo décode un stager PowerShell, qui déploie un chargeur (*loader*) et une DLL chiffrée.
*   **Technique BYOVD :** Le *loader* utilise des pilotes vulnérables (Bring Your Own Vulnerable Driver) pour contourner l'UAC (User Account Control) de Windows et désactiver les solutions de sécurité.
*   **Extension malveillante :** Le malware installe une fausse extension « Google Translate » capable de supprimer les politiques de sécurité (CSP) et d'exécuter des commandes à distance via un hôte de messagerie native.
*   **Infrastructure C2 persistante :** Lunex utilise la technique « EtherHiding », récupérant l'adresse de son serveur de commande et contrôle (C2) depuis un contrat intelligent Ethereum, rendant le blocage de domaines inefficace.

**Vulnérabilités :**
*   L'article n'identifie pas de CVE spécifique, mais met en évidence l'exploitation de **pilotes vulnérables (BYOVD)** pour neutraliser les protections système et l'abus de la configuration de messagerie native des navigateurs.

**Recommandations :**
*   **Surveillance comportementale :** Privilégier la détection des comportements anormaux (scripts lançant PowerShell, exécution de fichiers éphémères dans `%LOCALAPPDATA%`, installation d'extensions suspectes avec hôtes de messagerie native) plutôt que l'analyse statique des fichiers.
*   **Blocage des vecteurs :** Restreindre l'exécution de scripts PowerShell non autorisés et surveiller les communications réseau inhabituelles.
*   **Politiques de sécurité :** Appliquer des politiques strictes de contrôle des applications et d'installation des extensions de navigateur dans les environnements professionnels.
*   **Protection des données :** Étant donné le ciblage du secteur hôtelier, renforcer la protection des bases de données clients et mettre en place une surveillance accrue contre les campagnes de spear-phishing.

---
[Source](https://thehackernews.com/2026/12/lunex-stealer-targets-european.html){:target="_blank"}
