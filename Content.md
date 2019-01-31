# Structure
When a new version of DC/OS or a service package is released, we **clone the previous version** and make the required changes to the clone. Thus, version 1.0 will be cloned and named version 1.1, and the pages in that directory will be edited. The pages in folder 1.0 will remain the same. This maintains consistency from one version to the next.

In each folder, there should only be one main file named `index.md`. This mimics the URL path and keeps everything relative and simple. Folders that store images or boilerplate files used by pages are stored in their own folders under individual versions.

All documentation goes under the /pages/ directory, which is divided into individual DC/OS releases (1.11, 1.12, etc.) and the services (Spark, Cassandra, etc.). 

## Example
DC/OS versions will be found under the /pages/ directory:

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
The service docs will be found in the /services/ directory:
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

# Markdown

We use Github flavor [Markdown](https://github.github.com/gfm/). We use [Markdown-it](https://github.com/markdown-it/markdown-it) inside of a metalsmith plugin to parse the project's Markdown files.

More information on writing Markdown is included in the project's
[test page](https://github.com/mesosphere/mesosphere-dcos-documentation/blob/master/pages/test/index.md).

# Metadata
Our parser looks through each Markdown file for metadata variables that define a page's place, rank and status. Metadata sections begin and end with triple hyphens: ---. 

The following variables MUST be defined for each page:

- `layout` (String) Layout used for page. In most cases, this is `layout.pug`.
- `title` (String) Main page title.
- `navigationTitle` (String) Displayed on navigation menus.
- `menuWeight` (Integer) Controls position on menu. If you do not set menuweights, our parser will display your pages in alphabetical order, which may not be desirable. Setting this to -1 will hide a page. 
- `enterprise` (Boolean) Enterprise-only content. If set to true, box with the word "Enterprise" will appear next to the page's title when you're on it.


The following variables are optional:
- `excerpt` (String) Brief description of page. This text is what shows up on the "cards" at the bottom of a top-level page.
- `beta` (Boolean) Beta content. If set to true, box with the word "Beta" will appear next to the page's title when you're on it.
- `preview` (Boolean) Preview content. If set to true, box with the word "Preview" will appear next to the page's title when you're on it.
- `oss` (Boolean) Open source only content. If set to true, box with the words "Open Source" will appear next to the page's title when you're on it.
- `relatedPages` (String Array) Uses path to related pages and displays on right side bar.
- `pdfToc` (Boolean) Creates a print friendly table of contents of all children pages. This is only shown in the pdf build.
- `pdfConcat` (Boolean) Attaches all children page pdfs to the current page pdf.
- `rss` (Boolean) Generates RSS feed for a page and its child pages on build.

To set the latest DC/OS Docs version, set the key `dcosDocsLatest` in the metadata object to the matching docs version folder name. The metadata object is located in `./index.js`.

```
// Metadata
MS.metadata({
  ...
  dcosDocsLatest: '1.10'
})
```

## Shortcodes

Shortcodes are a type of syntactic support that allow you to embed complex objects using parameterized strings enclosed in square brackets []. For example, this code will put a flag next to the header inside a page; the page itself does not have to have the same flag:

```markdown
# Some Title

[message type="note"]Some Note[/message]

```

The available shortcodes are:

* beta - badge for Beta features
* button - buttons
* enterprise - badge for Enterprise features
* experimental - badge for experimental features
* icon - icons
* image - images
* message - typed messages
* ngindox - ngindox API renderer
* oss - badge for open source features
* preview - badge for preview features
* swagger - swagger API renderer
* switch - render alternative code or OS code fragments in tabs
* tooltip - tooltips

Examples are available in the [test page](https://github.com/mesosphere/dcos-docs-site/blob/master/pages/test/index.md).

**Note:** Do not use any shortcodes in image ALT text and link text square brackets as they are intercepted by the shortcode processor.

### Shortcode implementation

All shortcodes are implemented in `./shortcodes/index.js`.

They are expressed as functions which take two arguments.

- `buf` (String)

Content between the shortcode tags.

- `opts` (Object)

Attributes declared on shortcode tags.

## Example Creating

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

# API

API HTML is built before the main site build. SwaggerUI and Ngindox config files
are parsed and used to build raw HTML inside of their own build folders
`build-swagger` and `build-ngindox`.

After API config files are parsed and produce raw HTML, the main site build
process includes the relative HTML files where shortcode is written.

Examples on writing API shortcode are included in the project's
[test page](https://github.com/mesosphere/dcos-docs-site/blob/master/pages/test/index.md).

## Hiding Content

If you would like to hide content from a build, do the following:

1. Go to the Jenkins `Configure` for the project you want.
2. Go to the `Execute Shell` section below `Build`.
3. Edit the `ALGOLIA_SKIP_SECTIONS` env variable. It takes regex expressions separated by commas (no spaces). Be as specific as possible with the regex, remember there are lots of random package versions.
4. Go to the Project main page and click `Rebuild Latest`.

You're done!

# PDF

PDF files are rendered by building the site with Metalsmith using the `pdf`
environment. [Wkhtmltopdf](https://wkhtmltopdf.org/) is then used on all html inside
of the `build` folder and builds a pdf for each page in the `build-pdf` folder.

# RSS

A page containing the front matter `rss: true` will build a RSS feed at during
the main build process with a Metalsmith plugin. The feed will contain all
child pages.