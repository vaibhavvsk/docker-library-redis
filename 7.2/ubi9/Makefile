INFO  ?= echo [INFO]
OK    ?= echo [OK]
DOCKER ?= docker

TARGETARCH ?= amd64
TARGETOS   ?= linux

# Pass --no-cache to force a clean build (override with DOCKER_BUILD_OPTS= to re-enable caching)
DOCKER_BUILD_OPTS ?= --no-cache

# Required — must be set in the environment or on the make command line
REGISTRY_NAMESPACE       ?= redis
REGISTRY_IMAGE           ?= redis
REGISTRY_IMAGE_TAG_SHORT ?= 7.2.11-ubi9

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
