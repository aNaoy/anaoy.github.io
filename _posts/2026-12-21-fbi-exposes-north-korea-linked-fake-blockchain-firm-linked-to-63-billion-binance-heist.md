---
title: 'FBI Exposes North Korea-Linked Fake Blockchain Firm Linked to $6.3 Billion Binance Heist'
date: 2026-12-21
permalink: /posts/2026/12/21/fbi-exposes-north-korea-linked-fake-blockchain-firm-linked-to-63-billion-binance-heist/
tags:
- veille-cyber
- hackernews
---
### Menaces persistantes liées à la Corée du Nord contre le secteur Web3

Des groupes de cybercriminels affiliés à la Corée du Nord, notamment **TraderTraitor** et **Contagious Interview**, intensifient leurs campagnes d'ingénierie sociale ciblant les développeurs DevOps et le secteur des cryptomonnaies.

#### Points clés
*   **Stratégie de fausse entreprise :** Des acteurs comme TraderTraitor ont créé de fausses sociétés (ex: CITA Lab) pour attirer des développeurs via des offres d'emploi frauduleuses sur LinkedIn, X et divers portails spécialisés.
*   **Infiltration technique :** Le processus de recrutement inclut un test technique demandant de cloner un dépôt Git malveillant. L'exécution locale de ce code permet l'exfiltration de données, l'élévation de privilèges et le vol d'actifs cryptographiques (dont le vol massif de 6,3 milliards $ chez Binance en octobre 2026).
*   **Tactique « Git Clean Filter » :** La campagne *Contagious Interview* exploite une vulnérabilité dans la configuration `.git/config` pour exécuter des scripts malveillants lors de commandes Git basiques (`git status`, `git diff`), même sans lancer de build.
*   **Diversification des charges utiles :** Les attaquants déploient des outils sophistiqués tels que le cheval de Troie **OtterCandy**, le RAT **Overlord** et des voleurs d'informations (« infostealers ») capables de siphonner portefeuilles, identifiants et données de communication (Telegram, Discord).
*   **Canaux C2 innovants :** Utilisation de la blockchain (Polygon, Solana) comme canal de communication pour les serveurs de commande et contrôle (C2), une technique rendant la détection réseau plus complexe.

#### Vulnérabilités exploitées
*   **Abus de fonctionnalités Git :** Utilisation détournée des filtres « clean » dans la configuration Git pour l'exécution arbitraire de code.
*   **ClickFix :** Kits de « crimeware » trompant les utilisateurs avec de fausses invites de vérification Cloudflare pour forcer la copie de commandes malveillantes dans le terminal.
*   **Logiciels légitimes détournés :** Utilisation de binaires légitimes (ex: `notepad++.exe`) pour charger des DLL malveillantes et assurer la persistance via des tâches planifiées.

#### Recommandations
*   **Vigilance accrue sur les tests techniques :** Ne jamais cloner ni exécuter de dépôts provenant de sources non vérifiées lors de processus de recrutement, même si l'entreprise semble légitime.
*   **Audit de configuration Git :** Vérifier régulièrement les configurations locales et globales (`git config --list`) pour détecter toute entrée inhabituelle dans les filtres (`filter.*.clean`).
*   **Sécurisation du terminal :** Sensibiliser les développeurs au danger du copier-coller de commandes dans le terminal (attaque ClickFix) et privilégier des environnements isolés (VM/Conteneurs) pour les tests techniques.
*   **Surveillance des communications :** Être méfiant face aux recruteurs utilisant des plateformes peu conventionnelles ou des domaines très proches de sociétés réelles. Vérifier systématiquement l'existence légale et l'historique de l'employeur.

---
[Source](https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html){:target="_blank"}
