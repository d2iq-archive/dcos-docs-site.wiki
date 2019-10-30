Thanks for contributing to our documentation! Whether you're contributing to the Mesosphere DC/OS documentation, or writing docs for a new service guide, here are some guidelines and best practices we'd like you to follow.

**NOTE:** These instructions are intended for contributors who are writing entire document sets, either for a new service or a new version of an existing set of documents like DC/OS. If, instead, you wish to fix one page or a couple of pages of an existing set, it is easier to use the "Contribute" or "Feedback" buttons found at the top of every page of our documents. This will allow you to open a JIRA ticket, or even edit the documents on Github.

# Structure
When a new version of DC/OS or a service package is released, we **clone the previous version** and make the required changes to the clone. Thus, version 1.0 will be cloned and named version 1.1, and the pages in that directory will be edited. The pages in folder 1.0 will remain the same. This maintains consistency from one version to the next.

<a name="dcos-directory"></a>

![/img/1-12-directory.png](img/1-12-directory.png)

Figure 1. Typical DC/OS directory structure

<a name="spark-directory"></a>

![/img/spark-directory.png](img/spark-directory.png)

Figure 2. Typical service directory structure

Directories and folders are always named in lowercase. In each folder, there should only be one main file named `index.md`. This mimics the URL path and keeps everything relative and simple.

All documentation goes under the `/pages/` directory, which is divided into individual DC/OS releases (1.11, 1.12, etc.) and the services (Spark, Cassandra, etc.). 

### Example
DC/OS versions will be found under the `/pages/` directory:

```
/pages/
  /1.11/
    administering-clusters
      index.md
      /backup-and-restore
        index.md
   ...
   index.md
  /1.10/
    administering-clusters
      index.md
      /backup-and-restore
        index.md
   ...
   index.md
```
The service docs will be found in the `/pages/services/` directory:
```
/pages/services/
    /spark/
      1.0
         install
            index.md         
         overview
           index.md
        ...
        index.md
      2.0
         install
           index.md
        ... 
        index.md
    data.yml
    index.md
```
## Outside the version folder
Images are stored in their own folders under individual versions; see the [Images](#images) section below for details. Files which include "boilerplate" or generic material go in the /include/ folder, which is discussed here.
# What to include

There are certain folders we expect to see in every document set. Others are optional, and may be left out if inappropriate for your topic.

## Required
We **must** have these pages:

- **Release Notes** - For this version ONLY

- **Overview** - This section should be an overview of the service from a higher-level, more conceptual, viewpoint. (What does the service enable users to accomplish, in general in the context of DC/OS? How does such functionality fit in with what users are already doing, in general?)

- **Getting Started** - This section (sometimes also referred to as a “Quickstart” or “Quick Start Guide” in our documentation) should consist of a **simple** set of instructions designed to let the user most easily “test-drive” the service. Pre-installation: Sometimes certain versions of DC/OS are necessary for the service, sometimes certain microservices are necessary, and so on. )

- **Operations** - This section contains the various categories relevant to operating the service. 

  -  **Planning** - What sorts of considerations or preparations need to be made? In this subsection, please note anything that the user should pay necessary or special attention to when planning an implementation of the service. 

  - **Installing** - This subsection should be all about installation. It should include choices too fine-grained for planning, as well as any necessary or optional configuration parameters specific to installation. At the end of this procedure, the user should be in a position to demonstrate the basic end-to-end functionality of the service without further installation of the service. it will overlap somewhat with the Getting Started section if you have one, but this section should involve variations on that installation process, such as multiple installations.

  - **Configuring** - This subsection should cover configuration defaults, requirements, and options that are able to be manipulated by the user after installation. 

  - **Managing** - This subsection addresses various aspects involved in the ongoing management of the service. Subjects can include updating, upgrading, monitoring, and health checks. At the very least, a disaster-recovery section covering backing up, recovering and restoring the service should go here.

- **Troubleshooting** - This subsection should address any common issues and how, in particular, to leverage various logs or metrics sources to identify and correct these issues. Common subjects include logs, metrics and FAQs.

- **Uninstalling** - This section should include any procedure(s) regarding the uninstall task, if there are any for the service. 


## Optional
If it is appropriate, please add these:
- **Supported versions** - Which versions of DC/OS and the service package are supported? Also list contact for technical support.
- **Hello World example** -  Please use this subsection for a set of instructions that the user can follow such that they can see end-to-end functionality in action. This should not rely on a configuration that is beyond the scope of the “Getting Started” installation instructions. 
- **API Reference** - Are there any endpoints associated with this service that should be documented? CLI commands? Other configurable parameters? This is the place to document them.

You are not limited to these topics, and can add others that are specific to your service or doc, as needed.

## <a name="styling"></a>Styling and formatting your contribution

- Use [GitHub-flavored Markdown](https://help.github.com/enterprise/11.10.340/user/articles/github-flavored-markdown/).
- Use relative links. Begin all links at the root level and include the version number subdirectory. (example:  `/1.11/administration/sshcluster/`).
- Do not include file extensions in your link paths. For example, to link to the page `/1.8/administration/user-management` use the following path: `/1.8/administration/user-management/`.
- The in-page table of contents is automatically generated based on the h1 and h2 headers. 
- Directory tables of contents are automatically generated based on `title` (or `navigationTitle`) and `excerpt` headers.
- Use sentence-style capitalization for headings.

In addition to the above technical notes, make sure you read your doc for clarity and accuracy. Pretend you are someone else seeing your instructions for the first time, and try to follow them based only on the information you provided. Remember that your audience may not be developers, and some concepts may be new to them.

# Markdown
We use [Markdown-it](https://github.com/markdown-it/markdown-it) inside of a metalsmith plugin to parse the project's Markdown files. This means that some Github Flavored Markdown (gfm) functionality may not work.

More information on writing Markdown is included in the project's
[test page](https://github.com/mesosphere/mesosphere-dcos-documentation/blob/master/pages/test/index.md).

# Metadata
Our parser looks through each Markdown file for variables that define a page's place, rank and status. Metadata sections begin and end with triple hyphens: `---`. The metadata should be at the very top of the post's file, and look something like this:
  
  ```
  ---
  layout: layout.pug
  title: How to add Agent Nodes to your cluster
  navigationTitle: Adding Agent Nodes
  menuWeight: 800
  excerpt: Adding Agent Nodes to your cluster
  ---
  The rest of your document's text will go here, underneath the second set of dashes.
  ```    
  

The following variables MUST be defined for each page:

- `layout` (String) Layout used for page. In most cases, this is `layout.pug`.
- `title` (String) Main page title.
- `navigationTitle` (String) Displayed on navigation menus.
- `menuWeight` (Integer) Controls position on menu. If you do not set menuweights, our parser will display your pages in alphabetical order, which may not be desirable. Setting this to -1 will hide a page. 

The following variables are optional:
- `excerpt` (String) Brief description of page. This text is what shows up on the "cards" at the bottom of a top-level page. If you leave this field blank, the parser will insert the first sentence or header of the page as a substitute.
- `enterprise` (Boolean) Enterprise-only content. If set to true, a box with the word "Enterprise" will appear next to the page's title when you're on it.
- `beta` (Boolean) Beta content. If set to true, a box with the word "Beta" will appear next to the page's title when you're on it.
- `preview` (Boolean) Preview content. If set to true, a box with the word "Preview" will appear next to the page's title when you're on it.
- `oss` (Boolean) Open source only content. If set to true, a box with the words "Open Source" will appear next to the page's title when you're on it.
- `relatedPages` (String Array) Uses path to related pages and displays on right side bar.
- `pdfToc` (Boolean) Creates a print friendly table of contents of all children pages. This is only shown in the pdf build.
- `pdfConcat` (Boolean) Attaches all children page pdfs to the current page pdf.
- `rss` (Boolean) Generates RSS feed for a page and its child pages on build.

## Versioning

To set the latest DC/OS Docs version, set the key `dcosDocsLatest` in the metadata object to the matching docs version folder name. The metadata object is located in `./index.js`.

```
// Metadata
MS.metadata({
  ...
  dcosDocsLatest: '1.12'
})
```

## Shortcodes

Shortcodes are a type of syntactic support that allow you to embed complex objects using parameterized strings enclosed in square brackets [ ]. We use this method to embed links and notes. For example, this code will put a note is a block within the page content.

```markdown
# Some Title

[message type="note"]Some Note[/message]

```

The available various shortcodes are:
***Page and Card Info Badges**:
* `beta` - badge for Beta features
* `enterprise` - badge for Enterprise features
* `oss` - badge for open source features
* `experimental` - badge for experimental features (not really used)

** Buttons and Interactives**
* `button` - buttons
* `switch` - render alternative code or OS code fragments in tabs
* `tooltip` - tooltips

** Warning and Info Messages
* `message` - typed messages (Note, Warning, Info)

** Static display **
* `icon` - icons
* `image` - images (we use standard markdown image formatting)

** API Renderers
* `ngindox` - ngindox API renderer
* `swagger` - swagger API renderer


Examples are available in the [test page](https://github.com/mesosphere/dcos-docs-site/blob/master/pages/test/index.md).

**NOTE:**  Do not use any shortcodes in image ALT text and link text square brackets, as they are intercepted by the shortcode processor.

### Shortcode implementation

All shortcodes are implemented in `./shortcodes/index.js`.

They are expressed as functions which take two arguments.

- `buf` (String)

Content between the shortcode tags.

- `opts` (Object)

Attributes declared on shortcode tags.

## Example: Creating

```javascript
const shortcodes = {
  'message': (buf, opts) => {
    return sanitize(`
      <div class="message message--${opts.type}">${buf}</div>
    `)
  },
  ...
}
```

# <a name="include_files"></a>"Include" files

In both DC/OS and service docs, there are often times when the same information appears on more than one page, or is carried over from version to version. To prevent changes from creeping in, we have created "boilerplate" or generic files, which are held in the `/include/` folder at the top level of a directory. 

**WARNING: Never edit these files.** If some change is necessary, bring it to the attention of the documentation team. 

"Include" files are not designed to stand by themselves; they are inserted into a page by means of the `#include` command. To use an include file  in your page, use the following syntax:

```
#include mesosphere/dcos/services/include/<filename>
```
## Mustache variables
If you are using an "include" file which calls Mustache variables, make sure to include these two lines in your metadata, or else the Mustache parser will not properly render the variables:

```
model: mesosphere/dcos/services/<servicename>/data.yml
render: mustache
```

### Data.yml files

If you are using Mustache variables, you must define a `data.yml` file to hold the variables the parser will use. This file should be kept at the same level as the `mesosphere/dcos/servicename/index.md` file, as shown in Figure 2:

```
services
    spark
      version_1
      version_2
      data.yml
      index.md
```

A typical data.yml file for Spark looks like this:

```
# Common values:

packageName: spark
serviceName: spark
techName: Apache Spark
techShortName: Spark

# Values specific to certain templates:

install:
  minNodeCount: three
  nodeDescription: three agent nodes, with eight GB of memory and 10 GB of disk space
  serviceAccountInstructionsUrl: https://docs.mesosphere.com/services/spark/spark-auth/

managing:
  podType: node
  taskType: server

supportedVersions:
  techExampleVersion: 3.0.13
  techLink: "[Cassandra](http://cassandra.apache.org/download/)"

security:
  plaintext:  |
    , "allow_plaintext": <true|false default false>

operations:
  complete-deploy: |
    deploy (serial strategy) (COMPLETE)
    └─ node-deploy (serial strategy) (COMPLETE)
       ├─ node-0:[server] (COMPLETE)
       ├─ node-0:[init_system_keyspaces] (COMPLETE)
       ├─ node-1:[server] (COMPLETE)
       └─ node-2:[server] (COMPLETE)
```
While you may not need all of these variables, you should at the very least have the first four variables (`techName`, `techShortName`, `serviceName` and `packageName`) defined.


To insert a Mustache variable into your document:
1. Make sure you have included the model and render engine lines in the metadata of each page you're using with variables.
1. Use double curly brackets on either side of your variable, like this: {{ variable.Name }}.
1. Use the word "model", followed by the variable (top level) or the model-plus-template variable name.

Example: Top level Mustache variable

```
To install the DC/OS {{ model.techName }} service, run the following command on the DC/OS CLI. This installs the {{ model.techShortName }} DC/OS service, {{ model.techShortName }} CLI, dispatcher, and, optionally, the history server. 
```

When our parser runs the page with this sentence, it will look up "model" and find the path to the `data.yml` file; in the top level it will find the definition of "techName" and "techShortName" and subsitute for them. The result looks like this:

```
To install the DC/OS Apache Spark service, run the following command on the DC/OS CLI. This installs the Spark DC/OS service, Spark CLI, dispatcher, and, optionally, the history server. 
```

For more information on using Mustache variables, consult the [Github/Mustache manual](https://mustache.github.io/mustache.5.html).

# <a name="images"></a>Images

Images are stored in different places, depending on what you are documenting. 


## DC/OS images

Images used to illustrate versions of Mesosphere DC/OS will be found inside the `/img/` folder at the top directory level of each version, on the same level as `/install/` or `/api/` folders. See [Figure 1](#dcos-directory) for an example.

Example: `/pages/1.11/img/`

## Service images
Images used to illustrate service docs can be stored in any of three places:

- in the `/img/` folder at the top folder level under `/services/`. Example: `/services/img/hdfs-service-gui.png`. 
- in an `/img/` folder inside the service folder. Example: `/pages/services/jenkins/img` (Not recommended)
- in an `/img/` folder inside a version folder of the service. Example: `/pages/services/beta-jupyter/img/`

### <a name="screenshots"></a>Screenshots

- Always use a realistic cluster name and user name. 
- For the browser window, stick with a standard resolution and be consistent with it across all screenshots, unless you are intentionally cropping in on a key area of the window. 
- For the browser window, strip all browser chrome, bookmarks, user-specific extensions, themes, etc. You can easily hide this without having to remove them.
- Don’t zoom in/out on your browser. This creates weird styling issues.
- Be careful of focus. For example, be careful that the browser toolbar is not the focus. This causes the viewer to assume there is a reason we are focused on the address bar.
- Crop to the pixel. If you want a clean capture of the entire browser:
    - (a) lose the browser entirely and crop to the exact bounds of the UI 
    - (b) use CMD+SHIFT+4 then hit SPACE then click the window you want to capture

# API

The API HTML is built before the main site build. SwaggerUI and Ngindox config files
are parsed and used to build raw HTML inside of their own build folders
`build-swagger` and `build-ngindox`.

After API config files are parsed and produce raw HTML, the main site build
process includes the relative HTML files where shortcode is written.

Examples on writing API shortcode are included in the project's
[test page](https://github.com/mesosphere/dcos-docs-site/blob/master/pages/test/index.md).

## Hiding Content (admins only)

If you would like to hide content from a build, do the following:

1. Go to the Jenkins `Configure` for the project you want.
2. Go to the `Execute Shell` section below `Build`.
3. Edit the `ALGOLIA_SKIP_SECTIONS` env variable. It takes regex expressions separated by commas (no spaces). Be as specific as possible with the regex, remember there are lots of random package versions.
4. Go to the Project main page and click `Rebuild Latest`.

You're done! Thank you for your contribution!

