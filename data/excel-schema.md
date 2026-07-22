# Modèle de données — Excel / Google Sheets & base Postgres

Le classeur OSCAR comporte **3 onglets**, conservés à l'identique par l'agent Excel (WF08) et
l'agent Dashboard (WF11). La **source de vérité** est la base Postgres ; le classeur en est le
miroir lisible et partageable.

---

## Onglet 1 — `Offres`

Colonnes présentes dans le fichier fourni (18) **+** colonnes enrichies demandées par OSCAR.
La clé d'unicité est **`ID`** (ex. `OFF001`).

| # | Colonne | Source | Rempli par |
|---|---------|--------|-----------|
| 1 | ID (unique) | hash → OFFxxx | WF02 |
| 2 | Entreprise | offre | WF02 |
| 3 | Intitulé | offre | WF02 |
| 4 | Métier | déduit | WF05 |
| 5 | Description | offre | WF02 |
| 6 | Localisation | offre | WF02 |
| 7 | Département | déduit localisation | WF03 |
| 8 | Région | déduit | WF03 |
| 9 | Pays | déduit | WF03 |
| 10 | Niveau demandé | IA | WF05 |
| 11 | Diplôme demandé | IA | WF05 |
| 12 | Expérience demandée | IA | WF05 |
| 13 | Contrat | offre | WF02 |
| 14 | Durée | offre/IA | WF05 |
| 15 | Date de publication | offre | WF02 |
| 16 | Date limite | offre | WF02 |
| 17 | Salaire | offre | WF02 |
| 18 | Télétravail | IA | WF05 |
| 19 | Technologies demandées | IA | WF05 |
| 20 | Frameworks | IA | WF05 |
| 21 | Langages | IA | WF05 |
| 22 | Outils | IA | WF05 |
| 23 | Cloud | IA | WF05 |
| 24 | Bases de données | IA | WF05 |
| 25 | Soft Skills | IA | WF05 |
| 26 | Plateforme d'origine | source | WF02 |
| 27 | Nom du recruteur | offre/mail | WF02/WF09 |
| 28 | URL officielle | offre | WF02 |
| 29 | URL de candidature | offre | WF02 |
| 30 | Statut | machine à états | tous |
| 31 | Horodatage MAJ | système | tous |

> Le fichier original ne contient que les colonnes 1‑3,5‑6,10,13‑15,17‑19(fusionnées),20‑22,26,28,30.
> Les colonnes 4,7‑9,11‑12,16,18,23‑25,27,29,31 sont **ajoutées** pour couvrir le cahier des charges OSCAR.

## Onglet 2 — `Suivi candidatures` (clé `ID`)

`ID · Entreprise · Poste · Date de candidature · Plateforme · Lien · CV envoyé ·
Lettre de motivation · Candidature personnalisée · Statut · Date de réponse ·
Délai de réponse (j) · Recruteur · Email · Téléphone · Commentaires · Actions à effectuer`

## Onglet 3 — `Statistiques` (clé `Indicateur`)

Alimenté par WF11 : offres trouvées, offres compatibles, candidatures envoyées, taux de réponse,
taux d'entretien, taux de refus, entreprises contactées, top plateformes, top technologies, historique.

---

## Machine à états du `Statut`

```
Offre trouvée → À analyser → Compatible ────────→ Lettre générée → En attente de candidature
                           └→ Incompatible (fin)                          │
                                                                          ▼
                                                                 Candidature envoyée
                                                                          │
        ┌───────────────┬───────────────┬───────────────┬────────────────┤
        ▼               ▼               ▼               ▼                ▼
  Test technique   Entretien RH   Entretien tech.    Refus       Refus sans réponse
        └───────────────┴───────────────┴───────► Refus après entretien
                                        └──────────► Accepté → Alternance obtenue  ✅ (arrêt du workflow)
```

Chaque transition est **horodatée** (colonne 31 / `date_reponse` / `date_candidature`).

---

## Schéma Postgres (source de vérité)

```sql
CREATE TABLE offres (
  id            TEXT PRIMARY KEY,          -- OFFxxx
  hash          TEXT UNIQUE NOT NULL,      -- anti-doublon (sha1 entreprise|intitulé|url)
  entreprise    TEXT, intitule TEXT, metier TEXT, description TEXT,
  localisation  TEXT, departement TEXT, region TEXT, pays TEXT,
  niveau_demande TEXT, diplome_demande TEXT, experience_demandee TEXT,
  contrat TEXT, duree TEXT,
  date_publication TEXT, date_limite TEXT, salaire TEXT, teletravail TEXT,
  technologies JSONB, frameworks JSONB, langages JSONB, outils JSONB,
  cloud JSONB, bases_de_donnees JSONB, soft_skills JSONB,
  plateforme TEXT, recruteur TEXT, email TEXT,
  url_officielle TEXT, url_candidature TEXT,
  score INT, explication TEXT,
  competences_fortes JSONB, competences_manquantes JSONB,
  lettre TEXT,
  statut TEXT DEFAULT 'Offre trouvée',
  date_candidature TIMESTAMPTZ, date_reponse TIMESTAMPTZ, derniere_relance TIMESTAMPTZ,
  cree_le TIMESTAMPTZ DEFAULT now(),
  horodatage TIMESTAMPTZ DEFAULT now()
);
-- Anti-doublon à l'insertion :
-- INSERT ... ON CONFLICT (hash) DO NOTHING;

CREATE TABLE logs (
  id BIGSERIAL PRIMARY KEY, wf TEXT, node TEXT, message TEXT, time TIMESTAMPTZ DEFAULT now()
);

-- Mémoire des agents IA (créée automatiquement par le nœud Postgres Chat Memory)
-- table: n8n_chat_histories (session_id, message, ...)
```

> **Pourquoi Postgres + Sheets ?** Le fonctionnement 24/7, la déduplication fiable et la reprise
> après incident exigent une vraie base. Le Google Sheets/Excel reste le livrable **lisible**.
> Si tu ne veux **que** l'Excel, remplace les webhooks `oscar-*` par des nœuds Google Sheets
> « lookup / appendOrUpdate » — c'est plus lent et moins robuste pour la dédup à grande échelle.
