---
title: 'Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)'
date: 2026-12-09
permalink: /posts/2026/12/09/microsoft-patch-tuesday-december-2026-tue-dec-8th/
tags:
- veille-cyber
- sans-isc
---
### Analyse du Microsoft Patch Tuesday : Décembre 2026

La mise à jour de sécurité de décembre 2026 de Microsoft corrige 1 329 vulnérabilités, dont 107 sont classées comme critiques. Le volume massif de ces correctifs confirme une tendance récente dépassant régulièrement les 1 000 vulnérabilités par mois.

**Points clés et vulnérabilités exploitées :**

*   **CVE-2026-145705 (iis2bleed) :** Vulnérabilité critique affectant IIS, permettant d'extraire des secrets tels que `web.config`.
*   **CVE-2026-145693 :** Vulnérabilité XSS dans Outlook Web Access (OWA), déjà exploitée activement. Nécessite une interaction utilisateur.
*   **CVE-2026-139934 :** Vulnérabilité d'élévation de privilèges dans Azure API Management, déjà exploitée. Bien que corrigée en novembre, une rotation des clés est impérative.
*   **Hyper-V :** Une trentaine de vulnérabilités, dont plusieurs critiques, ont été corrigées.
*   **Exchange Server :** Plusieurs vulnérabilités critiques d'exécution de code à distance (RCE) ont été colmatées, en plus d'une vulnérabilité de spoofing activement exploitée.
*   **Office :** Un nombre important de failles, de sévérité "importante" à "critique", affecte la suite logicielle.

**Recommandations :**

*   **Priorité absolue :** Appliquer en priorité le correctif pour **CVE-2026-145705** (iis2bleed).
*   **Azure :** Procéder sans délai à la rotation des clés pour les services Azure affectés par la **CVE-2026-139934**.
*   **Stratégie de déploiement :** Compte tenu du volume exceptionnel de correctifs, l'auteur recommande de se concentrer sur l'exécution immédiate des mises à jour plutôt que de s'attarder sur une analyse individuelle détaillée de chaque CVE.
*   **Outlook Web Access :** Appliquer les solutions de contournement (workarounds) fournies par l'avis de sécurité Microsoft pour la **CVE-2026-145693** en attendant le déploiement complet des correctifs.

---
[Source](https://isc.sans.edu/diary/rss/33588){:target="_blank"}
