# 06 — Gestion des erreurs, doublons & reprise après incident

## 1. Erreurs
Chaque workflow déclare `settings.errorWorkflow = "WF99 — Error Handler"`. Toute exception non gérée
déclenche **WF99**, qui :
- distingue un **blocage anti-bot** (HTTP 429 / 403 / « captcha ») d'une erreur classique ;
- blocage → **backoff** (nœud *Wait* 5 min, configurable) puis reprise → « attendre, changer de
  stratégie, reprendre » (contrainte OSCAR) ;
- autre erreur → **journalisation** en base (`logs`) + **alerte email** à Mattis.

Au niveau des nœuds HTTP : `retry` activé (`maxTries = 3-4`) avec back-off exponentiel implicite,
pour absorber les erreurs réseau transitoires.

## 2. Doublons (jamais deux fois la même offre)
- **Hash SHA1** sur `entreprise|intitulé|url` (WF02).
- Insertion `INSERT ... ON CONFLICT (hash) DO NOTHING`.
- Écriture Sheet en `appendOrUpdate` sur la clé `ID` → pas de ligne dupliquée.
- **Entreprise déjà contactée** / **offre expirée** filtrées en WF03 avant tout traitement IA.

## 3. Reprise après redémarrage de n8n
- `restart: always` sur le conteneur → n8n redémarre seul.
- Déclencheurs **CRON** (WF01) → le cycle repart automatiquement à la prochaine échéance.
- `saveExecutionProgress: true` + `saveDataSuccessExecution` → n8n conserve l'état ; les workflows
  sont **idempotents** (statuts en base) : relancer ne recrée pas de doublon, ça reprend là où c'en était.
- Les états intermédiaires (statut de chaque offre) sont en **Postgres**, pas en mémoire volatile.

## 4. Pauses longues (human-in-the-loop)
Les nœuds *Wait* (Izia, candidature manuelle, validation relance) utilisent le mode **webhook** :
l'exécution est **persistée** et reprend quand Mattis clique le lien de reprise — y compris après
un redémarrage. Voir `docs/07`.

## 5. Idempotence — règle d'or
Un workflow ne se fie jamais à « ce qu'il vient de faire » : il lit le **statut en base**, agit,
réécrit le statut. Rejouer une étape est donc sans danger.
