---
type: Reference
title: Workflows Reference
description: Documents the three GitHub Actions workflows (build, OpenWiki update, Docker Hub description sync), their triggers, permissions, jobs, key operational behaviors, and secret requirements.
tags: ["github-actions", "workflows", "ci-cd", "docker", "openwiki"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-11T21:49:24.795Z
sources:
  - id: openwiki-source-7a80b79a6fb3618cbfab08a2
    resource: repo://.github/workflows/build.yml
  - id: openwiki-source-e082dc1d961398caa2e27f47
    resource: repo://.github/workflows/openwiki-update.yaml
  - id: openwiki-source-ef9220e7890ed77ce753b739
    resource: repo://.github/workflows/sync_dockerhub_description.yml
generated: { by: "openwiki/0.9.0", at: "2026-12-11T21:49:24.795Z" }
---

# Workflows Reference

This page documents the three GitHub Actions workflows in this repository, their triggers, permissions, jobs, and key operational behaviors.

## Cross-Workflow Summary

| Workflow | File | Primary Purpose | Triggers | Key Outputs |
|----------|------|-----------------|----------|-------------|
| **Build** | `.github/workflows/build.yml` | Build, version selection, upstream change detection, multi-registry publish | Push to main (Dockerfile/paths), PR to main (same paths), Daily 03:00 UTC schedule, Manual dispatch | Multi-arch Docker image (linux/amd64, linux/arm64) to GHCR + Docker Hub mirror |
| **OpenWiki Update** | `.github/workflows/openwiki-update.yaml` | Automated documentation refresh via OpenWiki | Weekly schedule (Friday 05:00 UTC, even ISO weeks only), Manual dispatch | PR with updated OpenWiki pages |
| **Docker Hub Description Sync** | `.github/workflows/sync_dockerhub_description.yml` | Sync README.dockerhub.md to Docker Hub repository description | Push to main (README.md, README.dockerhub.md, workflow file), Manual dispatch | Updated Docker Hub repository description |

Related references: [build system overview](../architecture/build-system.md), [quickstart](../quickstart.md), [image metadata](../reference/image-metadata.md).

---

## Build Workflow (`.github/workflows/build.yml`)

**Workflow name:** `Create komodo-periphery image including Mozilla SOPS and age`

### Permissions

```yaml
permissions:
  contents: read
  packages: write
```

- `contents: read` — checkout repository
- `packages: write` — push to GHCR (GitHub Container Registry)

### Triggers

| Trigger | Condition | Behavior |
|---------|-----------|----------|
| `push` to `main` | Paths: `Dockerfile*`, `.dockerignore`, `.github/workflows/build.yml` | Full build and publish |
| `pull_request` to `main` | Same paths as push | Validation build only (no push) |
| `schedule` | Daily 03:00 UTC (`00 3 * * *`) | Upstream change check |
| `workflow_dispatch` | Optional `force=true` input | Manual rebuild (force bypasses change detection) |

**Key design:** Documentation-only changes (e.g., `README.md`) do **not** trigger builds due to path filtering.

### Jobs

#### `build` (single job, runs on `ubuntu-latest`)

**Step Sequence:**

1. **Checkout** — `actions/checkout@v7` with `fetch-depth: 0` for full history
2. **Classify Local Changes** — Determines if image-relevant files changed (`image_inputs_changed`, `workflow_changed` outputs)
3. **Setup QEMU** — `docker/setup-qemu-action@v4` for multi-arch emulation
4. **Setup Buildx** — `docker/setup-buildx-action@v4` for BuildKit
5. **Login to GHCR** — `docker/login-action@v4` (skipped for external PR forks)
6. **Setup crane** — `imjasonh/setup-crane@v0.7` for registry API operations
7. **Determine Optional Registry Targets** — Computes GHCR image name; detects Docker Hub credentials (`dockerhub_enabled`, `dockerhub_image` outputs)
8. **Decide Whether to Build** — Core logic: resolves base image digest, periphery tag, SOPS/age versions; compares against published image labels; determines `do_build` and `reasons_md`
9. **Metadata** (conditional: `do_build == true`) — `docker/metadata-action@v6` generates tags (major, minor, patch) and labels
10. **Build and Push** (conditional) — `docker/build-push-action@v7` multi-arch build with build args and cache; pushes only on non-PR events
11. **Login to Docker Hub** (conditional) — If Docker Hub secrets configured
12. **Mirror Image to Docker Hub** (conditional) — Uses `crane copy` to mirror three tags from GHCR to Docker Hub
13. **Write Build Summary** (always) — Job summary with publish reason, image refs, mirror status

### Version Selection & Change Detection (Decide Step)

The `decide` step performs:

1. **Base Image Resolution** — Fetches digest of `ghcr.io/moghtech/komodo-periphery:2`
2. **Periphery Tag Resolution** — Finds `x.y.z` tag matching base digest via OCI labels or tag scanning fallback
3. **Tool Version Selection** — Queries GitHub API for latest SOPS (`getsops/sops`) and age (`FiloSottile/age`) releases
4. **Current Version Reading** — Reads labels from published image (if exists): base digest, base version, SOPS version, age version
5. **Change Detection** — Compares selected vs. current versions/digests
6. **Forced Build Logic** — `workflow_dispatch` with `force=true`, PR with local changes, push with image input changes
7. **Decision** — `do_build=true` if forced OR upstream changed; generates markdown summary

### Tagging Strategy

Three tags derived from resolved Komodo Periphery version (`x.y.z`):

- **Major:** `X` (e.g., `2`)
- **Minor:** `X.Y` (e.g., `2.1`)
- **Patch:** `X.Y.Z` (e.g., `2.1.3`)

### Multi-Registry Publishing

| Registry | Condition | Method |
|----------|-----------|--------|
| GHCR (canonical) | Always on non-PR builds | `docker/build-push-action` push |
| Docker Hub mirror | Non-PR build + Docker Hub secrets configured | `crane copy` of major/minor/patch tags |

---

## OpenWiki Update Workflow (`.github/workflows/openwiki-update.yaml`)

**Workflow name:** `OpenWiki Update`

### Permissions

```yaml
permissions:
  contents: write
  pull-requests: write
```

- `contents: write` — commit changes to the repository
- `pull-requests: write` — create pull requests

### Triggers

| Trigger | Condition | Behavior |
|---------|-----------|----------|
| `schedule` | Friday 05:00 UTC (`0 5 * * 5`) | Runs only on even ISO weeks (parity gate) |
| `workflow_dispatch` | None | Manual dispatch always runs |

### Jobs

#### `gate` — ISO week parity gate

GitHub cron cannot express "every other week," so the weekly schedule is gated here on ISO week parity:

- **Even ISO week** (`date +%V % 2 == 0`): `run=true`, proceeds to the `update` job
- **Odd ISO week**: `run=false`, skips the run with message "Odd ISO week; skipping this run."
- **Manual dispatch** (`workflow_dispatch`): always sets `run=true`, bypassing parity

#### `update` — OpenWiki documentation refresh

Runs on `ubuntu-latest`, needs `gate` with `run == 'true'`. Steps:

1. **Check out repository** — `actions/checkout@v7` with `persist-credentials: true`
2. **Set up Node.js** — `actions/setup-node@v7`, node-version `26`
3. **Install OpenWiki** — `npm install --global openwiki`
4. **Pick candidate models from openrouter-model-list** — Fetches `models-openwiki.json` from `smoochy/openrouter-model-list`, keeps every `sanity_ok` model as a fallback candidate, exports them as `OPENWIKI_MODEL_IDS`
5. **Run OpenWiki** — Iterates through candidate models; on each, runs `openwiki code --update --print`. Falls through to the next candidate on failure (free models may return empty responses under load). Exits 1 only if all candidates fail.
   - `OPENWIKI_TELEMETRY_DISABLED=1`
   - `OPENWIKI_PROVIDER=openrouter`, `OPENROUTER_API_KEY` from secret
   - `OPENWIKI_PROVIDER_RETRY_ATTEMPTS=10` (retry through 429s)
   - `LANGSMITH_ENDPOINT=https://eu.api.smith.langchain.com` (EU region endpoint to avoid 403 retries on US ingest API)
   - `LANGSMITH_API_KEY`, `LANGCHAIN_PROJECT=openwiki`, `LANGCHAIN_TRACING_V2=true` from secrets/vars
6. **Create OpenWiki update pull request** — `peter-evains/create-pull-request@v8`
   - Branch: `openwiki/update`
   - Commit message: `docs: update OpenWiki`
   - Title: `docs: update OpenWiki`
   - Adds paths: `openwiki`, `CLAUDE.md`

---

## Docker Hub Description Sync Workflow (`.github/workflows/sync_dockerhub_description.yml`)

**Workflow name:** `Sync Docker Hub description`

### Permissions

```yaml
permissions:
  contents: read
```

- `contents: read` — checkout repository

### Triggers

| Trigger | Condition | Behavior |
|---------|-----------|----------|
| `push` to `main` | Paths: `README.md`, `README.dockerhub.md`, `.github/workflows/sync_dockerhub_description.yml` | Sync description if secrets configured |
| `workflow_dispatch` | None | Manual sync |

### Jobs

#### `sync` (single job, runs on `ubuntu-latest`)

1. **Checkout** — `actions/checkout@v7`
2. **Check Docker Hub secrets** — Evaluates `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets plus optional `DOCKERHUB_REPOSITORY` variable; outputs `enabled=true/false` and resolved `repository`
3. **Update Docker Hub description** (conditional: `enabled == true`) — `peter-evains/dockerhub-description@v5` using `README.dockerhub.md` as the readme source, with short description and URL completion enabled
4. **Write summary** (always) — Reports sync completion or skip reason (missing secrets)

---

## Secret Requirements Summary

| Workflow | Required Secrets / Vars | Purpose |
|----------|------------------------|---------|
| **Build** | `GITHUB_TOKEN` (implicit), `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` (optional), `DOCKERHUB_REPOSITORY` (optional var) | GHCR login via `GITHUB_TOKEN`; Docker Hub mirror only when username+token present |
| **OpenWiki Update** | `OPENROUTER_API_KEY`, `LANGSMITH_API_KEY` | OpenRouter model access and LangSmith EU tracing |
| **Docker Hub Description Sync** | `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` (optional); `DOCKERHUB_REPOSITORY` (optional var) | Authenticate to Docker Hub to update repository description; sync skipped entirely when credentials absent |
