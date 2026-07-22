# 04 — Modèle de données

Le détail complet (colonnes des 3 onglets, machine à états du statut, schéma SQL Postgres) est dans :

➡️ **[`../data/excel-schema.md`](../data/excel-schema.md)**

Résumé :

- **Onglet `Offres`** — 31 colonnes (les 18 du fichier fourni + 13 ajoutées pour couvrir OSCAR),
  clé `ID` (`OFFxxx`).
- **Onglet `Suivi candidatures`** — 17 colonnes, clé `ID`.
- **Onglet `Statistiques`** — tableau de bord, clé `Indicateur`.
- **Postgres** = source de vérité (dédup par `hash`, mémoire des agents, logs).
- **Google Sheets / Excel** = miroir lisible, mis à jour en `appendOrUpdate` (jamais de doublon de ligne).
- Chaque écriture est **horodatée**.

Fichiers d'exemple :
- [`../data/profile.example.json`](../data/profile.example.json) — profil extrait du CV (sortie de WF04).
- [`../data/variables.example.json`](../data/variables.example.json) — variables non secrètes.
