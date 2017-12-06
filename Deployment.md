The dcos-docs-site is deployed to a DC/OS cluster as a Marathon app. 

Jenkins jobs are used to deploy dcos-docs-site when commits are pushed to one of the three deployment branches:

- `develop` is deployed to http://docs2-dev.mesosphere.com
- `staging` is deployed to http://docs2-staging.mesosphere.com
- `master` is deployed to http://docs2.mesosphere.com

## Developer Workflow

For developers, code should be committed to the `develop` branch. This allows for testing changes on `docs2-dev` without impacting content writers until you are sure it works. 

When the code in `develop` has been verified, the developer may promote that code to the `staging` branch using this script:

```
scripts/promote-develop-to-staging.sh
```

The above script will rebase `develop` with the changes in `staging` and force push the updates to the `develop` branch. Then the new `develop` branch changes will be rebased onto the `staging` branch. This process minimizes the impact on the content writers, but requires developers to fix their local `develop` branch after each promotion.

Use the following to fix your local branch after a promotion:

```
# Fetch the latest updated from github
git fetch origin
# Log local unpushed commits
git log HEAD ^develop
# Reset the develop branch to the latest commit on github
git reset origin/develop --hard
# Loop through your unpushed commits and cherry-pick them oldest to newest
git cherry-pick <commit-sha>
```

## Technical Writer Workflow

For writers, content should be committed to the `staging` branch. This allows for testing changes on `docs2-staging` without impacting developers or promoting to production. 

The `staging` site can also be used for user experience testing, as it's more likely to be stable than `develop` and can demonstrate new content before it's promoted to production.

When the content in `develop` has been verified, the site operator may promote the new code and content to the `master` branch using this script:

```
scripts/promote-staging-to-master.sh
```

The above script will rebase `master` with the changes in `staging` and push the updates to the `master` branch. 

*WARNING*: This process should not require a force push as long as no changes have been made to `master` that weren't promoted from `staging`.

## Fixing Master

If changes ARE accidentally made to `master`, then those changes will need to be removed from `master` and force pushed to undo them in order to allow future promotions:

**WARNING**: This is very destructive and might not do exactly what you want! Please make sure you know what these commands all do individually before using them!

```
# Fetch the latest updated from github
git fetch origin
# Find the number of commits on top of master that aren't in staging
git log master ^staging
# Undo those commits (replace 5 with the number of commits to remove)
git reset HEAD~5
# Remove the un-committed local files
git reset --hard
git clean -d -f
# Update master
git push -f origin master
```
