---
type: Concept
title: Multi-Architecture Building
description: Document the multi-architecture build strategy supporting linux/amd64 and linux/arm64 platforms. Covers architecture mapping, QEMU emulation, and single manifest list publishing.
tags: [architecture, multi-arch, docker, buildx, qemu]
sources:
  - id: openwiki-source-7a80b79a6fb3618cbfab08a2
    resource: repo://.github/workflows/build.yml
  - id: openwiki-source-bb1ebe868e35e9e500714501
    resource: repo://Dockerfile
verified:
  - by: openwiki/0.9.0
    at: 2026-12-11T21:49:24.795Z
generated: { by: "openwiki/0.9.0", at: "2026-12-11T21:49:24.795Z" }
---
# Multi-Architecture Building

This page documents the multi-architecture build strategy for the **komodo-periphery-sops-age** Docker image, supporting `linux/amd64` and `linux/arm64` platforms.

## Architecture Mapping

The build maps target architectures to the appropriate binary architectures for SOPS and age:

| Target Arch | SOPS arch | age arch |
|-------------|-----------|----------|
| `amd64` | `amd64` | `amd64` |
| `arm64` | `arm64` | `arm64` |

**Claim: Architecture mapping is deterministic per target platform**
- Statement: For target `linux/amd64`, SOPS and age binaries are downloaded as `amd64` variants; for `linux/arm64`, they are downloaded as `arm64` variants. The mapping is `amd64→sops/age amd64, arm64→sops/age arm64`.
- Evidence: 
  - `repo://Dockerfile#L17` — `ARG TARGETARCH` build argument
  - `repo://Dockerfile#L23-L29` — the `case` statement sets `sops_arch` and `age_arch` based on `TARGETARCH`
  - `repo://.github/workflows/build.yml#L341` — platforms declaration `linux/amd64,linux/arm64`

## Buildx and QEMU

[docker/build-push-action](https://github.com/docker/build-push-action) with Buildx handles cross-compilation via QEMU emulation. The workflow sets up QEMU and Buildx before building, then declares:

```
Platforms: linux/amd64,linux/arm64
```

**Claim: Buildx uses QEMU for cross-compilation**
- Statement: `docker/build-push-action` with Buildx handles cross-compilation between `linux/amd64` and `linux/arm64` using QEMU emulation. `docker/setup-qemu-action` and `docker/setup-buildx-action` are configured as separate workflow steps; no separate emulation layer is required in the Dockerfile.
- Evidence: 
  - `repo://.github/workflows/build.yml#L88` — `Set up QEMU` step uses `docker/setup-qemu-action@v4`
  - `repo://.github/workflows/build.yml#L91` — `Set up Buildx` step uses `docker/setup-buildx-action@v4`
  - `repo://.github/workflows/build.yml#L341` — `platforms: linux/amd64,linux/arm64` passed to build-push-action

## Dockerfile Architecture Handling

The Dockerfile receives `TARGETARCH` as a build argument and uses a `case` statement to set the appropriate architecture variables for binary downloads:

```dockerfile
ARG TARGETARCH
...
RUN set -eux; \
    arch="${TARGETARCH:-amd64}"; \
    case "$arch" in \
    amd64) sops_arch="amd64"; age_arch="amd64" ;; \
    arm64) sops_arch="arm64"; age_arch="arm64" ;; \
    *) echo "Unsupported TARGETARCH: $arch"; exit 1 ;; \
    esac; \
```

**Claim: Dockerfile architecture case statement correctly maps TARGETARCH**
- Statement: The Dockerfile `case` statement on `TARGETARCH` sets `sops_arch` and `age_arch` to match the target, producing `linux/amd64` binaries for `amd64` target and `linux/arm64` binaries for `arm64` target. Unsupported architectures cause the build to exit with code 1.
- Evidence: 
  - `repo://Dockerfile#L23-L29` — exact `case` statement with `amd64`/`arm64` branches and `*)` unsupported branch

## Platforms Supported

- `linux/amd64` - x86_64 architecture
- `linux/arm64` - AArch64 / ARM64 architecture

**Claim: Supported platforms are exactly linux/amd64 and linux/arm64**
- Statement: The multi-architecture build explicitly supports exactly two platforms: `linux/amd64` and `linux/arm64`. No other platforms are configured or tested. The Dockerfile exits on any unsupported `TARGETARCH`.
- Evidence: 
  - `repo://.github/workflows/build.yml#L341` — `platforms: linux/amd64,linux/arm64`
  - `repo://Dockerfile#L28` — `*)` branch echoes "Unsupported TARGETARCH" and exits with code 1

## Single Manifest List

Per tag, a single OCI manifest list is published that references the appropriate platform-specific manifests. This allows consumers to pull the image using the tag and receive the correct platform variant based on their runtime architecture.

**Claim: Single manifest list published per tag**
- Statement: For each tag (major, minor, patch), a single OCI manifest list is published to the container registry. The manifest list contains references to the platform-specific image manifests (`linux/amd64` and `linux/arm64`). Consumers pulling by tag receive the correct variant for their architecture.
- Evidence: 
  - `repo://.github/workflows/build.yml#L330-L333` — `Tags` from `docker/metadata-action` applied to the manifest list output
  - `repo://.github/workflows/build.yml#L341` — `platforms: linux/amd64,linux/arm64` causes build-push-action to generate a multi-arch manifest list

## Relationships

- **Depends on** → [Architecture Overview](../architecture/overview.md) for high-level design context
- **Implemented by** → [Dockerfile Reference](../architecture/dockerfile.md) for line-by-line binary download logic
- **Configured by** → [Build System](../architecture/build-system.md) for workflow-level platform configuration and publishing
