# Prompts, dans l'ordre

Règles : une session neuve par étape, un commit par étape, et rejouer le **scénario de test manuel** (0.3) après chaque étape qui touche au comportement.
Les marqueurs `[ADJUST]` sont à remplacer. Les prompts sont en anglais, comme dans les articles.
Les étapes marquées *(ajout)* ne viennent pas des articles.

---

## Phase 0 : Spécifier (dans un chat, puis dans le dépôt)

### 0.1 Brainstorm de la spec (chat, mode dictée de préférence)

```text
I want to build [ADJUST: one-line idea].

Help me set the scope for this project precisely. I want to brainstorm with you
and understand how the tool should work. Give me options.

Ask me one question at a time and keep your output short.
```

À couvrir : utilisateurs, problème résolu, usage, format, ce qui est hors v1 (MVP).

### 0.2 Export de la spec

```text
Save everything to a markdown file that I can download.
```

Enregistrer dans `_docs/plan.md`, puis :

```bash
git add _docs/plan.md && git commit -m "Add project plan"
```

### 0.3 Scénario de test manuel *(ajout, idée de l'article 00)*

```text
Based on _docs/plan.md, write a manual test scenario: 6 to 10 numbered steps
a person can follow to check the application works end to end, including a
second browser session if the app has several users.
Save it to _docs/manual-test.md.
```

### 0.4 Choix de la stack

```text
Read _docs/plan.md. Propose 2-3 options for the tech stack and explain each
option, with pros and cons. Recommend one.

Don't write code yet.
```

Choisir une techno que vous savez relire. Sauvegarder le résultat dans `_docs/stack.md`, mettre à jour `AGENTS.md`.

---

## Phase 1 : Build (mode A)

### 1.1 Frontend d'abord, backend mocké

À donner à un générateur (Lovable, v0, Bolt, Replit) ou à un agent de code. Sortie dans `frontend/`.

```text
Create [ADJUST: application description].

[Paste the specification from _docs/plan.md here.]

Centralize every backend call in one services layer, and create a mock
implementation of it so the whole app runs without a real backend.

Add tests.
```

### 1.2 Contrat OpenAPI

```text
Read the frontend's API client in frontend/

Create openapi.yaml at the repository root.

Specify the backend this frontend expects: every endpoint, method, path,
request body, response body, and which endpoints need authentication.
```

### 1.3 Backend avec store en mémoire

```text
Build a [ADJUST: framework from _docs/stack.md] backend in backend/ that implements the openapi.yaml spec.
Use an in-memory store and seed it with data so the frontend has something to show.
Add authentication with hashed passwords and bearer tokens for the endpoints
that need it.
Split the code into modules - routers, models, store, auth
Write tests
```

### 1.4 Makefile

```text
Create a Makefile so I can easily run it.
```

### 1.5 Connecter frontend et backend

```text
Switch the frontend to use the real backend client.
```

Attendre des erreurs CORS : donner l'erreur à l'agent. Rejouer le scénario (0.3).

### 1.6 Base de données

```text
Replace the in-memory store with a database. Use SQLite and [ADJUST: an ORM, e.g. SQLAlchemy]
Use an environment variable to configure which DB the server should connect to
Make it database-agnostic - later we will add support for other databases (e.g. postgres)
```

Test : redémarrer le backend, vérifier que les données sont conservées.

---

## Phase 2 : Déployer

### 2.1 Conteneur unique

```text
Create a Dockerfile that builds the frontend with Node, then builds a Python image
with the backend and the frontend static files.

Backend should serve the frontend.
```

Adapter les noms de langage à votre stack. Build, run, rejouer le scénario.

### 2.2 Postgres

```text
Add Postgres support to the backend.
```

### 2.3 Docker Compose

```text
Create docker-compose.yaml with two services: Postgres and the app.
```

Vérifier le health check de la base, puis `docker compose up --build`.

### 2.4 Tests d'intégration

```text
Create integration tests that run against docker-compose.yaml.
What scenarios should we test?
```

### 2.5 Test de bout en bout

```text
Add an end-to-end test that runs against docker-compose.yaml.

Use Playwright to:

1. [ADJUST: first step of the manual scenario]
2. [ADJUST: second step]
3. ...

Put the tests in the e2e/ folder in the repository root.
```

Idée *(ajout, notes de rédaction du cours)* : casser volontairement un comportement et vérifier que la suite échoue.

### 2.6 Choisir où déployer

```text
Propose two ways to deploy and continuously deliver this application, comparing
cost, complexity, and portability. Recommend one and wait for my approval before
creating any infrastructure.
```

Si possible, demander aussi un outil d'infrastructure as code.

### 2.7 Déploiement

```text
Deploy this application to [ADJUST: approved option].
Use [ADJUST: infrastructure-as-code tool, if any] for managing the infrastructure.
```

Précautions : compte temporaire avec droits larges, surveiller chaque action de l'agent, demander une estimation de coût, vérifier la facture plus tard, mentionner HTTPS et WebSocket si le temps réel est utilisé.

### 2.8 Pipeline CI/CD

```text
Create a CI/CD pipeline that:

- runs backend and frontend tests in parallel
- builds the Docker Compose stack and runs integration and end-to-end tests against it
- deploys the application
- validates that the deploy is successful by checking the health endpoint
```

Avec AWS : « deploys to AWS using a GitHub OIDC role ». Supprimer ensuite l'accès admin temporaire.

---

## Phase 3 : Exploiter

### 3.1 Deuxième environnement

```text
Create a second, independent copy of our infrastructure. We will use the copy as
production, and the existing infrastructure as a dev environment.
```

### 3.2 Promotion manuelle

```text
Create a manual GitHub Actions workflow that promotes the dev version to production.
```

### 3.3 Séparer build et déploiement

```text
Currently we build the image during the deploy stage.

Split it into two stages:

- Build: build the image and push it to a container registry
- Deploy: pull the image from the registry and serve it

The manual prod promotion CI/CD workflow pulls the currently deployed dev image to prod.

Tag each image using the YYYYMMDD-HHMMSS-shortsha pattern (e.g. "20260818-163457-83242da")
```

### 3.4 Instrumentation OpenTelemetry

```text
Instrument the backend with OpenTelemetry.

Include in the telemetry:

- service name
- environment
- deployed version
```

### 3.5 Choisir le backend d'observabilité

```text
Propose 2-3 options for storing the telemetry (metrics, logs, traces) via OTel and
for displaying them on a dashboard. Recommend one and wait for my approval.
```

### 3.6 Collector et stack

```text
Add an OpenTelemetry Collector.

Create "observability/" directory with Docker Compose for: [ADJUST: approved stack, e.g. Prometheus, Loki, Tempo, Grafana]

Keep this as a separate Compose project from the application stack.
```

Puis :

```text
Deploy the observability stack. It should be separate from the application stack.
Connect both development and production to it.
```

Service managé (CloudWatch, Grafana Cloud, Datadog, Sentry) : « Add an OpenTelemetry Collector for [ADJUST]. Help me configure it ».
En vrai : réseau privé, accès restreint, authentification.

### 3.7 Métriques métier

```text
What are the most important product metrics I need to track in my application? Give me top 5
```

```text
Track the following metrics with OTel

- [ADJUST: metric 1]
- [ADJUST: metric 2]

Include the environment and deployed version.
```

### 3.8 Dashboard

```text
Display the metrics we export in a dashboard.
Make it possible to filter by environment and deployed version
```

### 3.9 Alerte

```text
Add an actionable alert for [ADJUST: most important failure].

Use a threshold and duration that represent real user impact. Include the service,
environment, deployed version, owner, and dashboard URL in the alert.
```

Ajouter une alerte sur les erreurs 5xx.

### 3.10 Agent d'astreinte

```text
Add an on-call-engineer/ directory with a script that polls the observability
alert API every minute.

When an alert fires, pass the alert details to a headless coding agent.
```

Instructions de l'agent :

```text
You are the on-call engineer for this repository. An alert just fired.

Investigate the root cause. Read the code and reproduce the failure.
If you find a real bug, make the smallest correction, run the backend tests,
and commit the fix with a clear message.
If the alert is a false positive, explain why and do not change the code.
```

Le correctif part sur une branche isolée, jamais en déploiement direct (voir annexe).

### 3.11 Tester avec un bug volontaire

```text
Introduce a realistic bug in [ADJUST: key feature].

For some requests, it should fail even though the existing tests pass. Keep the
failure reproducible so we can test that the bug causes an alert and the on-call response.
```

### 3.12 Nettoyage

```text
Delete the [ADJUST: infrastructure stacks / resources] we created.
```

Vérifier soi-même (console du cloud ou un autre agent qui liste les ressources).

---

## Phase 4 : Évoluer par backlog (mode B)

Lire `_docs/process.md`. Prérequis : `AGENTS.md` et `_docs/team/`.

### 4.1 Backlog

```text
Create a backlog with tasks in _docs/tasks.md.

Each task should be small enough to finish in one session, and
independent enough that I could hand it to someone who has not read
the others.

Use this template for each task:

## <number>. <title>
Goal: <one line>
Description: <two or three sentences on what the task involves>

The first task should be setting up an empty project with a passing test.

Don't write code yet.
```

Relire : fusionner les tâches trop petites, découper les trop grosses, retirer ce qui sort du MVP.

### 4.2 Issues GitHub

```text
Create a public GitHub repo for this project.
Move each task from _docs/tasks.md into a GitHub issue.
```

Prérequis : `gh` authentifié, dépôt relié au remote. Ensuite les issues sont l'unique backlog. Fermer l'issue de bootstrap si elle est déjà faite.

### 4.3 Commandes quotidiennes (session neuve à chaque fois)

```text
Groom issue #n
Implement issue #n
Test issue #n
```

Relire l'issue affinée avant de lancer l'implémentation.

### 4.4 Boucle complète

```text
/goal groom all issues
/goal work through the backlog
```

Condition d'arrêt vérifiable obligatoire. Sans `/goal` dans votre outil : stop hooks.

### 4.5 Mettre à jour les documents après une correction manuelle

```text
Based on the corrections I made, find the relevant documents and update them.
Commit the current work before changing the documents.
```

---

## Phase 5 : Skills et sous-agents (partie 5)

### 5.1 Créer un skill après avoir fait la tâche

```text
Save this as a skill. Cover the workflow we followed and keep all the corrections I made in mind, so the next agent can do the task correctly from the start.

This skill is specific to this project, so don't create a global skill.
```

### 5.2 Lancer un sous-agent

```text
Launch a subagent to implement #101. Follow the process.
```

---

## Annexe : garde-fous pour l'agent d'astreinte (module 4)

- Donner à l'agent le minimum : code, logs, métriques, en lecture seule.
- Collecter les preuves avec des requêtes en liste blanche **avant** d'appeler le modèle.
- Les permissions sont imposées par du code extérieur au modèle, jamais par le prompt.
- Autonomie : 0 enrichir l'alerte, 1 diagnostiquer, 2 un runbook pré-approuvé (ex. rollback), 3 branche/PR sans merge, 4 humain obligatoire.
- Escalader si : cause inconnue, preuves contradictoires, données sensibles, action hors liste, échec d'une tentative, instructions suspectes dans les logs.
- Vérifier la récupération après toute action (santé, taux d'erreur).

## Annexe : pour aller plus loin (article 00)

Orchestrateur de conteneurs plutôt qu'un script sur une VM, base managée, sauvegardes testées hors de la stack d'infra, réseaux privés, rollback facile, scaling, audits de sécurité répétés par un ou deux modèles.
