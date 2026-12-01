---
title: 'New Protopterus Windows Spyware Found Targeting Families of Azerbaijani Political Prisoners'
date: 2026-12-01
permalink: /posts/2026/12/01/new-protopterus-windows-spyware-found-targeting-families-of-azerbaijani-political-prisoners/
tags:
- veille-cyber
- hackernews
---
### Espionnage numérique : La campagne Protopterus contre la société civile azerbaïdjanaise

Une campagne de cyberespionnage utilisant un logiciel malveillant inédit baptisé **Protopterus** a été identifiée, ciblant les familles de dissidents politiques et des organisations de défense des droits humains en Azerbaïdjan. Cette opération, probablement liée au gouvernement azerbaïdjanais, s'inscrit dans un contexte de répression systématique des voix critiques.

**Points clés :**
*   **Vecteur d'attaque :** Hameçonnage ciblé (spear-phishing) via e-mail, WhatsApp et réseaux sociaux, utilisant des identités usurpées (ex: faux compte au nom d'une organisation humanitaire).
*   **Méthodologie :** Envoi d'archives compressées contenant un script Visual Basic, lequel télécharge une charge utile via PowerShell.
*   **Détournement :** Utilisation de sites web légitimes piratés (notamment celui de *CARE International Caucasus*) pour héberger et diffuser les fichiers malveillants.
*   **Persistance et furtivité :** Le malware utilise une clé de registre `RunOnce` pour persister, détecte la présence d'outils d'analyse (IDA Pro, Wireshark) pour s'autodétruire et s'efface automatiquement après 2,5 heures pour minimiser son empreinte médico-légale.
*   **Capacités :** Enregistrement de frappes clavier, captures d'écran, accès au presse-papier, enregistrement audio et exécution de commandes à distance via un serveur C2.

**Vulnérabilités :**
*   Le malware abuse du binaire Windows légitime `pcalua.exe` (lié à l'assistant de compatibilité des programmes) pour exécuter ses charges utiles, contournant ainsi certaines mesures de sécurité basées sur la signature des fichiers. Aucune CVE spécifique n'est exploitée ; l'attaque repose sur l'ingénierie sociale et l'exécution de scripts autorisés par le système.

**Recommandations :**
*   **Vigilance accrue sur les communications :** Faire preuve d'une méfiance systématique face aux sollicitations non sollicitées, même lorsqu'elles proviennent d'organisations connues ou de contacts se présentant sous une identité officielle.
*   **Analyse des liens et pièces jointes :** Ne jamais télécharger ou ouvrir d'archives (ZIP, RAR) provenant de sources non vérifiées. Préférer vérifier l'authenticité d'une opportunité de financement ou d'un contact via les canaux officiels des organisations concernées.
*   **Sécurité des terminaux :** Maintenir les systèmes à jour, limiter les privilèges d'exécution des scripts PowerShell et surveiller les modifications suspectes apportées aux clés de registre `RunOnce`.
*   **Outils de protection :** Utiliser des solutions EDR (Endpoint Detection and Response) capables d'identifier des comportements anormaux, comme le détournement de processus légitimes par des scripts.

---
[Source](https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html){:target="_blank"}
