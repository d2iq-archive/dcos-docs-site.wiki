# Build Process

[Docker Compose](https://docs.docker.com/compose/) and a [Multi-stage Dockerfile](https://docs.docker.com/engine/userguide/eng-image/multistage-build/) are
used to build the project.

## Description

1. `docker-compose build` is called and runs on `docs` service in the production config.

2. Stage 1 in `Dockerfile` builds the Metalsmith PDF version of the site.

3. Stage 2 in `Dockerfile` renders PDFs from html generated in previous stage.

4. Stage 3 in `Dockerfile` builds the Metalsmith production site.

5. Stage 4 in `Dockerfile` copies built files from previous stages into the final NGINX based image.

## Building

1. Run `make docker-production-build`

2. Run `make docker-production-up`