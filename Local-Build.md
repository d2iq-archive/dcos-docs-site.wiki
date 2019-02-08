## Building & Installing Dependencies

Node v8.1.2 **required**

Before running a local build, you will need the following dependencies installed and built

Install npm packages:

```bash
npm install
```

Build Swagger and Ngindox:

```bash
make build-api
```

## Running a Local Build

Running a local build requires Node version to be 8.1.2 exactly - higher versions do not work.

```
npm run dev
``` 

Once `webpack` has finished, go to `localhost:3000` to see the site.

Note: Changes will not be hot-reloaded if you do not use a `RENDER_PATH_PATTERN`. See below for how to use it.

## Rendering a subset of the site

If you are just working on one or two pages on the site, you can restrict rendering to just that subset. Doing this saves a lot of time on regenerating the site, allowing for faster turnaround when testing your changes.

To do this, specify a `RENDER_PATH_PATTERN` environment variable when generating the site. For example, to render only the pages under `services/myservice/1.2.3/`, you could do the following:

```
RENDER_PATH_PATTERN=services/myservice/1.2.3/** npm run dev
```

Once the site is up, you will then need to navigate directly to your rendered pages. For example, in the above case you'd want to manually go directly to `localhost:3000/services/myservice/1.2.3/`. Pages outside of the `RENDER_PATH_PATTERN` will not be available.

### Shortcut

If you are working from the latest version of the site, you can use `RPP` instead of `RENDER_PATH_PATTERN`.

## Using Docker

The following environment variables are required to be set to _anything_ to run a Docker build. Please use the following and do not change them unless you know what they do. Copy paste the following into the same terminal window that you will run the Docker commands in:

```bash
export GIT_BRANCH=git_branch; \
export ALGOLIA_UPDATE=false; \
export ALGOLIA_PROJECT_ID=algolia_project_id; \
export ALGOLIA_PUBLIC_KEY=algolia_public_key; \
export ALGOLIA_PRIVATE_KEY=algolia_private_key; \
export ALGOLIA_INDEX=algolia_index; \
export ALGOLIA_CLEAR_INDEX=false;
```

```bash
make docker-site-build
make docker-site-run
```

Then browse to `http://localhost/`, or the default port for docker. You can check what port the `dcos-docs-site` container is running on with `docker container ls`.

For extra fast building, delete directories under ./pages/ that you're not interested in:

```bash
rm -rf ./pages/services
rm -rf ./pages/1.7
rm -rf ./pages/1.8
rm -rf ./pages/1.9
make docker-site-build
make docker-site-run
```

Add and commit the specific changes you want to make.

When you're done, run `git checkout ./pages` again to get everything back.

## Testing Algolia

Before testing algolia, you will need to set the following environment variables. 

```bash
# determines if the build should update Algolia
export ALGOLIA_UPDATE=true;
# determines if the current index should be deleted before the new one is added
export ALGOLIA_CLEAR_INDEX=true;
export GIT_BRANCH=your-branch;
# determines the index to update
export ALGOLIA_INDEX=dcos-docs-site-review;
export ALGOLIA_PROJECT_ID=<get from algolia.com, ask @niartenyaw for access>;
export ALGOLIA_PUBLIC_KEY=<get from algolia.com, ask @niartenyaw for access>;
export ALGOLIA_PRIVATE_KEY=<get from algolia.com, ask @niartenyaw for access>;
```

Note: Please use the `dcos-docs-site-review` index for testing, the others are **LIVE**.

**Testing on Algolia Dashboard:**

```bash
npm run dev # this can also take a RENDER_PATH_PATTERN, if desired. Can make testing much faster.
```

Then, navigate to the `dcos-docs-site-review` index on algolia.com dashboard.

**Testing on a local site:**

Do a complete docker build (see above) with the `ALGOLIA_INDEX` environment variable set to `dcos-docs-site-review`.

**Testing on a live site:**

Force push your code to the `review` branch on github and then navigate to `docs-review.mesosphere.com` after the build completes.

## Updating Swagger or Ngindox

If you have changed any API YAML files, you will need to delete the `build-ngindox` and `build-swagger` folders:

```bash
rm -r build-swagger
rm -r build-ngindox
```

and rebuild them with:

```
make build-api
```