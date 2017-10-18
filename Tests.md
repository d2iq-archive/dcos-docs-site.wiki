# Build Validation

Run `make docker-build-site-test`

Validates a site Docker image has successfully built.

Run `make docker-build-pdf-test`

Validates a pdf Docker image has successfully built.

# Link Validation

Ensure both `mesosphere/dcos-docs-site` and `mesosphere/dcos-docs-pdf` Docker images were built.

Run `make docker-test-up`

This will run [Html Proofer](https://github.com/gjtorikian/html-proofer) on the container and will
output any broken links in the built html.