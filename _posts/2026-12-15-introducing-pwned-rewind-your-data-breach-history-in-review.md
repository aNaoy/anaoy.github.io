---
title: 'Introducing Pwned Rewind: Your Data Breach History in Review'
date: 2026-12-15
permalink: /posts/2026/12/15/introducing-pwned-rewind-your-data-breach-history-in-review/
tags:
- veille-cyber
- troyhunt
---
### Pwned Rewind : Visualisez votre historique de fuites de données

*Have I Been Pwned* (HIBP) a lancé une nouvelle fonctionnalité interactive appelée « Rewind », permettant aux utilisateurs de visualiser sous forme de chronologie leur historique personnel de fuites de données.

**Points clés :**
* **Fonctionnement client-side :** L'outil s'exécute entièrement dans le navigateur via une page statique (Cloudflare Pages), garantissant qu'aucune donnée personnelle (PII) n'est envoyée au serveur.
* **Confidentialité par conception :** La transmission des informations de brèches s'effectue via des identifiants hachés en base64 inclus dans l'URL. Aucune adresse e-mail n'est traitée par le service.
* **Filtrage de sécurité :** Les fuites classées comme « sensibles » sont automatiquement exclues de l'affichage, même si un utilisateur tente de manipuler manuellement l'URL.
* **Transparence :** Le code source du projet est disponible en open source sur GitHub.

**Vulnérabilités :**
* Aucune vulnérabilité n'est mentionnée dans l'article. Le service a été conçu pour minimiser la surface d'attaque en évitant le stockage côté serveur des données des utilisateurs.

**Recommandations :**
* **Partage prudent :** Bien que l'URL ne contienne pas d'adresse e-mail, elle révèle l'historique des services où vous avez été compromis. Évitez de partager votre lien « Rewind » publiquement si vous ne souhaitez pas divulguer l'étendue de vos fuites de données passées.
* **Vérification régulière :** Utilisez la plateforme HIBP pour surveiller les nouvelles compromissions liées à vos comptes et mettez à jour vos mots de passe en conséquence.

---
[Source](https://www.troyhunt.com/introducing-pwned-rewind-your-data-breach-history-in-review/){:target="_blank"}
