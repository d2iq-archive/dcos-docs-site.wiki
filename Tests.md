# Tests

## Build Validation

Run `make docker-production-build-test`

This will validate a Docker image has successfully been built.

## Link Validation

Ensure a container is running with the latest image.

Run `make docker-production-up-link-test`

This will run [Html Proofer](https://github.com/gjtorikian/html-proofer) on the container and will
output any broken links in the built html.