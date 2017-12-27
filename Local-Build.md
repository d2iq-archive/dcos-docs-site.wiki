# Install

Node v8.1.2 **required**

Install packages

```
npm install
```

# Build & Hot Reload

1. If you have changed any API YAML files, delete the `build-ngindox` and `build-swagger` folders.

1. Run `make build-api`

2. Run `npm run dev`

     Environment Variables

     - `GIT_BRANCH` (String) Specifies a branch to point contribute link to on docs.

3. Go to `localhost:3000`

Changes made to files in `./pages` will trigger a rebuild