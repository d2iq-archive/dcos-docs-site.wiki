# Build Validation

Run `make docker-build-site-test`

Validates a site Docker image has successfully built.

Run `make docker-build-pdf-test`

Validates a pdf Docker image has successfully built.

# Link Validation

This will run [Html Proofer](https://github.com/gjtorikian/html-proofer) on the container and will
output any broken links from the built html.

1. Run `make docker-build-site` (Can skip if already built)

2. Run `make docker-production-up`

3. Run `make docker-test-up`