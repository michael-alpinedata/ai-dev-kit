# Partie 2 : construire une app full-stack avec des assistants IA

## Idée
Passer d'une spec à une application complète (frontend, backend, base de données) en remplaçant des composants **mockés** un par un, avec quelque chose de testable à chaque étape. Exemple : une app d'entretien de system design (l'intervieweur crée une session, partage un lien, voit en temps réel via WebSocket les schémas du candidat). Stack : React/TypeScript, FastAPI, SQLite.

Principe directeur : interfaces stables, une brique temporaire remplacée à la fois, une session neuve par étape.

## Pipeline (prompts : phases 0 et 1)
1. **Spec** dictée à ChatGPT (un maximum d'informations), sauvegardée dans `docs/spec.md`. Le cours demande aussi des user stories, critères d'acceptation et non-objectifs avant tout code.
2. **Frontend d'abord, backend mocké** (Lovable, v0, Bolt, Replit ou agent de code) avec une **couche de services unique** et son implémentation mock : futur point d'intégration unique. Recommandé pour un projet solo : on valide vite l'idée. Alternatives citées : base de données d'abord, ou OpenAPI d'abord.
3. **Contrat OpenAPI** généré depuis le client API du frontend. Rapide, économise des tokens, donne une cible précise au backend.
4. **Backend avec store en mémoire** (auth par mots de passe hachés et tokens bearer, modules routers/models/store/auth, tests), puis Makefile (`make run`).
5. **Connexion** frontend/backend : attendre des erreurs CORS. Test à deux fenêtres de navigateur.
6. **Persistance** : SQLite + ORM, URL de base en variable d'environnement, code agnostique pour passer à Postgres.

## Structure du dépôt
```
backend/ docs/ frontend/ AGENTS.md openapi.yaml Makefile
```
Livrables du module : `product-spec.md`, `AGENTS.md`, `frontend/`, `backend/`, `openapi.yaml`, `tests/`, `docs/ai-usage-report.md`. L'app doit tourner en local depuis le README, persister dans SQLite et passer ses tests (backend et frontend).

## Points d'attention
- Définir tôt un **scénario de test manuel** et le rejouer après chaque étape (idée de l'article de synthèse).
- Une fois le backend lancé, l'OpenAPI généré par le framework remplace celui d'origine.
- Test final : deux fenêtres, session partagée, redémarrage du serveur, données conservées.
- Lovable est choisi pour son design et ses choix techniques fiables quand on n'est pas expert frontend.
- Les migrations de base sont annoncées dans l'article 2 mais exclues de l'article 3 : les mettre en « plus tard ».
- Le prompt backend ne parle pas de WebSocket : le temps réel doit figurer dans la spec.
- Une fois la v1 en place, passer au mode backlog (partie 1).
