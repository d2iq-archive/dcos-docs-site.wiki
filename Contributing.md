# Contributing

If this is your first contribution to an open source software (OSS) project, congratulations! Contributing to the documentation is a great way to get started. By following these instructions you can learn more about DC/OS, and contribute back to an OSS project right away. No expertise necessary!

This page provides instructions on how to contribute to the Mesosphere DC/OS documentation. The process ensures that work is not duplicated, and that your contributions are merged and approved by the admins. To get started you need a [GitHub account](https://github.com/join?source=header-home) and an account on the [DC/OS JIRA](https://jira.mesosphere.com/).

- [Making your contribution](#making)
- [Styling and formatting your contribution](#styling)
- [Building and testing your content locally](#test-local)

## <a name="making"></a>Making your contribution

### Overview

1. Create a [fork](https://help.github.com/articles/fork-a-repo/).
1. Clone your forked repo locally (e.g. `git clone git@github.com:<your-username>/dcos-docs.git`).
1. Create a branch (.e.g. `git checkout -b <your-name>/<your-branch-name>`
1. Make your changes.
1. Commit your changes (e.g. `git commit -am "These are my changes"`).
1. Push your changes upstream (e.g. `git push origin <your-name>/<your-branch-name>`).
1. Submit a [pull request](https://help.github.com/articles/using-pull-requests/) to `dcos-docs`.

### Detailed

1.  Search [JIRA](https://jira.mesosphere.com/) to review the currently open issues and make sure that no one is already working on your issue. If you find an open issue that is unassigned that you want to work, you can assign it to yourself! If you don’t see an issue related to yours, [create a new issue](https://jira.mesosphere.com/secure/CreateIssue!default.jspa), select documentation as the component, and assign it to yourself.

    <img src="/images/2017-03-13_JIRA_screen_cap.png"/>

1.  If this is your first contribution [Fork](https://help.github.com/articles/fork-a-repo/) the [dcos-docs](https://github.com/dcos/dcos-docs) repo. (Once you’ve forked the repo, that fork stays associated with your GitHub account. If you try to fork it again GitHub will remind you that you already have a fork.)

1.  Create a local repository, or if you already have one make sure it is up to date.

    - If this is your first contribution, go to your terminal, navigate to the directory where you keep your Git projects, and clone your fork of the [dcos-docs-site](https://github.com/mesosphere/dcos-docs-site) repo.

      ```bash
      git clone https://github.com/<your-user-name>/dcos-docs
      ```

    - If this isn't your first contribution check out the master branch

      ```bash
       git checkout master
       ```

       and update it by following these [instructions](https://help.github.com/articles/syncing-a-fork/).

1.  Create a new branch of your local repository using your JIRA number as the name. This way other contributors can find the JIRA issue that descirbes the goal of your contribution.

    ```bash
    git checkout -b dcos-nnn
    ```

1.  Create your content.

    - In most cases you should be able to create your content within the existing directory structure.
    - If you're not sure how to add formatting, take a look at [docs.mesosphere.com](docs.mesosphere.com) for examples.
    - Be sure you follow the style and formatting guidelines in the [next section](#styling).
    - Don't forget to update your post's metadata, including the required metadata `title` and optional `navigationTitle` and `menuWeight`.
    
    The metadata should be at the very top of the post's file, and look something like this:
    
    ```
    ---
    layout: layout.pug
    navigationTitle:  Adding Agent Nodes
    title: Adding Agent Nodes
    menuWeight: 800
    excerpt:
    ---
    The rest of your document's text will go here, underneath the second set of dashes.
    ```    

1.  When you're happy with your improvements, build a local copy of the website by following these [instructions](#test-local) to make sure that everything looks good, and that nothing is broken.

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

1.  Submit a [pull request](https://help.github.com/articles/using-pull-requests/) against the [dcos-docs](https://github.com/dcos/dcos-docs) repo.

    - Don't forget to add a link to this PR in your [JIRA issue](https://jira.mesosphere.com/).
    - Community managers will test drive and validate contributions that include hands-on instructions, and they'll probably ask for improvements or modifications by commenting on your PR. If you agree with their changes make them in your local repo and repeat steps 5-7 above, or feel free to continue the discussion.

## <a name="styling"></a>Styling and formatting your contribution

- Use [GitHub-flavored markdown](https://help.github.com/enterprise/11.10.340/user/articles/github-flavored-markdown/).
- Use relative links.
  - Begin all links at the root `docs` level and include the version number subdirectory. (e.g., `/1.11/administration/sshcluster/`).
- Do not include file extensions in your link or image paths. For example, the directory `/docs/1.8/administration/` contains a file named `user-management.md`. To link to this content on the live site, you would use the following path: `/docs/1.8/administration/user-management/`.
- Each directory must contain an `index.md` file. This acts as the base-level topic for each folder in the site (required).
- The table of contents of each page is automatically generated based on the top-level headers.
  - Directory tables of contents are automatically generated based on `post_title` (or `nav_title`) and `post_excerpt` headers.
- Use active voice whenever possible.
- Use sentence-style capitalization for headings.

In addition to the above technical notes, make sure you read your doc for clarity and accuracy. Pretend you are someone else seeing your instructions for the first time, and try to follow them based only on the information you provided.

## <a name="screenshots"></a>Screenshots

- Always use a more realistic cluster name and user name. 
- For the browser window, we should stick with a standard resolution (1440x900) and be consistent with it across all screenshots, unless we are intentionally cropping in on a key area of the window. 
- For the browser window, we should strip all browser chrome, bookmarks, user-specific extensions, themes, etc. You can easily hide this without having to remove them.
- Don’t zoom in/out on your browser. This creates weird styling issues.
- Be careful of focus. For example, be careful that the browser toolbar is not the focus. This causes the viewer to assume there is a reason we are focused on the address bar.
- Crop to the pixel. If you want a clean capture of the entire browser:
    - (a) lose the browser entirely and crop to the exact bounds of the UI 
    - (b) use CMD+SHIFT+4 then hit SPACE then click the window you want to capture

## <a name="test-local"></a>Building and testing your content locally

Pick one of the below methods to build your changes, integrated with the rest of dcos.io, on your local machine. This makes sure that your changes don't break the docs or the website. If you're not sure which method you should use to build the website locally, we recommend the automated build, because it has fewer prerequisites and is more reliable. If you find problems with your doc, edit the file. Your local build should update every time you save your changes.


### Automated build
This method builds and launches a Docker container. For more information, see this [PR](https://github.com/dcos/dcos-docs/pull/532).

#### Prerequisites

Latest version of [Docker](https://docs.docker.com/engine/installation/) installed and running.

Make command installed.

#### Building

1. Visit [localhost:3000](http://localhost:3000)

#### Troubleshooting

If your build fails with an error (e.g. `npm ERR!     /website/npm-debug.log`), try deleting the `/dcos-docs/tmp` directory and re-running the `make` command.

### Manual build

#### Prerequisites

1.  [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

    -  *CentOS*

      	```bash
      	sudo yum install git
      	```

    -  *MacOS using [Homebrew](http://brew.sh/)*

      	```bash
      	brew install git
      	```

1.  Install [Node](https://docs.npmjs.com/getting-started/installing-node), and NPM.

    -  *CentOS*

      	On CentOS we need to add the epel-release repo before we can install Node and NPM

      	```bash
      	sudo yum install -y epel-release && sudo yum install -y nodejs && sudo yum install -y npm && npm update
      	```

    -  *MacOS using [Homebrew](http://brew.sh/)*

      	```bash
      	brew install -y nodejs
      	brew install npm
      	npm update
      	```

1.  nvm 8.1.2

    -  *CentOS*

      	```bash
      	curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.4/install.sh | bash
      	nvm install 8.1.2 && nvm alias default 8.1.2
      	```

    -  *MacOS*

      	```bash
      	curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.31.4/install.sh | bash
      	nvm install 8.1.2 && nvm alias default 8.1.2
      	```

1.  [Gulp](http://gulpjs.com/)

    -  *CentOS*

      	```bash
      	sudo npm install --global gulp-cli
      	```

    -  *MacOS*

      	```bash
      	npm install --global gulp-cli
      	```

#### Building

Launch the local web server to view your changes.

  ```bash
  npm run dev
  ```