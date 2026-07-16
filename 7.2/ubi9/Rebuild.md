# Redis 7.2.11 — UBI9 Image Rebuild

This directory contains the artifacts to build Redis 7.2.11 on a Red Hat UBI 9 base image.

## Built image

| Property | Value |
|----------|-------|
| **Registry** | `us.icr.io` |
| **Image** | `us.icr.io/redis/redis:7.2.11-ubi9` |
| **Manifest list SHA** | `sha256:be0d57324d3eaffc8b4d673933dafdfe1faee038f3d27fe9baa04cd405334647` |
| **Image config SHA** | `sha256:501da125fac85e1a473a18be4dada0f1000afbe0a7e97f92499e9e816bbde08a` |
| **Platform** | `linux/amd64` |
| **Base image** | `registry.access.redhat.com/ubi9/ubi:9.8-1782841664` |
| **Redis version** | `7.2.11` |


## Directory layout

```
7.2/ubi9/
├── Dockerfile.ubi9        # UBI9-specific Dockerfile
├── docker-entrypoint.sh   # Container entrypoint script
├── Makefile               # Build automation (see below)
└── Rebuild.md             # This file
```

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Docker | ≥ 23.x | Must have the `buildx` plugin available (`docker buildx version`) |
| GNU Make | any | Used to invoke the Makefile targets |

## Required environment variables

Set these before running any `make` target:

| Variable | Description | Example |
|----------|-------------|---------|
| `REGISTRY_NAMESPACE` | Image registry namespace / org | `myorg` |
| `REGISTRY_IMAGE` | Repository / image name | `redis` |
| `REGISTRY_IMAGE_TAG_SHORT` | Tag to apply to the built image | `7.2.11-ubi9` |

```bash
export REGISTRY_NAMESPACE=myorg
export REGISTRY_IMAGE=redis
export REGISTRY_IMAGE_TAG_SHORT=7.2.11-ubi9
```

## Building the image

### Using Make (recommended)

Run from the `7.2/ubi9/` directory:

```bash
make docker-build
```

`TARGETARCH` and `TARGETOS` default to `amd64` and `linux` respectively and can be
overridden on the command line:

```bash
# Default (linux/amd64)
make docker-build

# Override to arm64
make docker-build TARGETARCH=arm64

# Override both
make docker-build TARGETOS=linux TARGETARCH=arm64
```

The `docker-build` target will:
1. Print a `[INFO]` banner with the Docker command about to run.
2. Echo the full `docker buildx build` command for reference.
3. Execute the build against `Dockerfile.ubi9` with the resolved platform args.
4. Print an `[OK]` banner on success.

### Running without Make

```bash
docker buildx build \
  -f Dockerfile.ubi9 \
  --build-arg TARGETARCH=amd64 \
  --build-arg TARGETOS=linux \
  -t us.icr.io/${REGISTRY_NAMESPACE}/${REGISTRY_IMAGE}:${REGISTRY_IMAGE_TAG_SHORT} \
  .
```

## Makefile reference

```makefile
INFO  ?= echo [INFO]
OK    ?= echo [OK]
DOCKER ?= docker

TARGETARCH ?= amd64
TARGETOS   ?= linux

# Pass --no-cache to force a clean build (override with DOCKER_BUILD_OPTS= to re-enable caching)
DOCKER_BUILD_OPTS ?= --no-cache

# Required — must be set in the environment or on the make command line
REGISTRY_NAMESPACE       ?=
REGISTRY_IMAGE           ?=
REGISTRY_IMAGE_TAG_SHORT ?=

.PHONY: docker-build
docker-build:
ifndef REGISTRY_NAMESPACE
	$(error REGISTRY_NAMESPACE is not set. Example: make docker-build REGISTRY_NAMESPACE=myorg)
endif
ifndef REGISTRY_IMAGE
	$(error REGISTRY_IMAGE is not set. Example: make docker-build REGISTRY_IMAGE=redis)
endif
ifndef REGISTRY_IMAGE_TAG_SHORT
	$(error REGISTRY_IMAGE_TAG_SHORT is not set. Example: make docker-build REGISTRY_IMAGE_TAG_SHORT=7.2.11-ubi9)
endif
	@$(INFO) $(DOCKER) build
	echo $(DOCKER) buildx build $(DOCKER_BUILD_OPTS) -f Dockerfile.ubi9 --build-arg TARGETARCH=$(TARGETARCH) --build-arg TARGETOS=$(TARGETOS) -t us.icr.io/$(REGISTRY_NAMESPACE)/$(REGISTRY_IMAGE):$(REGISTRY_IMAGE_TAG_SHORT) .
	$(DOCKER) buildx build $(DOCKER_BUILD_OPTS) -f Dockerfile.ubi9 --build-arg TARGETARCH=$(TARGETARCH) --build-arg TARGETOS=$(TARGETOS) -t us.icr.io/$(REGISTRY_NAMESPACE)/$(REGISTRY_IMAGE):$(REGISTRY_IMAGE_TAG_SHORT) .
	@$(OK) $(DOCKER) build
```

## Notable differences from the Alpine image

| Aspect | Alpine (`7.2/alpine/`) | UBI9 (`7.2/ubi9/`) |
|--------|------------------------|---------------------|
| Base image | `alpine:3.21` | `registry.access.redhat.com/ubi9/ubi:9.8-1782841664` |
| Package manager | `apk` | `dnf` |
| User creation | `addgroup` / `adduser` | `groupadd` / `useradd` |
| Arch detection | `apk --print-arch` + `dpkg-architecture` | `uname -m` |
| Runtime dep capture | `scanelf` virtual package | `dnf remove` build-only packages |
| Supported arches | x86\_64, aarch64, armhf, x86, ppc64le, riscv64, s390x, armv7 | x86\_64, aarch64, ppc64le, s390x |
