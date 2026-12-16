<p align="center">
  <img src="docs/assets/icon.png" alt="Suitrun" width="96" height="96" />
</p>

<h1 align="center">Suitrun</h1>

<p align="center">
  Self-hosted test management: one case catalog for manual runs and CI results, with failure clustering and triage after a run closes.
</p>

<p align="center">
  <a href="https://github.com/dsolisp/suitrun/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dsolisp/suitrun/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="https://github.com/dsolisp/suitrun/releases"><img alt="Release" src="https://img.shields.io/github/v/release/dsolisp/suitrun?display_name=tag" /></a>
  <a href="https://github.com/marketplace/actions/suitrun-results"><img alt="GitHub Marketplace" src="https://img.shields.io/badge/Marketplace-suitrun--results-2088FF?logo=github-actions&logoColor=white" /></a>
  <img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-0F6E6A?style=flat-square" />
</p>

<p align="center">
  <a href="#architecture">Architecture</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#github-action">GitHub Action</a> ·
  <a href="#cli">CLI</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#development">Development</a> ·
  <a href="#docs">Docs</a>
</p>

---

## What it is

Suitrun stores test cases (folders, steps, stable `external_key`s), opens runs for manual execution or CI ingest, and after a run is **closed** a background worker clusters failures (signatures + optional embeddings via pgvector). Humans triage clusters; labels, defect links, and quarantine notes are suggestions and never rewrite result status.

CI talks to the HTTP API with a scoped token. The [Suitrun results](https://github.com/marketplace/actions/suitrun-results) Action downloads `suitrun-cli` and runs import/close (and optionally a sticky PR summary).

## Architecture

```mermaid
flowchart LR
  subgraph runners [CI runners]
    GHA["GitHub Action<br/>Suitrun results"]
    CLI[suitrun-cli]
    GHA --> CLI
  end
  subgraph host [Self-hosted stack]
    Caddy[Caddy TLS - prod]
    App["suitrun serve<br/>API + web"]
    Worker["suitrun worker<br/>job_queue"]
    PG[("Postgres 16<br/>+ pgvector")]
    Caddy --> App
    App --> PG
    Worker --> PG
  end
  CLI -->|Bearer token| App
  CLI -.->|HTTPS| Caddy
  Browser[Browser] --> App
  Browser -.-> Caddy
```

```mermaid
sequenceDiagram
  participant CI as GitHub Actions
  participant Act as Suitrun results
  participant Cli as suitrun-cli
  participant API as suitrun serve
  participant DB as Postgres
  participant W as suitrun worker
  CI->>Act: dsolisp/suitrun@v0.2.0
  Act->>Cli: download linux amd64 asset or cli-path
  opt project-id set
    Act->>Cli: runs create
    Cli->>API: "POST /api/v1/projects/{id}/runs"
  end
  Act->>Cli: results import-junit or import-playwright
  Cli->>API: "POST /api/v1/runs/{id}/results/bulk"
  opt close-run true
    Act->>Cli: runs close
    Cli->>API: "PUT /api/v1/runs/{id}"
    API->>DB: enqueue triage job
  end
  W->>DB: claim triage / cluster failures
  opt comment true on pull_request
    Act->>Cli: runs summary --format markdown --wait-clusters-secs 10
    Act->>CI: sticky PR comment
  end
```

Compose services (`docker-compose.yml`): **db** (`pgvector/pgvector:0.8.7-pg16`), **app** (`suitrun serve`), **worker** (`suitrun worker --interval-secs 5`). Local compose publishes app on `:8080`. Production adds **Caddy** via `docker-compose.prod.yml` ([deployment](docs/deployment.md)).

| Dashboard | Repository | Execution |
|:---------:|:----------:|:---------:|
| ![Dashboard](docs/assets/screenshots/dashboard.webp) | ![Repository](docs/assets/screenshots/repository.webp) | ![Execution](docs/assets/screenshots/execution.webp) |

| Triage | Visual evidence | API (`/docs`) |
|:------:|:---------------:|:-------------:|
| ![Triage](docs/assets/screenshots/triage.webp) | ![Visual evidence](docs/assets/screenshots/visual-evidence.webp) | ![Swagger](docs/assets/screenshots/swagger.webp) |

## Quick start

**Codespace:** [Open in GitHub Codespaces](https://codespaces.new/dsolisp/suitrun). First start builds the image; later starts use `docker compose up -d` and forward port **8080**. Sign in with `admin@suitrun.local` / `adminadmin` (`SUITRUN_ENV=dev`).

From a clone (builds via `docker-compose.override.yml`):

```bash
docker compose up --build
```

Pull the published multi-arch image (no Rust toolchain on the host):

```bash
export SUITRUN_VERSION=0.2.0   # optional; defaults to :latest
docker compose -f docker-compose.yml pull
docker compose -f docker-compose.yml up -d
```

Image: `ghcr.io/dsolisp/suitrun:${SUITRUN_VERSION:-latest}`. New GHCR packages start **private** until package visibility is Public. Production TLS: [`docs/deployment.md`](docs/deployment.md).

| | |
|---|---|
| App | [http://localhost:8080](http://localhost:8080) |
| Admin (`SUITRUN_ENV=dev` only) | `admin@suitrun.local` / `adminadmin` |
| Swagger | [http://localhost:8080/docs](http://localhost:8080/docs) |
| Health | `GET /api/v1/health` |

Outside `dev`/`test`, `suitrun serve` refuses a default or short admin password. Set `SUITRUN_ADMIN_PASSWORD` to at least 12 characters. Walkthrough: [`docs/getting-started.md`](docs/getting-started.md).

## GitHub Action

Marketplace: **[suitrun-results](https://github.com/marketplace/actions/suitrun-results)** (`action.yml` name: *Suitrun results*).

The Action only ships the CLI client. You need a Suitrun server the runner can reach (not `localhost` on GitHub-hosted runners). See [`docs/ci-integration.md`](docs/ci-integration.md#prerequisite).

**Runners:** downloads `suitrun-cli-x86_64-unknown-linux-gnu` for the same tag as `github.action_ref`. Use **Linux x86_64** runners (`ubuntu-latest`), or pass `cli-path` to a binary you built for the runner OS/arch.

Pin a published tag so the Action and CLI match:

```yaml
- name: Report to Suitrun
  if: always()
  uses: dsolisp/suitrun@v0.2.0
  with:
    url: ${{ secrets.SUITRUN_URL }}
    token: ${{ secrets.SUITRUN_TOKEN }}
    project-id: ${{ secrets.SUITRUN_PROJECT_ID }}
    format: junit
    file: reports/junit.xml
```

Copy-paste example (matches [`.github/workflows/suitrun-results-example.yml`](.github/workflows/suitrun-results-example.yml)):

```yaml
name: suitrun-results-example

on:
  workflow_dispatch:

jobs:
  report:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - name: Write a tiny JUnit file
        run: |
          cat > /tmp/example-junit.xml <<'XML'
          <?xml version="1.0"?>
          <testsuite name="example" tests="1">
            <testcase classname="demo" name="smoke" time="0.01">
              <failure message="expected banner" type="AssertionError"><![CDATA[at demo.spec.js:10]]></failure>
              <system-out>rendered home</system-out>
            </testcase>
          </testsuite>
          XML
      - name: Report to Suitrun
        if: always()
        uses: dsolisp/suitrun@v0.2.0
        with:
          url: ${{ secrets.SUITRUN_URL }}
          token: ${{ secrets.SUITRUN_TOKEN }}
          project-id: ${{ secrets.SUITRUN_PROJECT_ID }}
          format: junit
          file: /tmp/example-junit.xml
          comment: false
```

### Inputs / outputs

| Input | Required | Default | Notes |
|-------|----------|---------|--------|
| `url` | yes | | Suitrun base URL |
| `token` | yes | | Scoped API token (`results.write`, `runs.write`) |
| `format` | yes | | `junit` or `playwright` |
| `file` | yes | | Path to the report file |
| `run-id` | one of | | Existing run id |
| `project-id` | one of | | Create a run that includes all cases |
| `strict` | no | `true` | Fail on unmatched/errored results |
| `close-run` | no | `true` | Close run after import (enqueues triage) |
| `cli-path` | no | | Local executable; skips release download |
| `comment` | no | `false` | Sticky PR summary (`pull_request` only; needs `pull-requests: write`) |
| `base-run-id` | no | | Baseline run for newly-failing section in the comment |

| Output | Description |
|--------|-------------|
| `run-id` | Run used for the import |
| `matched` | Matched results from the bulk response |
| `unmatched` | Unmatched result count |

With `comment: true`, the Action runs `suitrun-cli runs summary --format markdown --wait-clusters-secs 10` and posts or updates one bot comment (marker `<!-- suitrun-summary -->`). Sample rendered from that formatter:

![PR summary comment](docs/assets/screenshots/pr-comment.png)

Full CI guide: [`docs/ci-integration.md`](docs/ci-integration.md). Report shapes: [`docs/import-formats.md`](docs/import-formats.md). Live Playwright streaming (optional package): [`packages/playwright-reporter`](packages/playwright-reporter).

## CLI

Release asset (same tags as the Action):  
`https://github.com/dsolisp/suitrun/releases/download/v0.2.0/suitrun-cli-x86_64-unknown-linux-gnu`

```bash
curl -fsSL -o suitrun-cli \
  https://github.com/dsolisp/suitrun/releases/download/v0.2.0/suitrun-cli-x86_64-unknown-linux-gnu
chmod +x suitrun-cli

export SUITRUN_URL=https://suitrun.example
export SUITRUN_TOKEN=...   # or pass --url / --token

# create-token needs a session Bearer from login (not a long-lived API token).
./suitrun-cli auth create-token --name ci --scopes results.write,runs.write --project-id "$PROJECT_ID"
./suitrun-cli runs create --project-id "$PROJECT_ID" --name "ci-$(date +%Y%m%d)"
./suitrun-cli results import-junit --run-id "$RUN_ID" --file reports/junit.xml --strict
./suitrun-cli runs close --run-id "$RUN_ID"
./suitrun-cli runs summary --run-id "$RUN_ID" --format markdown
```

Subcommands: `auth`, `results` (`import-junit` / `import-playwright` / `upload-artifact`), `runs` (`create` / `close` / `summary` / `compare`), `cases`, `recommend`, `triage`. Build from source: `cargo build -p suitrun-cli --release`.

## Configuration

Verified against `crates/suitrun-server/src/config.rs` and `.env.example`:

| Variable | Role |
|----------|------|
| `DATABASE_URL` | Postgres connection string |
| `SUITRUN_BIND` | Listen address (default `0.0.0.0:8080`) |
| `SUITRUN_ENV` | `dev` / `test` allow bootstrap admin defaults; otherwise production rules |
| `SUITRUN_ATTACHMENT_DIR` | Attachment storage path |
| `SUITRUN_WEB_DIST` | Built web UI directory (image sets `/app/web`) |
| `SUITRUN_ADMIN_EMAIL` | Bootstrap admin email |
| `SUITRUN_ADMIN_PASSWORD` | Bootstrap admin password (at least 12 characters outside `dev`/`test`) |
| `SUITRUN_PUBLIC_URL` | Public base URL (OIDC callbacks; prod compose) |
| `SUITRUN_OIDC_*` | Optional OIDC (`ISSUER`, `CLIENT_ID`, `CLIENT_SECRET`, `ALLOWED_DOMAINS`) |
| `SUITRUN_AI_*` | Optional LLM labeling (`ENABLED`, `BASE_URL`, `MODEL`, `EMBEDDING_MODEL`, `API_KEY`, `TIMEOUT_SECS`) |
| `SUITRUN_TRIAGE_SHADOW` | Shadow-mode triage evaluation |
| `SUITRUN_GITHUB_TOKEN` | Optional GitHub API token for integrations |

Compose also uses `SUITRUN_VERSION` (image tag) and, for prod, `SUITRUN_DOMAIN` / `POSTGRES_PASSWORD` ([deployment](docs/deployment.md)).

CLI: `SUITRUN_URL`, `SUITRUN_TOKEN` (and optional `SUITRUN_ENV` for result context).

## Development

Requires a current Rust stable toolchain (CI uses `dtolnay/rust-toolchain@stable`; the Docker builder image is `rust:1.89-bookworm`), Node **22+**, and Postgres **16+** with pgvector (compose pins `pgvector/pgvector:0.8.7-pg16`).

```bash
cp .env.example .env
cargo run -p suitrun -- migrate
cargo run -p suitrun -- serve
cargo run -p suitrun -- worker   # separate process
cd apps/web && npm install && npm run dev
```

Checks used in CI / local:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test -p suitrun-cli
npm run typecheck
npm run build
npm test                    # @suitrun/playwright-reporter
```

OpenAPI: [`openapi/openapi.json`](openapi/openapi.json). Regenerate client: `npm run openapi:generate`.

## Docs

| Guide | Topic |
|-------|--------|
| [Getting started](docs/getting-started.md) | First project, cases, run |
| [Deployment](docs/deployment.md) | Compose + Caddy HTTPS |
| [CI integration](docs/ci-integration.md) | Action, tokens, PR comment |
| [Import formats](docs/import-formats.md) | JUnit / Playwright mapping |
| [Triage](docs/triage.md) | Clusters, labels, quarantine |
| [Local AI](docs/local-ai.md) | Ollama / `SUITRUN_AI_*` |
| [MCP](docs/mcp.md) | Agent tools + scopes |
| [Agent skills](docs/agents/) | Cursor / Claude helpers |
| [Draft case](docs/draft-case.md) | `POST /ai/draft-case` |
| [PR test selection](docs/pr-test-selection.md) | `recommend` (report only) |
| [Visual triage](docs/visual-triage.md) | Baseline / actual diff |
| [Triage evaluation](docs/triage-evaluation.md) | Gold set + shadow mode |
| [SAML / OIDC](docs/saml-oidc.md) | SSO |
| [Backup / restore](docs/backup-restore.md) | Postgres + attachments |
| [Webhooks](docs/webhooks.md) | HMAC outbound hooks |

## License

[Apache License 2.0](LICENSE). Clean-room implementation. No TestLink or TestRail code, assets, or branding.
