If this is your first contribution to Mesosphere's documentation, congratulations! Contributing to the documents is a great way to get started. By following these instructions you can learn more about Mesosphere DC/OS, and contribute to an OSS project right away. No expertise necessary!

This page provides instructions on how to contribute to Mesosphere DC/OS documentation which already exists. This page assumes that you are editing or changing material which is already in the documentation suite, not creating new pages from scratch. If you are creating a whole new page, you should look to the [Content](https://github.com/mesosphere/dcos-docs-site/wiki/Content) section for guidance.

The following process ensures that work is not duplicated, and that your contributions are merged and approved by the documentation team. To get started, you need a [GitHub account](https://github.com/join?source=header-home) and a [Mesosphere JIRA account](https://jira.mesosphere.com/).

- [Making your contribution](#making)
- [Styling and formatting your contribution](#styling)
- [Building and testing your content locally](#test-local)

## <a name="making"></a>Making your contribution

### Overview

1. Create a [fork](https://help.github.com/articles/fork-a-repo/) on GitHub.
1. Clone your forked repo locally (e.g. `git clone git@github.com:<your-username>/dcos-docs-site.git`).
1. Check out the `staging` branch (e.g. `git checkout staging`).
1. Create a new branch (.e.g. `git checkout -b <your-name>/<your-branch-name>`)
1. Make your changes. Please follow the guidelines in our [Content](/Content) page.
1. Commit your changes (e.g. `git commit -am "These are my changes"`).
1. Push your changes to your fork on GitHub (e.g. `git push origin <your-name>/<your-branch-name>`).
1. Submit a [pull request](https://help.github.com/articles/using-pull-requests/) to `mesosphere/dcos-docs-site`.

### Detailed

1.  Search [JIRA](https://jira.mesosphere.com/) to review the currently open issues and make sure that no one is already working on your issue. If you find an open issue that is unassigned that you want to work, you can assign it to yourself! If you don’t see an issue related to yours, [create a new issue](https://jira.mesosphere.com/secure/CreateIssue!default.jspa), select documentation as the component, and assign it to yourself.

1.  If this is your first contribution [fork](https://help.github.com/articles/fork-a-repo/) the [dcos-docs-site](https://github.com/mesosphere/dcos-docs-site) repo. (Once you’ve forked the repo, that fork stays associated with your GitHub account. If you try to fork it again GitHub will remind you that you already have a fork.)

1.  Create a local repository, or if you already have one make sure it is up to date. If this is your first contribution, go to your terminal, navigate to the directory where you keep your Git projects, and clone your fork of the [dcos-docs-site](https://github.com/mesosphere/dcos-docs-site) repo.

      ```bash
      git clone https://github.com/<your-user-name>/dcos-docs-site
      ```

1.  Check out the `staging` branch:

      ```bash
       git checkout staging
       ```

       and update it by following these [instructions](https://help.github.com/articles/syncing-a-fork/).

1.  Create a new branch of your local repository using your initials and the JIRA ticket number as the name. This way other contributors can find the JIRA issue that describes the goal of your contribution.

    ```bash
    git checkout -b <your_initials>/DCOS-<JIRA_ticket_number>
    ```

1.  Create your content.

    - In most cases you should be able to create your content within the [existing directory structure](https://github.com/mesosphere/dcos-docs-site/wiki/Content).
    - If you're not sure how to add formatting, take a look at [docs.mesosphere.com](docs.mesosphere.com) for examples.
    - Be sure you follow the style and formatting guidelines in the [Content page](/Content).
    - Don't forget to update your post's metadata, including the required metadata `title` and optional `navigationTitle` and `menuWeight`.
    

1.  When you're happy with your improvements, build a local copy of the website by following these [instructions](/Local-Build) to make sure that everything looks good, and that nothing is broken.

1.  Push your changes into the feature branch of your remote repository on github.com.

    1. First, add your changes (this gets them ready to be included in your commit).

       ```bash
       git add .
       ```

    1. Next commit the changes you made to your local branch, and add a useful message so that everyone knows what you've changed.

       ```bash
       git commit -m "Addresses issue DCOS-nnn. More useful stuff here"
       ```

    1. Finally push your changes up to your remote branch on GitHub, so that you can open a pull request.

       ```bash
       git push origin dcos-nnn
       ```

1.  Submit a [pull request](https://help.github.com/articles/using-pull-requests/) against the [dcos-docs-site](https://github.com/mesosphere/dcos-docs-site) repo.

    - Don't forget to add a link to this PR in your [JIRA issue](https://jira.mesosphere.com/).
    - Community managers or the Mesosphere docs team will test drive and validate contributions that include hands-on instructions, and they'll probably ask for improvements or modifications by commenting on your PR. If you agree with their changes make them in your local repo and repeat steps 5-7 above, or feel free to continue the discussion.


## <a name="test-local"></a>Building and testing your content locally

Follow the directions in [Local Build](https://github.com/mesosphere/dcos-docs-site/wiki/Local-Build) to build your changes on your local machine. This makes sure that your changes don't break the docs. If you find problems with your doc, edit the file. Your local build should update every time you save your changes.

