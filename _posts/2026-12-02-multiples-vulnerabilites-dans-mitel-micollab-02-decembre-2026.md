---
title: 'Multiples vulnérabilités dans Mitel MiCollab (02 décembre 2026)'
date: 2026-12-02
permalink: /posts/2026/12/02/multiples-vulnerabilites-dans-mitel-micollab-02-decembre-2026/
tags:
- veille-cyber
- certfr
---
### Vulnérabilités critiques dans Mitel MiCollab

Le composant *Audio, Web and Video Conferencing* de Mitel MiCollab est exposé à cinq vulnérabilités critiques permettant à des attaquants non authentifiés de compromettre totalement le système. Le CERT-FR a confirmé que ces failles sont activement exploitées.

**Points clés et vulnérabilités :**
* **CVE-2026-133275 :** Téléversement arbitraire de fichiers.
* **CVE-2026-133303 :** Injection XML entraînant une perte de confidentialité, d'intégrité et un déni de service.
* **CVE-2026-133311 :** Contournement de la politique de sécurité (atteinte à la confidentialité).
* **CVE-2026-133323 :** Exécution de code arbitraire à distance (RCE).
* **CVE-2026-133324 :** Contournement de l'authentification.

**Recommandations :**
* **Correction :** Appliquer les correctifs officiels fournis par Mitel via la base de connaissance KB000129195 (accès à obtenir auprès de votre partenaire agréé).
* **Contournement :** Restreindre immédiatement l'accès au composant *Audio, Web and Video Conferencing*.
* **Investigation :** Rechercher sur les systèmes les indicateurs de compromission listés (adresses IP : `204.76.203.204`, fichiers suspects dans `/var/lib/.cache/` ou `C:\Windows\Temp\`, et hachages de fichiers malveillants associés).

---
[Source](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-018/){:target="_blank"}
