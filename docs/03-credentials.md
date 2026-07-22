# 03 — Credentials nécessaires

> **Aucun mot de passe n'est stocké dans les workflows.** Tout passe par les **Credentials n8n**
> (chiffrés avec `N8N_ENCRYPTION_KEY`) et les variables d'environnement `$env`.
> Voir `docs/08-securite.md`.

| Credential n8n | Type | Utilisé par | Comment l'obtenir |
|----------------|------|-------------|-------------------|
| **OpenAI OSCAR** | OpenAI API | WF04, WF05, WF06, WF09, WF10 | platform.openai.com → clé API. (ou Anthropic) |
| **France Travail** | via `$env` (OAuth2 dans le nœud HTTP) | WF02 | francetravail.io → créer une appli → `client_id`/`client_secret` |
| **Adzuna** | via `$env` | WF02 | developer.adzuna.com → `app_id`/`app_key` |
| **RapidAPI (JSearch)** | via `$env` | WF02 | rapidapi.com → s'abonner à JSearch → `X-RapidAPI-Key` |
| **SerpApi** (option) | via `$env` | WF02 | serpapi.com → clé (Google Jobs) |
| **Google Sheets OSCAR** | Google Sheets OAuth2 | WF08, WF11 | Google Cloud → OAuth client → connecter dans n8n |
| **Google Drive OSCAR** | Google Drive OAuth2 | WF04 | idem, scope Drive readonly |
| **Gmail OSCAR** | Gmail OAuth2 | WF07, WF10, WF99 | Google Cloud → OAuth Gmail send |
| **Email OSCAR (IMAP)** | IMAP | WF09 | serveur IMAP de la boîte mail (app password recommandé) |

## Cas particuliers (identifiants sensibles fournis)

- **LinkedIn / Indeed / Izia (MyEFREI)** : leurs identifiants **ne doivent PAS** être mis dans un
  nœud d'auto-login. Ces plateformes interdisent l'automatisation de connexion (CGU + auth forte +
  CAPTCHA). Le système les traite en **human-in-the-loop** (voir `docs/07`). Si un jour une **API
  officielle** est disponible (ex. LinkedIn Marketing API), créer un Credential OAuth dédié.

## Bonne pratique
1. Un Credential = un service. Nom explicite (« … OSCAR »).
2. Activer `N8N_BASIC_AUTH` (ou SSO/reverse-proxy) sur l'UI n8n.
3. Utiliser des **app passwords** / tokens révocables, jamais le mot de passe principal.
4. Restreindre les scopes OAuth au minimum (Sheets: fichier ; Drive: readonly ; Gmail: send/read).
