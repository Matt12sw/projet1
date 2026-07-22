# OSCAR — Assistant IA de recherche d'alternance (n8n)

Système **n8n multi-agents**, autonome et modulaire, qui recherche des offres d'alternance
correspondant au profil de **Mattis DAQUIN** (Développeur Full-Stack, EFREI Paris, alternance
12 mois dès septembre 2026, Île-de-France), les analyse, prépare les candidatures, assure le suivi
des réponses et alimente un tableau de bord — **24 h/24**, avec reprise automatique après incident.

> Conçu selon la méthode **OSCAR** et le principe **« automatiser ce qui est légal, mettre en pause
> ce qui exige une auth/CAPTCHA/validation humaine »** (respect des CGU des plateformes).

## 🔐 À lire en premier
Des mots de passe ont été transmis en clair → **change-les immédiatement** et active la 2FA.
Détails et règles de sécurité : **[`docs/08-securite.md`](docs/08-securite.md)**.

## 📦 Contenu du dépôt

```
workflows/   13 workflows n8n importables (JSON)
prompts/     prompts de chaque agent IA (versionnés)
data/        modèle de données (Excel/Postgres), profil & variables d'exemple
docs/        architecture, installation, credentials, erreurs, limites, sécurité
.env.example variables d'environnement (secrets) — à copier en .env
```

## 🧩 Les 13 workflows

| # | Fichier | Rôle |
|---|---------|------|
| 00 | `WF00_config_variables.json` | Variables centralisées (source unique) |
| 01 | `WF01_orchestrateur.json` | Chef d'orchestre (2 boucles CRON) |
| 02 | `WF02_agent_recherche.json` | Recherche d'offres (APIs légales) |
| 03 | `WF03_agent_qualification.json` | Filtres, anti-doublon, anti-expiré |
| 04 | `WF04_agent_analyse_cv.json` | Extraction du profil depuis le CV |
| 05 | `WF05_agent_scoring.json` | Analyse d'offre + score /100 |
| 06 | `WF06_agent_lettre.json` | Lettre de motivation |
| 07 | `WF07_agent_candidature.json` | Candidature (optionnelle, human-in-the-loop) |
| 08 | `WF08_agent_excel.json` | Miroir Google Sheets / Excel |
| 09 | `WF09_agent_mail_suivi.json` | Suivi des réponses (mail) |
| 10 | `WF10_agent_relance.json` | Relances |
| 11 | `WF11_agent_dashboard.json` | Tableau de bord |
| 99 | `WF99_error_handler.json` | Erreurs, backoff, alertes |

## 🚀 Démarrage rapide
1. `cp .env.example .env` puis remplir (**[`docs/03-credentials.md`](docs/03-credentials.md)**).
2. `docker compose up -d` (voir **[`docs/02-installation.md`](docs/02-installation.md)**).
3. Créer la base Postgres (**[`data/excel-schema.md`](data/excel-schema.md)**).
4. Importer les 13 workflows, créer les Credentials, coller les Variables/prompts.
5. Lancer **WF04** une fois (analyse CV), puis **activer WF01**.

## 📚 Documentation
- [01 — Architecture](docs/01-architecture.md)
- [02 — Installation pas à pas](docs/02-installation.md)
- [03 — Credentials](docs/03-credentials.md)
- [04 — Modèle de données](docs/04-data-model.md)
- [05 — Agents IA & prompts](docs/05-ai-agents-prompts.md)
- [06 — Erreurs, doublons & reprise](docs/06-error-handling-recovery.md)
- [07 — Limites & intervention humaine](docs/07-limitations-human-in-the-loop.md)
- [08 — Sécurité](docs/08-securite.md)

## ⚖️ Cadre & limites
Le système privilégie les **APIs officielles** (France Travail, Adzuna) et les **agrégateurs
autorisés** (JSearch/RapidAPI, SerpApi pour Google Jobs). Le scraping direct et l'auto-login de
LinkedIn, Indeed, Izia, etc. **ne sont pas** effectués (CGU + auth forte + CAPTCHA) : ces étapes
passent par une **intervention humaine** encadrée. Voir [`docs/07`](docs/07-limitations-human-in-the-loop.md).

Ce dépôt fournit une **base professionnelle prête à importer** : selon ton fournisseur IA, tes clés
d'API et ta boîte mail, quelques ajustements de configuration restent à faire (tout est centralisé
dans WF00 et `.env`).
