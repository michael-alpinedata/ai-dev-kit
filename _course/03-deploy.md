# Partie 3 : déployer une app full-stack avec des assistants IA

## Idée
Mettre en ligne l'app locale : un seul conteneur, Postgres, tests d'intégration et e2e, déploiement cloud, puis CI/CD qui déploie à chaque push sur `main` si tout passe.

## Pipeline (prompts : phase 2)
1. **Conteneur unique** : en production, le frontend compilé est statique, le backend le sert. Build en deux étapes (Node pour compiler, puis image du backend + fichiers statiques sans dépendances Node). Dépôt de référence : Node 24, Python 3.12, copie de `frontend/dist/client` vers `app/static`, port 8000.
2. **Postgres** : simple parce que l'ORM a été imposé en partie 2. Config par variable d'environnement.
3. **Docker Compose** : app + Postgres avec health check (l'app attend la base). Le dépôt publie l'app sur le port 8100 pour éviter le conflit avec le 8000.
4. **Tests d'intégration** (HTTP et WebSocket sur la stack Compose) puis **e2e Playwright** avec deux contextes de navigateur, qui automatisent le « test à deux sessions » (`make e2e`).
5. **Déploiement cloud** : exemple AWS CloudFormation, une EC2 avec Caddy (HTTPS/WSS), l'app et Postgres. Suffisant en proof of concept ; une base managée (RDS) serait mieux. Render, Railway, Fly.io ou Cloud Run conviennent aussi, et l'agent peut recommander l'environnement.
6. **CI/CD GitHub Actions** : tests backend et frontend en parallèle, puis build de la stack, intégration, e2e, puis déploiement si tout passe, puis vérification du health endpoint. Authentification cloud par **OIDC** avec un rôle restreint, ce qui permet de supprimer l'accès admin du premier déploiement.

## Livrables du module
`tests/integration/`, `Dockerfile`, `docker-compose.yml`, `.github/workflows/ci.yml` et `deploy.yml`, `docs/testing.md`, `docs/deployment.md`, `docs/release-process.md`. Attendus en plus : staging vs prod, smoke test après déploiement, chemin de rollback documenté, URL publique.

## Points d'attention
- Premier déploiement avec un compte temporaire à droits larges, en surveillant chaque action de l'agent. Demander une estimation de coût et vérifier la vraie facture plus tard.
- Mentionner HTTPS et WebSocket dans le prompt de déploiement si le temps réel est central.
- **Nettoyer** les ressources (la stack CloudFormation s'appelle `sdip` dans l'exemple, pas du nom du projet) pour éviter les coûts.
- Les tables sont créées au démarrage : acceptable en PoC sur base neuve, pas en production (migrations à faire).
- Vérifier le préfixe du driver Postgres dans l'URL (`postgresql://` dans l'article, `postgresql+psycopg://` dans les notes de recherche).
- Idée non retenue dans l'article : casser volontairement un comportement et vérifier que la suite de tests échoue.
- Limites assumées : tout sur une instance, pas de multi-environnements, pas d'observabilité (partie 4).
