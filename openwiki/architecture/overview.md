---
type: Architecture
title: Architecture Overview
description: High-level architecture of the komodo-periphery-sops-age Docker image, covering base image dependency, SOPS and age installation flow, multi-arch build support, OCI label strategy, and build-time version selection driven by GitHub Actions.
tags: [architecture, docker, komodo, sops, age, oci-labels]
sources:
  - id: openwiki-source-7a80b79a6fb3618cbfab08a2
    resource: repo://.github/workflows/build.yml
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
generated: { by: "openwiki/0.9.0", at: "2026-12-11T21:49:24.795Z" }
verified:
  - by: openwiki/0.9.0
    at: 2026-12-11T21:49:24.795Z
---

# Architecture Overview

This page describes the high-level architecture of the **komodo-periphery-sops-age** Docker image.

## Component Diagram

```mermaid
flowchart TD
    Base[ghcr.io/moghtech/komodo-periphery:2] --> Image[komodo-periphery-sops-age]
    SOPS[getsops/sops releases] --> Image
    Age[FiloSottile/age releases] --> Image
    Image --> GHCR[ghcr.io/smoochy/komodo-periphery-sops-age]
    Image --> DockerHub[docker.io/smoochy84/komodo-periphery-sops-age]
    Image --> Labels[OCI Labels: versions, digests]
```

## Core Design

### Base Image Dependency
- **Source:** `ghcr.io/moghtech/komodo-periphery:2` (major channel 2)
- **Purpose:** Provides the Komodo Periphery runtime environment
- **Version Resolution:** The workflow resolves the exact `x.y.z` tag matching the base image's current digest
- **Correlation:** Base image digest and version are recorded in OCI labels on the built image

### Tool Installation Flow
The Dockerfile installs two independent toolchains:

1. **SOPS** (Secrets OPerationS)
   - Downloaded from `getsops/sops` GitHub releases
   - Single binary: `sops`
   - Installed to `/usr/local/bin/sops`

2. **age** (Modern encryption)
   - Downloaded from `FiloSottile/age` GitHub releases
   - Tarball contains: `age` and `age-keygen`
   - Both installed to `/usr/local/bin/`

Package dependencies (`ca-certificates`, `curl`, `tar`) are installed via `apk` (Alpine) or `apt-get` (Debian/Ubuntu) depending on what the base image provides.

### Multi-Architecture Support
- **Platforms:** `linux/amd64`, `linux/arm64`
- **Architecture Mapping:**
  - `amd64` → SOPS: `amd64`, age: `amd64`
  - `arm64` → SOPS: `arm64`, age: `arm64`
- **Buildx** handles cross-compilation via QEMU
- Single manifest list published per tag
- The Dockerfile uses `ARG TARGETARCH` with a `case` statement to select the correct binary variant for each platform; unsupported architectures fail the build.

### OCI Label Strategy
The image exposes version metadata via standard OCI labels. Labels come from two sources: the Dockerfile `LABEL` instructions and additional labels supplied by the build workflow via `docker/build-push-action`.

| Label | Source | Purpose |
|-------|--------|---------|
| `org.opencontainers.image.version` | Build workflow | Image version (periphery tag x.y.z) |
| `org.opencontainers.image.base.name` | Dockerfile / workflow | Base image reference |
| `org.opencontainers.image.base.tag` | Build workflow | Base image tag (x.y.z) |
| `org.opencontainers.image.base.digest` | Build workflow | Resolved base image digest |
| `org.opencontainers.image.base.version` | Dockerfile / workflow | Base image version |
| `org.opencontainers.image.sops.version` | Dockerfile / workflow | SOPS version |
| `org.opencontainers.image.age.version` | Dockerfile / workflow | age version |
| `org.opencontainers.image.description` | Build workflow | Human-readable description |

Dockerfile `LABEL` instructions set `base.name`, `base.version`, `base.digest`, `sops.version`, and `age.version` from build args. The workflow additionally sets `org.opencontainers.image.version`, `base.tag`, and `description` via the `labels` parameter of `docker/build-push-action`.

### Build-Time Version Selection

**Critical:** The Dockerfile does **not** decide versions. The workflow (`.github/workflows/build.yml`) selects versions and passes them as build args:

- `SOPS_VERSION` - Latest release from `getsops/sops`
- `AGE_VERSION` - Latest release from `FiloSottile/age`
- `BASE_DIGEST` - Current digest of `ghcr.io/moghtech/komodo-periphery:2`
- `BASE_VERSION` - Resolved `x.y.z` tag for that digest

The workflow resolves the base image digest with `crane digest`, matches it to a periphery `x.y.z` tag, fetches the latest SOPS and age release tags from the GitHub API, then compares against labels on the currently published image to decide whether a rebuild is needed.

This separation allows the workflow to implement change detection and skip builds when versions haven't changed.

### Runtime Verification

The Dockerfile's installation `RUN` step ends with version checks:
```dockerfile
sops --version --check-for-updates
age --version
```

These run inside the same `RUN` block that downloads and installs the binaries (not on separate lines after `LABEL`), ensuring the binaries are executable and reporting versions at build time.

## Relationships

- **Depends on** → [Build System](build-system.md) for version selection and publish logic
- **Implemented by** → [Dockerfile](dockerfile.md) for image construction
- **Exposes** → [Image Metadata](../reference/image-metadata.md) for tag/label details
- **Consumed by** → [Usage](../usage/overview.md) for pull/run examples

## Change Guidance

| Change | Where to Start |
|--------|----------------|
| Modify base image channel | `.github/workflows/build.yml` (`BASE` constant in the decide step) |
| Add/remove installed tools | `Dockerfile` RUN steps |
| Change supported architectures | `.github/workflows/build.yml` (`platforms: linux/amd64,linux/arm64`) and Dockerfile `TARGETARCH` case statement |
| Modify OCI labels | `.github/workflows/build.yml` (`labels` section of build-push-action) and Dockerfile `LABEL` instructions |
