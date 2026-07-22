# 08 — Sécurité & gestion des secrets

## ⚠️ URGENT — Mots de passe à changer immédiatement

Des identifiants ont été transmis **en clair** (dans le message/mail contenant ce cahier des
charges) : mot de passe **Izia / MyEFREI** et mots de passe **LinkedIn**. Un secret envoyé en clair
par mail/chat doit être considéré comme **compromis**.

**À faire tout de suite :**
1. **Changer** le mot de passe MyEFREI/Izia et les mots de passe LinkedIn.
2. Activer la **double authentification (2FA)** sur LinkedIn et sur la messagerie EFREI.
3. Ne plus jamais transmettre un mot de passe en clair. Ces identifiants **ne sont pas** — et ne
   doivent pas être — stockés dans ce dépôt ni dans les workflows.

## Règles de gestion des secrets

| Type de secret | Où le mettre | Où NE JAMAIS le mettre |
|----------------|--------------|------------------------|
| Clés API (OpenAI, France Travail, Adzuna…) | `.env` + `$env` dans les nœuds | dans le JSON du workflow, dans le repo |
| Comptes OAuth (Google, Gmail) | **Credentials n8n** (chiffrés) | en clair où que ce soit |
| Mots de passe de sites (LinkedIn, Izia) | nulle part (human-in-the-loop) | dans un nœud d'auto-login |
| Clé de chiffrement n8n | `N8N_ENCRYPTION_KEY` (variable d'env, sauvegardée à part) | dans le repo |

## Mesures en place dans le projet
- **`.gitignore`** bloque `.env`, `*.xlsx`, `data/profile.json`, `*.key`, `*secret*`, etc.
- Les workflows référencent les secrets **par variable** (`{{ $env.X }}`), jamais par valeur.
- Les Credentials n8n sont **chiffrés au repos** via `N8N_ENCRYPTION_KEY` — sauvegarde cette clé
  séparément (sans elle, les credentials sont irrécupérables).
- Prompts et config versionnés ; **secrets exclus**.

## Durcissement recommandé
1. **Auth sur l'UI n8n** : `N8N_BASIC_AUTH_ACTIVE=true` (ou reverse-proxy + SSO).
2. **HTTPS** devant n8n (Caddy/Traefik/Nginx) si exposé hors localhost.
3. **App passwords / tokens révocables** plutôt que mots de passe principaux.
4. **Scopes OAuth minimaux** (Sheets: un fichier ; Drive: readonly ; Gmail: send/read).
5. **Sauvegardes** régulières de Postgres (offres + credentials chiffrés + `N8N_ENCRYPTION_KEY`).
6. Revue périodique des Credentials et rotation des clés API.
