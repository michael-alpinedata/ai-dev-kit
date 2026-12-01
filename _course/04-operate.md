# Partie 4 : DevOps et observabilité pour une app construite avec l'IA

## Idée
Rendre le déploiement quasi production : deux environnements avec promotion d'une image identique, observabilité avec OpenTelemetry, alerte actionnable, et un agent IA d'astreinte. Un `CD` livre aussi bien un mauvais déploiement qu'un bon : il faut savoir si l'app fonctionne encore.

## Pipeline (prompts : phase 3)
1. **Dev et prod** : on duplique l'infra (déjà en IaC). Push sur `main` = déploiement auto en dev ; prod = workflow GitHub Actions **manuel** qui promeut ce que dev contient.
2. **Registre de conteneurs** : séparer *build* et *deploy*. On construit une fois, on pousse avec un tag `YYYYMMDD-HHMMSS-shortsha`, dev et prod ne font que tirer l'image. Rebuilder au déploiement est un anti-pattern (ce n'est plus l'image testée).
3. **OpenTelemetry** : instrumenter le backend (métriques, logs, traces via OTLP) avec nom de service, environnement et version déployée.
4. **Stack d'observabilité séparée** : Collector + Prometheus (métriques) + Loki (logs) + Tempo (traces) + Grafana, en projet Compose distinct `observability/`, puis déployée et connectée à dev et prod. Un service managé (CloudWatch, Grafana Cloud, Datadog, Sentry) évite ce déploiement.
5. **Métriques métier + dashboard + alerte** : demander d'abord les 5 métriques produit les plus importantes ; dashboard filtrable par environnement et version ; alerte avec seuil et durée reflétant un vrai impact utilisateur, contenant service, environnement, version, responsable, URL du dashboard.
6. **Agent d'astreinte** : un script interroge l'API d'alertes chaque minute et lance un agent headless qui enquête, reproduit, corrige au plus petit changement, lance les tests et committe, ou explique un faux positif. Test avec un bug volontaire.

## Garde-fous du module (absents du PoC de l'article)
Principe : le modèle raisonne, le système observe, autorise, vérifie et se souvient. Les permissions sont imposées par du code extérieur au modèle.

| Niveau | L'agent peut | Politique |
|---|---|---|
| 0 | Enrichir l'alerte (contexte, télémétrie, historique) | Automatique |
| 1 | Diagnostiquer en lecture seule, recommander | Automatique, avec limites de temps/requêtes |
| 2 | Lancer un runbook pré-approuvé (ex. rollback) sur une cible bornée | Soumis à une politique |
| 3 | Créer une branche/PR et lancer la CI | Jamais de merge direct |
| 4 | Données, secrets, destructif, large impact | Humain obligatoire |

- Paquet de preuves collecté par requêtes en lecture seule sur liste blanche avant d'appeler le modèle.
- Escalade immédiate si : cause inconnue ou preuves contradictoires, données sensibles, action hors liste, tentative échouée, instructions suspectes dans les logs.
- Vérifier la récupération après toute action.
- Audits de sécurité récurrents : scanner déterministe (Semgrep) + revue par modèle + validation humaine ; un constat de modèle n'est accepté qu'avec preuve dans le code et méthode de validation reproductible. Inventorier aussi les capacités de l'agent lui-même.
- Hors périmètre : SLO, canary, feature flags, chaos testing, postmortems, SBOM.
- Notation du projet final : observabilité (signaux corrélés par trace ID, sans données clients), au moins une alerte, agent qui se réveille et corrige.

## Points d'attention
- Dans l'exemple, Grafana est exposé publiquement : en vrai, réseau privé, accès restreint, authentification.
- Architecture réaliste de l'astreinte : alerte → SNS → Lambda → job conteneur → agent headless → logs sauvegardés, calcul arrêté.
- Nettoyer l'infra et vérifier soi-même (console cloud ou autre agent qui liste les ressources).
- Pour une vraie prod : orchestrateur de conteneurs, rollback facile, base managée, sauvegardes hors de la stack d'infra et testées, réseaux privés, scaling, audits de sécurité répétés.
