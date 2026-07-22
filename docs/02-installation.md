# 02 — Installation & déploiement pas à pas

> Objectif : un n8n **self-hosted** (Docker) qui tourne 24/7, avec Postgres pour la persistance.

## Prérequis
- Docker + Docker Compose
- Un compte Google (Sheets + Drive) OU Microsoft 365 (Excel)
- Une clé API IA (OpenAI **ou** Anthropic)
- Les clés des sources d'offres (France Travail, Adzuna, RapidAPI) — toutes ont une offre gratuite

## Étape 1 — Lancer n8n + Postgres

`docker-compose.yml` minimal :

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: n8n
    volumes: [ "./pgdata:/var/lib/postgresql/data" ]
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    restart: always                     # <- redémarre tout seul
    ports: [ "5678:5678" ]
    env_file: [ .env ]
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_USER: n8n
      DB_POSTGRESDB_PASSWORD: ${POSTGRES_PASSWORD}
      EXECUTIONS_MODE: regular
      GENERIC_TIMEZONE: Europe/Paris
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}
    volumes: [ "./n8n-data:/home/node/.n8n" ]
    depends_on: [ postgres ]
```

```bash
cp .env.example .env      # puis remplir .env
docker compose up -d
# n8n → http://localhost:5678
```

## Étape 2 — Créer la base OSCAR

Dans Postgres, exécuter le schéma SQL de `data/excel-schema.md` (tables `offres`, `logs`).
La table de mémoire des agents est créée automatiquement par n8n au premier run.

## Étape 3 — Importer les workflows

Dans n8n : **Workflows → Import from File**, importer les 13 fichiers de `workflows/`
(commencer par **WF00**, **WF99**, puis les autres, enfin **WF01**).

## Étape 4 — Créer les Credentials
Voir `docs/03-credentials.md` (OpenAI, France Travail, Adzuna, RapidAPI, Google Sheets/Drive, Gmail/IMAP).

## Étape 5 — Définir les Variables n8n
**Settings → Variables** : coller le contenu de `data/variables.example.json` (dont les 5 prompts
depuis le dossier `prompts/`). Garder `IZIA_AUTOMATION_ENABLED=false` et `AUTO_APPLY_ENABLED=false`.

## Étape 6 — Préparer l'Excel / Sheet
Importer le fichier `OSCAR_...xlsx` dans Google Sheets, récupérer son **ID** (dans l'URL) →
`OSCAR_SHEET_ID`. Vérifier les 3 onglets : `Offres`, `Suivi candidatures`, `Statistiques`.

## Étape 7 — Initialiser le profil
Uploader le CV (PDF) sur Drive → `OSCAR_CV_FILE_ID`. Ouvrir **WF04**, cliquer **Execute Workflow**
une fois : le profil structuré est extrait et stocké.

## Étape 8 — Activer
Activer **WF01** (toggle *Active*). Les autres restent inactifs (ils sont appelés par WF01).
Vérifier une première exécution manuelle de WF01, puis laisser tourner.

## Étape 9 — Vérifier
- `Executions` : pas d'erreur rouge (sinon un mail WF99 est parti).
- Le Sheet se remplit, l'onglet `Statistiques` s'actualise.

## Ordre de démarrage rapide
```
WF00 → WF99 → (WF02…WF11) → WF04 (1×) → WF01 (Active)
```
