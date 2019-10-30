
# Basic editing workflow

## Set up a cloned repo if you don't have one yet.
1. Clone the `dcos-docs-site` down to your working directory. Contact your PM or EM if you need access.
1. `cd dcos-docs-site`
1. `npm install` to install node modules
1. `make build-api` to build special API tables

## Editing Workflow
1. Check out the `staging` branch (e.g. `git checkout staging`) if you aren't there yet.
1. `git pull` to fetch and merge the latest updates to staging
1. Create a new branch (.e.g. `git checkout -b <your-initials>/<your-branch-name>`)
1. Make your changes. Please follow the guidelines in our [Content](/Content) page.
1. Preview your changes by running a local build: `npm run dev`. 
1. Make sure everything, especially lists and blocks, has been formatted correctly, edit as necessary. Stop the server with ctrl-c and re-run the command for a new preview.
1. Save files and commit your changes (e.g. `git commit -a -m "These are my changes"`).
1. Push your changes to the repo on GitHub (e.g. `git push origin <your-initials>/<your-branch-name>`).
1. Follow the link or otherwise get to the Github Pull Requests page and submit your work as a PR.
1. Enter in the jira ticket for you, the ticket for the Docs Team if you have one, a summary of work performed, and acknowledge you have found all mentions of your topic across all versions it needs changing.
1. Create PR and make sure you have hooked in with the Docs Team for handoff.
1. Docs Team will do a final review and merge to Staging.

