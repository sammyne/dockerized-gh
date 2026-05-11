# AGENTS.md

## Project

Dockerized GitHub CLI (`gh`). Packages `gh` into a minimal Alpine-based Docker image and pushes to Alibaba Cloud Container Registry (ACR).

## Structure

- `Dockerfile` — multi-arch image build (linux/amd64, linux/arm64). Uses `GH_VERSION` build arg to download the matching `gh` release binary.
- `.github/workflows/docker-publish.yml` — manual-trigger workflow. Inputs: `tag` (used as both image tag and gh version).

## CI / Workflow

- **Trigger**: `workflow_dispatch` only (manual), requires `tag` input.
- **Multi-arch**: No QEMU. AMD64 builds on `ubuntu-24.04`, ARM64 builds on native `ubuntu-24.04-arm`. Final multi-arch manifest created via `docker manifest`.
- **Job chain**: validate → build-amd64 + build-arm64 (parallel) → create-manifest.
- **Registry**: Alibaba Cloud ACR. Requires repo secrets `ACR_USERNAME` and `ACR_PASSWORD`.
- **Env vars to customize**: `REGISTRY` and `IMAGE_NAME` in the workflow file.

## Local Build (for testing)

```sh
docker buildx build --build-arg GH_VERSION=2.74.0 --platform linux/amd64 -t gh:2.74.0 .
```
