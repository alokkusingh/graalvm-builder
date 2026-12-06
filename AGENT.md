# Agent Guide

## Scope
- This repository builds GraalVM CE container images for ARM64, with separate Java 17 and Java 21 Dockerfiles.
- `README.md` documents the supported image variants and build arguments.

## Development
- Keep `Dockerfile.ol8-java17` and `Dockerfile.ol8-java21` aligned where their shared setup should match, while preserving each JDK/GraalVM version.
- Validate Dockerfile changes with an ARM64 `docker buildx build` for the affected file when a build is requested and the environment supports it.
- Do not push images, change published tags, or alter remote build artifacts unless explicitly asked.
- There is no conventional unit-test suite in this repository.