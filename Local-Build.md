# Install

Node v8.1.2 **required**

Install packages

```
npm install
```

# Build & Hot Reload

1. If you have changed any API YAML files, delete the `build-ngindox` and `build-swagger` folders.

1. Run `make build-api`

2. Run `npm run dev` (scripts require Node version to be 8.1.2 exactly - higher versions do not work)

     Environment Variables

     - `GIT_BRANCH` (String) Specifies a branch to point contribute link to on docs.

3. Go to `localhost:3000`

Changes made to files in `./pages` will trigger a rebuild

# Testing Changes to documentation for an unreleased version of DC/OS

Pages in the `pages/` directory are included in the built documentation.
Pages for the current unreleased version of DC/OS are in their own top-level directory.
At the time of writing, this means that the repository looks like the following:

```
1.11/
pages/1.10/
pages/1.9/
pages/1.8/
```

To test changes to 1.11, copy the `1.11` directory to `pages`, and then rebuild the documentation:

```sh
cp -r 1.11 pages
rm -rf build-ngindox/ build-swagger/
make build-api
npm run dev
```