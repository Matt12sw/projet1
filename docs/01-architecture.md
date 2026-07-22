# 01 — Architecture du système OSCAR

## Vue d'ensemble

Système **multi-agents n8n** entièrement modulaire, découpé en **13 sous-workflows** reliés par
le nœud *Execute Workflow*. Il tourne **24 h/24** (déclencheurs CRON) et **reprend seul** après un
redémarrage de n8n (`saveExecutionProgress` + triggers persistants).

```
                         ┌──────────────────────────────────────────────┐
                         │            WF01 — ORCHESTRATEUR               │
                         │  CRON horaire            CRON 2×/jour         │
                         └───────┬───────────────────────┬──────────────┘
      ┌──────────────────────────┘                       └───────────────┐
      ▼                                                                   ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐          ┌───────────────┐
│ WF02 Recherche│→ │WF03 Qualif.   │→ │WF05 Scoring   │→ ...      │WF09 Mail&Suivi│
└───────────────┘  └───────────────┘  └───────────────┘          └──────┬────────┘
      │ APIs légales      │ filtres        │ IA + mémoire                │
      ▼                   ▼                ▼                             ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐          ┌───────────────┐
│WF06 Lettre    │→ │WF07 Candidat. │→ │WF08 Excel     │          │WF10 Relance   │
└───────────────┘  └───────────────┘  └──────┬────────┘          └───────────────┘
                                             ▼
                                     ┌───────────────┐    ┌───────────────┐
                                     │WF11 Dashboard │    │WF04 Analyse CV│ (1×)
                                     └───────────────┘    └───────────────┘

     WF00 — Config & Variables  (appelé par tous)      WF99 — Error Handler (global)

               Postgres (source de vérité + mémoire agents)  ⇄  Google Sheets (miroir Excel)
```

## Les 13 workflows / agents

| Fichier | Agent | Rôle | Mémoire |
|---------|-------|------|---------|
| `WF00_config_variables.json` | — | **Source unique** de toutes les variables métier | — |
| `WF01_orchestrateur.json` | — | Chef d'orchestre, 2 boucles CRON | — |
| `WF02_agent_recherche.json` | Recherche | Interroge les APIs (France Travail, Adzuna, JSearch, Google Jobs) | — |
| `WF03_agent_qualification.json` | Qualification | Filtre alternance/IDF, retire expirées & doublons | — |
| `WF04_agent_analyse_cv.json` | Analyse CV | Extrait le profil structuré (1×) | `oscar-agent-cv` |
| `WF05_agent_scoring.json` | Analyse Offre | Extrait techs + **score /100** + explication | `oscar-score-{hash}` |
| `WF06_agent_lettre.json` | Lettre | Génère la lettre de motivation | `oscar-lettre-{hash}` |
| `WF07_agent_candidature.json` | Candidature | Prépare/soumet (optionnel) la candidature | — |
| `WF08_agent_excel.json` | Excel | Miroir Google Sheets (3 onglets) | — |
| `WF09_agent_mail_suivi.json` | Mail & Suivi | Classe les réponses, met à jour les statuts | `oscar-agent-suivi` |
| `WF10_agent_relance.json` | Relance | Rédige/envoie les relances | `oscar-relance-{hash}` |
| `WF11_agent_dashboard.json` | Dashboard | Calcule les indicateurs | — |
| `WF99_error_handler.json` | — | Gestion d'erreurs + backoff + alertes | — |

## Principes d'architecture (contraintes OSCAR)

- **Modulaire** : 1 responsabilité = 1 sous-workflow, appelé via *Execute Workflow*.
- **Variables centralisées** : tout est dans **WF00**. Aucune valeur en dur ailleurs.
- **Chaque nœud commenté** : champ `notes` + Sticky Notes de doc dans chaque workflow.
- **Mémoire par agent** : nœud *Postgres Chat Memory* avec une `sessionKey` propre (isolation).
- **Anti-doublon** : hash SHA1 + `ON CONFLICT DO NOTHING` en base.
- **APIs d'abord** : voir `docs/07` — Playwright/Selenium seulement en dernier recours et **jamais**
  pour contourner une auth/CAPTCHA (human-in-the-loop à la place).
- **Résilience** : `errorWorkflow` global + backoff + reprise automatique.
