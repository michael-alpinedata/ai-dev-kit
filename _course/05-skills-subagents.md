# Partie 5 : briques d'un agent de code (skills et sous-agents)

## Idée
Transformer les fichiers Markdown de la partie 1 (process, rôles) en **skills** (procédures réutilisables, détectées automatiquement) et **sous-agents** (contexte isolé), puis faire de la session principale un **orchestrateur** qui lance plusieurs agents en parallèle via des **git worktrees**.

## Points clés
1. **Skill** : Markdown avec en-tête `name` + `description`, rangé dans `.agents/skills/<NOM>/SKILL.md`. L'agent charge la liste des skills au démarrage et choisit le bon sans qu'on cite un fichier. On peut joindre des scripts dans le même dossier. Spécification : agentskills.io.
2. **Globaux ou projet** : globaux dans `~/.codex/skills`, `~/.claude/skills` ; projet dans `./.agents/skills/` (et `./.claude/skills/` pour Claude Code, via symlink). Garder une copie canonique et des liens symboliques vers chaque outil.
3. **Créer un skill** : faire la tâche avec l'agent en le corrigeant, puis lui demander de sauvegarder le workflow avec les corrections, en précisant « projet, pas global » (Codex crée sinon un skill global). Même méthode pour l'améliorer.
4. **Sous-agent** : session lancée depuis une autre, contexte vierge + `AGENTS.md`. Raisons : éviter la *context rot* et le biais de l'implémenteur (ne pas faire tester un code par l'agent qui l'a écrit).
5. **Équipe** : PM (spécifie), SWE (implémente), QA (valide, PASS/FAIL), chacun dans sa session.
6. **Définition réutilisable** : `.agents/agents/<NOM>.md` (ou `.claude/agents/`), soit le rôle complet, soit un renvoi vers `_docs/team/`. Avec Claude, redémarrer la session pour qu'il découvre un nouvel agent.
7. **Orchestrateur** : la session principale suit `process.md` (lié depuis `AGENTS.md`) : PM → SWE → QA, retour au SWE sur FAIL.
8. **Parallélisme** : un worktree par tâche, cycle complet dedans, merge par l'orchestrateur (ou agent résolveur de conflits), suppression du worktree. L'orchestrateur suit l'état, planifie, crée et fusionne les worktrees, choisit des tâches qui ne touchent pas les mêmes fichiers.

## Règle de décision
Skill pour une séquence répétée ; sous-agent pour un contexte séparé ; orchestrateur pour un processus multi-agents ; worktrees pour du vrai parallèle.

## Compléments du module 5
- Le README du module est plus large que l'article : MCP (exposer un jeu d'outils borné), hooks et garde-fous (formatage, lint, blocage de commandes), plugins pour partager entre projets, agents personnalisés pour CI/CD ou tâches planifiées.
- Livrable : un « Agent Extension Pack » (1 fichier d'instructions, 1 workflow réutilisable, 1 sous-agent, 1 outil MCP, 1 hook, 1 plugin ou agent perso, 1 note de permissions). Pas de devoir noté.
- Config MCP du dépôt : Codex via `config.toml` (serveur MCP + `trust_level` du projet) ; Antigravity via `mcp.json` dans le projet.

## Points d'attention
- Nom des fichiers de rôles : `software-engineer.md` (partie 1) contre `swe.md` (partie 5). Ce kit garde `software-engineer.md`.
- L'orchestration multi-agents coûte beaucoup plus de temps et de tokens qu'une boucle simple.
- Certains outils ne permettent pas de voir dans les sous-agents.
- Ce kit ajoute un workflow branche + PR par issue, compatible avec les worktrees (une branche par worktree).
