# 05 — Agents IA & prompts

Chaque agent IA est un nœud **AI Agent** (LangChain) relié à :
- un **modèle** (`lmChatOpenAi`, piloté par `LLM_MODEL`) ;
- une **mémoire** propre (`memoryPostgresChat`, `sessionKey` unique) → mémoire isolée et persistante ;
- (souvent) un **output parser structuré** → sortie JSON fiable.

| Agent | Workflow | Prompt (fichier) | Variable n8n | Mémoire (sessionKey) | Sortie |
|-------|----------|------------------|--------------|----------------------|--------|
| Analyse CV | WF04 | `prompts/04_agent_analyse_cv.md` | `PROMPT_ANALYSE_CV` | `oscar-agent-cv` | JSON profil |
| Scoring | WF05 | `prompts/05_agent_scoring.md` | `PROMPT_SCORING` | `oscar-score-{hash}` | JSON + score /100 |
| Lettre | WF06 | `prompts/06_agent_lettre.md` | `PROMPT_LETTRE` | `oscar-lettre-{hash}` | texte lettre |
| Mail & Suivi | WF09 | `prompts/09_agent_suivi.md` | `PROMPT_SUIVI` | `oscar-agent-suivi` | JSON statut |
| Relance | WF10 | `prompts/10_agent_relance.md` | `PROMPT_RELANCE` | `oscar-relance-{hash}` | texte email |

## Pourquoi une mémoire par agent ?
- **Isolation** : l'agent Scoring ne « pollue » pas l'agent Lettre.
- **Cohérence par offre** : la `sessionKey` inclut le `hash` de l'offre → l'IA garde le contexte
  d'une offre précise entre les étapes, sans mélanger les autres.
- **Persistance** : stockée en Postgres → survit au redémarrage de n8n.

## Bonnes pratiques prompts
- Toujours demander un **JSON strict** quand la sortie est réutilisée par un nœud (parser).
- `temperature` basse (0.2) pour l'extraction/scoring ; un peu plus haute pour la lettre.
- Interdire explicitement l'invention de compétences/diplômes (voir prompts).
- Les prompts sont **versionnés dans le repo** (`prompts/`) → faciles à modifier.
