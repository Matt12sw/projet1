# 07 — Limites techniques & points d'intervention humaine

> Principe (rappelé par le cahier des charges OSCAR lui-même) : **respecter les CGU** des
> plateformes. Ce qui exige une authentification forte, un CAPTCHA ou une validation humaine est
> **détecté et mis en pause**, jamais contourné. C'est ce qui rend le système fiable et durable.

## Sources : ce qui est automatisable légalement

| Plateforme | Automatisation | Approche retenue |
|-----------|----------------|------------------|
| **France Travail** | ✅ API officielle | HTTP OAuth2 (WF02) |
| **Adzuna** | ✅ API officielle | HTTP (WF02) |
| **Google for Jobs** | ✅ via SerpApi / JSearch | HTTP (WF02) |
| **JSearch (RapidAPI)** | ✅ agrège LinkedIn/Indeed **légalement** | HTTP (WF02) |
| **LinkedIn** | ❌ scraping/auto-login interdit (CGU) | JSearch pour les offres ; messagerie = manuel |
| **Indeed** | ❌ scraping interdit (CGU) | JSearch ; suivi via email |
| **Welcome to the Jungle** | ⚠️ pas d'API publique | flux RSS si dispo, sinon manuel |
| **Hellowork / Apec / JobTeaser** | ⚠️ pas d'API publique | veille manuelle / RSS ; import possible |
| **Sites carrière entreprises** | ⚠️ variable | au cas par cas ; beaucoup ont un ATS avec API |

> **Playwright / Selenium** : prévus **uniquement** là où aucune API n'existe **et** où les CGU
> l'autorisent (sites publics sans login). Dès qu'un login/CAPTCHA apparaît → bascule human-in-the-loop.
> Par défaut, ces sources sont **désactivées** (`config.sources.* = false` dans WF00).

## Points nécessitant une intervention humaine

1. **Lettre via Izia / MyEFREI** (WF06) — auth forte + CGU. Par défaut la lettre est générée par le
   LLM. Si `IZIA_AUTOMATION_ENABLED=true`, le workflow **s'arrête** (Wait + mail) et attend que Mattis
   colle la lettre Izia, puis reprend automatiquement.
2. **Candidature** (WF07) — désactivée par défaut (`AUTO_APPLY_ENABLED=false`). Cas général :
   le système prépare le dossier (CV + lettre) et **prévient Mattis** pour qu'il postule.
   **CAPTCHA / vérification humaine → pause** systématique.
3. **Relance** (WF10) — validation humaine avant envoi (Wait), pour garder le contrôle du ton.
4. **Messagerie LinkedIn/Indeed** — pas d'API de lecture fiable ; le suivi passe par la **boîte mail**
   (WF09) où arrivent la plupart des notifications.

## Ce que le système NE fait pas (volontairement)
- Il ne crée pas de faux comptes, ne résout pas de CAPTCHA, ne stocke pas de mots de passe de sites tiers.
- Il n'usurpe pas d'identité et n'envoie rien sans que le statut/dossier soit traçable en base.
