---
type: Concept
title: Version Tracking & Change Detection
description: Document the version tracking and change detection logic that determines when builds run. Covers base image digest comparison, SOPS/age release comparison, and the decision logic for forced vs. skipped builds.
tags: [version-tracking, change-detection, ci-cd, build, sops, age]
sources:
  - id: openwiki-source-7a80b79a6fb3618cbfab08a2
    resource: repo://.github/workflows/build.yml
verified:
  - by: openwiki/0.9.0
    at: 2026-12-11T21:49:24.795Z
generated: { by: "openwiki/0.9.0", at: "2026-12-11T21:49:24.795Z" }
---

# Version Tracking & Change Detection

This page documents the version tracking and change detection logic that determines when builds run for the `komodo-periphery-sops-age` image. The logic compares currently published versions against newly resolved versions and decides whether a rebuild is necessary.

## Change Detection Rules

A rebuild is triggered when any of the following conditions are met:

| Check | Condition | Action |
|-------|-----------|--------|
| **Base image digest** | `CURRENT_BASE_DIGEST != BASE_DIGEST` | Rebuild |
| **SOPS version** | `CURRENT_SOPS_VERSION != SOPS_VERSION` | Rebuild |
| **age version** | `CURRENT_AGE_VERSION != AGE_VERSION` | Rebuild |

> **Note:** If `CURRENT_BASE_DIGEST` is empty (no prior published image), the comparison also triggers a rebuild.

## Current vs. Selected Version Comparison

The workflow maintains a persistent comparison between what was previously published and what is being selected in the current run:

### Base Image
- **Resolved:** `BASE_DIGEST` = `crane digest ghcr.io/moghtech/komodo-periphery:2`, `BASE_VERSION` = resolved `x.y.z` tag matching the digest
- **Current:** Read from OCI labels of the previously published image at `ghcr.io/smoochy/komodo-periphery-sops-age:<major>`
- **Comparison:** `CURRENT_BASE_DIGEST` vs `BASE_DIGEST`

### SOPS
- **Selected:** Latest release tag from `getsops/sops`, stripped of `v` prefix (e.g., `3.8.1`)
- **Current:** Read from OCI label `org.opencontainers.image.sops.version` of the previously published image
- **Comparison:** `CURRENT_SOPS_VERSION` vs `SOPS_VERSION`

### age
- **Selected:** Latest release tag from `FiloSottile/age`, stripped of `v` prefix (e.g., `1.2.0`)
- **Current:** Read from OCI label `org.opencontainers.image.age.version` of the previously published image
- **Comparison:** `CURRENT_AGE_VERSION` vs `AGE_VERSION`

## Forced vs. Skipped Build Decision

The final build decision combines upstream change detection with event-specific forced-build conditions:

### Change-Driven Rebuild
If any of the three change detection rules above evaluate to true, the build proceeds regardless of the triggering event.

### Forced Build Conditions
A build is forced regardless of upstream changes under these conditions:

| Event | Condition |
|-------|-----------|
| `workflow_dispatch` | `inputs.force == "true"` |
| `pull_request` | `image_inputs_changed == true` OR `workflow_changed == true` |
| `push` | `image_inputs_changed == true` |

> **Note on `push`:** A workflow-only change (`workflow_changed == true` but `image_inputs_changed == false`) does **not** force a build unless upstream (base/SOPS/age) changes are also detected. This prevents unnecessary rebuilds when only CI configuration changes.

### Final Decision Logic
```bash
if [ "$FORCED" = "true" ] || [ "$CHANGED" = "true" ]; then
  echo "do_build=true"
else
  echo "do_build=false"
  reasons+=("No upstream changes detected (base/SOPS/age unchanged)")
fi
```

## Change Detection Implementation (build.yml `decide` step)

The `decide` step (build.yml line 122) performs the following comparisons:

1. **Base image digest check:**
   ```bash
   if [ -z "$CURRENT_BASE_DIGEST" ] || [ "$CURRENT_BASE_DIGEST" != "$BASE_DIGEST" ]; then
     CHANGED=true
     reasons+=("komodo-periphery base changed: ${CURRENT_BASE_DIGEST:-(none)} -> ${BASE_DIGEST}")
   fi
   ```

2. **SOPS version check:**
   ```bash
   if [ "$CURRENT_SOPS_VERSION" != "$SOPS_VERSION" ]; then
     CHANGED=true
     reasons+=("SOPS updated: ${CURRENT_SOPS_VERSION:-(none)} -> ${SOPS_VERSION} ([release notes](${SOPS_RELEASE_URL}))")
   fi
   ```

3. **age version check:**
   ```bash
   if [ "$CURRENT_AGE_VERSION" != "$AGE_VERSION" ]; then
     CHANGED=true
     reasons+=("age updated: ${CURRENT_AGE_VERSION:-(none)} -> ${AGE_VERSION} ([release notes](${AGE_RELEASE_URL}))")
   fi
   ```

### Line references (build.yml)

| Item | Line(s) |
|------|---------|
| `decide` step entrypoint | L122 |
| `BASE_DIGEST` resolved via `crane digest` | L144 |
| `SOPS_TAG` / `AGE_TAG` resolved via GitHub API | L192-L193 |
| `SOPS_VERSION` / `AGE_VERSION` (strip `v`) | L195-L196 |
| `CURRENT_BASE_DIGEST`, `CURRENT_BASE_VERSION`, `CURRENT_SOPS_VERSION`, `CURRENT_AGE_VERSION` read from published image OCI labels | L217-L220 |
| `FORCED` conditions (workflow_dispatch / pull_request / push) | L229-L237 |
| Push workflow-only-change note | L269 |
| Base digest comparison | L277-L280 |
| SOPS version comparison | L281-L282 |
| age version comparison | L286-L287 |
| Final `do_build` decision | L290-L293 |

## Relationships

- **Depends on** → [Build System](../architecture/build-system.md) for the full workflow implementation
- **Informed by** → [Architecture Overview](../architecture/overview.md) for component design context
- **Enables** → [Multi-Architecture Building](../concepts/multi-arch.md) by ensuring versions are tracked across platforms
- **Implemented by** → `.github/workflows/build.yml` for the actual change detection and build decision logic

## Claims

- **Claim: change-detection-base-digest**  
  Statement: A rebuild is triggered when the current base image digest (CURRENT_BASE_DIGEST) differs from the newly resolved base image digest (BASE_DIGEST), or when CURRENT_BASE_DIGEST is empty (no prior published image exists).  
  Evidence: `repo://.github/workflows/build.yml#L144`, `repo://.github/workflows/build.yml#L217-L218`, `repo://.github/workflows/build.yml#L277-L280`

- **Claim: change-detection-sops-version**  
  Statement: A rebuild is triggered when the current SOPS version (CURRENT_SOPS_VERSION) differs from the newly resolved SOPS version (SOPS_VERSION).  
  Evidence: `repo://.github/workflows/build.yml#L192-L196`, `repo://.github/workflows/build.yml#L219`, `repo://.github/workflows/build.yml#L281-L282`

- **Claim: change-detection-age-version**  
  Statement: A rebuild is triggered when the current age version (CURRENT_AGE_VERSION) differs from the newly resolved age version (AGE_VERSION).  
  Evidence: `repo://.github/workflows/build.yml#L192-L196`, `repo://.github/workflows/build.yml#L220`, `repo://.github/workflows/build.yml#L286-L287`

- **Claim: forced-build-decision**  
  Statement: The final build decision follows: if FORCED is "true" OR CHANGED is "true", then do_build="true"; otherwise do_build="false" with a reason noting no upstream changes detected.  
  Evidence: `repo://.github/workflows/build.yml#L290-L293`

- **Claim: forced-build-conditions**  
  Statement: The FORCED variable is set to "true" for workflow_dispatch with inputs.force="true", for pull_request when image_inputs_changed or workflow_changed is true, and for push when image_inputs_changed is true.  
  Evidence: `repo://.github/workflows/build.yml#L229-L237`

- **Claim: change-detection-push-no-force**  
  Statement: On push events, a workflow-only change (workflow_changed == true but image_inputs_changed == false) does not force a build unless upstream changes (base/SOPS/age) are also detected.  
  Evidence: `repo://.github/workflows/build.yml#L261-L271`

- **Claim: version-comparison-base**  
  Statement: The current base image digest (CURRENT_BASE_DIGEST) is read from OCI label org.opencontainers.image.base.digest of the previously published image, and compared against the freshly resolved BASE_DIGEST to determine upstream changes.  
  Evidence: `repo://.github/workflows/build.yml#L217-L218`, `repo://.github/workflows/build.yml#L277-L280`

- **Claim: version-comparison-sops-age**  
  Statement: The current SOPS and age versions are read from their respective OCI labels (org.opencontainers.image.sops.version and org.opencontainers.image.age.version) of the previously published image.  
  Evidence: `repo://.github/workflows/build.yml#L219-L220`
