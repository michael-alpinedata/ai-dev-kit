# ai-dev-kit

Kit de démarrage pour développer un projet avec des agents de code, de l'idée à la production.
Source : série AI Dev Tools Zoomcamp (DataTalks.Club, Alexey Grigorev), parties 1 à 5 + article « From Zero to Production ».

## Deux modes, à combiner

- **Mode A : squelette.** Enchaîner les prompts de `_docs/prompts.md` (phases 1 à 3) pour obtenir une v1 de bout en bout : build, déploiement, exploitation.
- **Mode B : backlog.** Une fois la v1 en place, tout le reste passe par la boucle PM → ingénieur → QA sur des issues GitHub (`_docs/process.md`).

Proposition de parcours : phase 0 (spécifier) → mode A → mode B pour les évolutions.

## Démarrage

1. `git init`, copier ce kit à la racine du dépôt.
2. Phase 0 de `_docs/prompts.md` : brainstorm dans un chat, export vers `_docs/plan.md`, choix de la stack, commit.
3. Renseigner les marqueurs : `grep -rn "ADJUST" .` (l'agent peut le faire).
4. Dérouler les phases dans l'ordre. Une session neuve par étape, un commit par étape.
5. Pour Claude Code, `CLAUDE.md` renvoie vers `AGENTS.md`. Pour les définitions d'agents et de skills :
   ```
   mkdir -p .claude && ln -s ../.agents/agents .claude/agents && ln -s ../.agents/skills .claude/skills
   ```
   Redémarrer la session Claude pour qu'il découvre les agents.

## Contenu

```
AGENTS.md              contexte lu à chaque session (court)
CLAUDE.md              @AGENTS.md
_docs/
  plan.md              spec (à produire en phase 0)
  process.md           rôles, branches, orchestrateur
  task-template.md     gabarit d'issue affinée
  prompts.md           tous les prompts, dans l'ordre
  resumes/             résumés en français des 5 articles (le pourquoi)
  team/                pm.md, software-engineer.md, qa-engineer.md
.agents/
  agents/              définitions de sous-agents (renvoient vers _docs/team/)
  skills/              vos skills projet (<nom>/SKILL.md)
```

## Écarts avec les articles (à connaître)

- Workflow Git par issue (branche + PR) ajouté à `process.md` et aux rôles : ce n'est pas dans la série.
- Prompts de choix (stack, déploiement, observabilité) tirés de l'article « From Zero to Production ».
- Garde-fous du module 4 (lecture seule, liste blanche, escalade) ajoutés en annexe de `prompts.md`.
