# Partie 1 : spécifications, boucles et graphes d'agents

## Idée
Un agent de code écrit plus vite qu'on ne lit. Si la demande est floue, il comble les trous avec ses hypothèses : un agent faible écrit 50 lignes cassées, un agent fort crée 8 fichiers câblés avec des tests qui passent, mais pas ce qu'on voulait. Le travail humain : préciser l'intention avant le code, puis vérifier.

Exemple de l'article : « a tool for weekly feedback for projects » donné tel quel à Claude Code produit un CLI (`weekly-feedback`, 62 tests au vert) alors que l'auteur voulait une app web de rétrospective Start/Stop/Continue.

## Les quatre niveaux
| Niveau | Ce qu'il contrôle |
|---|---|
| Prompt | Un message dans une session |
| Contexte | Ce que l'agent sait au démarrage (`AGENTS.md`, `_docs/`) |
| Boucle | Quand l'agent s'arrête (`/goal <condition vérifiable>`) |
| Graphe | Qui fait quoi avec plusieurs agents (PM, ingénieur, QA) |

## Pipeline
1. **Brainstorm dans un chat** (mode dictée), un question à la fois, puis export en `_docs/plan.md`. Exemple de questions couvertes : qui contribue, format, anonymat, ce que chacun voit avant la révélation, vote, ce qui est enregistré, ce qui est hors v1.
2. **Choix de la stack** par l'agent (plusieurs options, « don't write code yet »). On choisit une techno qu'on sait relire.
3. **Backlog** `_docs/tasks.md` : tâches assez petites pour une session, assez indépendantes pour être confiées à quelqu'un qui n'a pas lu les autres, première tâche = projet vide avec un test qui passe. Relire : fusionner, découper, retirer ce qui sort du MVP.
4. **Issues GitHub** (`gh` authentifié, dépôt relié au remote). Les issues deviennent l'unique backlog.
5. **Contexte** : `AGENTS.md` court (commandes, règles, liens vers les autres docs avec condition d'usage), `CLAUDE.md` = `@AGENTS.md`, `_docs/process.md`. Documents vivants, mis à jour après chaque correction manuelle.
6. **Rôles** : PM (affine une issue en 4 sections : objectif, critères d'acceptation vérifiables, hors périmètre, contraintes), ingénieur (implémente, ne ferme pas l'issue), QA (verdict PASS/FAIL par critère, ne corrige rien).
7. **Boucle** : `/goal groom all issues`, puis `/goal work through the backlog` avec l'orchestrateur de `process.md`.

## Règles à retenir
- Une **session fraîche par rôle et par étape** : l'agent qui écrit ne doit pas se juger lui-même.
- L'orchestrateur lance PM, ingénieur et QA comme sous-agents, ne groome/implémente/teste jamais lui-même, ne saute pas le grooming, renvoie à l'ingénieur avec le commentaire QA sur FAIL.
- Une issue ne se ferme qu'après PASS.
- **Relire l'issue affinée** avant l'implémentation : corriger un malentendu coûte une phrase au grooming, une réécriture après.
- Commits fréquents après chaque décision, pour pouvoir relire et revenir en arrière.
- Une condition d'arrêt doit être vérifiable (« tous les tests passent », pas « améliore le code »).
- `/goal` existe dans Claude Code et Codex ; sinon, le reproduire avec des stop hooks.
- L'orchestration complète coûte beaucoup plus de temps et de tokens : souvent, un prompt simple ou une boucle avec le seul ingénieur suffit.

## Notes
- Termes : *loop engineering* (Osmani, juin 2026) et *graph engineering* (juillet 2026). L'auteur précise que le second n'est pas une idée nouvelle et que la boucle reste nécessaire même avec plusieurs agents.
- Dans l'article, la tâche 1 est implémentée avant la création des rôles : dans ce kit, fermer cette issue après le bootstrap pour que l'orchestrateur ne la reprenne pas.
- Ce kit ajoute un workflow branche + PR par issue (`process.md`) qui n'est pas dans l'article.
