# ci-container-monitoring-lab

A small, fully local DevOps stack that wires a single commit all the way to a
running, monitored service:

**commit → CI → container → deploy → dashboard**

The stack contains:

- **app/** — a Node.js + Express service exposing `/`, `/health`, `/metrics` and `/work`
- **Dockerfile** — builds the service image
- **docker-compose.yml** — runs the app, Prometheus and Grafana together
- **prometheus/** — Prometheus scrape configuration
- **grafana/** — provisioned datasource and a "Service Overview" dashboard
- **.github/workflows/ci.yml** — GitHub Actions pipeline (install, test, build, smoke test)

Everything runs locally and for free. No cloud account or billing is required.

## Prerequisites

- Docker + Docker Compose
- Node.js 18+ (only needed if you want to run tests outside a container)
- `git`, `curl`

## Run the stack

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

Services once up:

| Service | URL |
|---|---|
| App | http://localhost:8080 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Grafana logs in anonymously (admin/admin also works). Open the **Service
Overview** dashboard under the **Lab** folder.

Tear down:

```bash
docker compose down
```

## Verify the service and monitoring

```bash
curl -fsS http://localhost:8080/health
curl -fsS http://localhost:8080/
curl -fsS http://localhost:8080/metrics
```

Open http://localhost:9090/targets and confirm the
`ci-container-monitoring-lab` target is **UP**. In Grafana, open the
**Service Overview** dashboard and generate traffic:

```bash
./scripts/generate-traffic.sh http://localhost:8080 500
```

The dashboard panels should populate after Prometheus scrapes the requests.

## Run the tests locally

```bash
cd app
npm install
npm test
```

## GitHub Actions

The workflow runs on pushes and pull requests. It uses Node.js 20, installs
the application dependencies before testing, then builds the Docker image and
smoke-tests the service and metrics endpoint using the container's internal
port 3000.

## Rollback

Keep the last known-good commit or tag available. To revert a bad change and
redeploy the previous working state:

```bash
git log --oneline
git revert <bad-commit-sha>
docker compose up -d --build
docker compose ps
curl -fsS http://localhost:8080/health
```

For a release-tag rollback, check out the known-good tag and rebuild:

```bash
git checkout <known-good-tag>
docker compose up -d --build
```

Verify health and the Prometheus target after the rollback. Record the bad
release SHA, revert SHA or restored tag, and the health-check result in the PR.

## Cloud release mapping (documentation only)

The local pipeline maps to a Google Cloud release without changing the
application's container contract:

| Local flow | Google Cloud equivalent |
|---|---|
| GitHub Actions tests and builds the Docker image | Cloud Build runs the same tests and builds the image |
| Local Docker image | Push the versioned image to Artifact Registry |
| Docker Compose starts the app container | Deploy the Artifact Registry image to Cloud Run |
| `/health` readiness/liveness check | Configure Cloud Run startup and health probes where applicable |
| Prometheus scrapes `/metrics` locally | Use Cloud Monitoring metrics, dashboards and alerting; export custom application metrics through a supported OpenTelemetry/managed collection path if needed |
| Grafana dashboard | Cloud Monitoring dashboards |
| Git revert and local rebuild | Redeploy the previous immutable image digest or roll back the Cloud Run revision |

A cloud release would authenticate the build to Google Cloud using a
least-privilege service account and Workload Identity Federation, build and
push a uniquely tagged image to Artifact Registry, then deploy that image to
Cloud Run. Cloud Run revisions provide a deploy history and traffic can be
shifted back to a previously healthy revision. Cloud Monitoring would provide
service metrics, logs, dashboards and alerts.

This mapping is documentation only. No cloud resources are created and no
billing-enabled services are used by this lab.
