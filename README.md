# Scriviamo

**A block-based rich text editor that looks like the rest of your Bootstrap app.** Free and MIT
licensed, in TypeScript, with components for React, Vue, Angular and plain HTML.

[![npm](https://img.shields.io/npm/v/scriviamo)](https://www.npmjs.com/package/scriviamo)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**[Try the live demo](https://scriviamo.dev/#demo)** · [Documentation](https://scriviamo.dev/docs/) · [Pricing for Pro](https://scriviamo.dev/#pricing) · [Questions and ideas](https://github.com/Scriviamo-Pro/scriviamo/discussions)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://scriviamo.dev/assets/img/readme/editor-dark.png">
  <img alt="The Scriviamo editor: a toolbar above a document with a heading, formatted text, an inline formula and an alert" src="https://scriviamo.dev/assets/img/readme/editor-light.png">
</picture>

Scriviamo is Italian for "we write" and "let's write". A document is a list of blocks, called
nodes: paragraphs, headings, lists, quotes, code, tables, images, and any node types you add.
Each block edits its own content, and the editor saves documents as JSON and reads and writes
HTML, Markdown and plain text.

## Why Scriviamo

- **It matches your app.** The interface is built from Bootstrap 5's styles and follows its theme variables and light and dark color modes, so there's nothing to restyle.
- **Your documents stay portable.** JSON, HTML, Markdown and plain text in and out, and the same HTML rendered on a server in Node with no browser.
- **It fits your framework.** Components for React, Vue and Angular, a `<scriviamo-editor>` web component for everything else, and Next.js, Nuxt and Angular starter apps with server rendering.
- **It's accessible and international.** It's checked with axe-core on every test run, has a keyboard shortcut list and keyboard alternatives for resizing and maps, and the interface comes in ten languages, right to left included.
- **It checks what's saved.** A document schema checks and cleans saved documents in the browser or on a server: block types, safe link and media addresses, and size limits.
- **It grows with you.** The free edition is a complete editor with 16 add-ons. [Scriviamo Pro](https://scriviamo.dev/#pricing) adds columns, PDF, Word and EPUB export, importers from other editors, version history, track changes and real-time collaboration, and documents that use them still open in the free edition.

## Features

- Block editing with a toolbar, a contextual toolbar on the selected block, insertion and
  drag handles, and command search
- Rich text formatting, links, colors and fonts, with Markdown shortcuts as you type
- Tables with merged cells, header and footer rows, and blocks inside cells
- Alerts, audio and video, forms, raw HTML, math in LaTeX (as blocks or inside text) and diagrams in Mermaid, as add-ons
- Comments on text or whole blocks, with threads that can be answered and resolved
- Text suggestions, such as @-mentions and emoji
- Find and replace, undo and redo, and a status bar with word counts and the save state
- Autosave, with retries and a warning before leaving unsaved changes
- Uploading pictures, audio and video to your own storage, with progress
- Localization of all interface text, including add-ons', with locale packs for ten languages: Arabic, Chinese, French, German, Italian, Japanese, Korean, Portuguese, Russian and Spanish
- Your own node types, toolbar items and export formats
- Rendering saved documents to HTML, Markdown or text on a server, with no browser
- Components for React, Vue and Angular, a web component for everything else, and Next.js and Nuxt starter apps

## Packages

Scriviamo is a base package plus add-ons, all ES modules.

| Package | Contents |
|---|---|
| Base (`scriviamo`) | The editor, import and export, localization, and text, heading, list, quote, code, table, image and divider blocks |
| `callouts` | Alerts |
| `rawcontent` | HTML written into exports unchanged |
| `media` | Audio and video |
| `forms` | Forms and form controls |
| `math` | Formulas written in LaTeX, drawn with KaTeX, as blocks or inside text |
| `diagrams` | Diagrams written in Mermaid |
| `steps` | Numbered steps and timelines |
| `attachments` | File attachments with a download button |
| `gallery` | Image galleries, as a grid or a carousel |
| `map` | Maps of a place, with a pin |
| `dates` | Dates in text, in the reader's language |
| `status` | Status pills in text |
| `outline` | A heading tree for going to and moving sections |
| `focus` | Focus mode and typewriter scrolling |
| `readability` | Grade level and long sentences in the status bar |
| `dictation` | Voice typing |

`src/examples/` has two example node types an application might add: a text block with its own
commands, and an embedded YouTube video.

Premium add-ons, such as columns, footnotes, templates, PDF export, an AI writing assistant,
data tables, an inspector panel, importers from other editors and real-time collaboration, are available separately from [scriviamo.dev](https://scriviamo.dev/). Documents
that use them still open in the free edition, which keeps their blocks unchanged.

## Requirements

Scriviamo's interface uses [Bootstrap 5](https://getbootstrap.com/) styles (5.3 or later) and
[Bootstrap Icons](https://icons.getbootstrap.com/) (1.11 or later), so load both stylesheets on
any page with an editor. Bootstrap's JavaScript isn't needed. The editor follows Bootstrap's
theme variables and color modes, so it matches a Bootstrap site's colors and its light or dark
mode. See [Getting started](docs/getting-started.md#requirements).

## Quick start

Install it from npm:

```bash
npm install scriviamo bootstrap bootstrap-icons
```

and import modules by name, such as `scriviamo` and `scriviamo/addons/callouts`. Or build it from this repository:

You need [Node.js](https://nodejs.org/) to build.

```bash
cd src
npm install
npm run build
```

The build writes `dist/scriviamo.js` and `dist/scriviamo.css`, each add-on in `dist/addons/`,
the examples in `dist/examples/`, and TypeScript declarations in `dist/types/`. The built files
are committed, so you can use `dist/` without building.

Use it in a page with Bootstrap 5 and Bootstrap Icons for the interface, and an import map for
the package name:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css">
<link rel="stylesheet" href="dist/scriviamo.css">

<script type="importmap">
  {"imports": {"scriviamo": "./dist/scriviamo.js"}}
</script>

<div id="editor" style="height: 500px"></div>

<script type="module">
  import {Editor} from "scriviamo"

  let editor = new Editor(document.getElementById("editor"), {
    markdown: "# Hello\n\nStart typing here."
  })
</script>
```

[Getting started](docs/getting-started.md) covers the options, saving and loading, and add-ons.

## Framework wrappers

[`wrappers/`](wrappers/README.md) has components for React, Vue and Angular, and a `<scriviamo-editor>` web component for any other framework or none, each its own package,
with the editor's settings as properties and the document as a two-way value.

## Running the demo

Serve the repository root with any static web server, such as `npx serve` or
`python3 -m http.server`, and open `index.html`. The demo loads the base package, the add-ons
and the examples.

## Tests

Open `test/index.html` from a web server.

- `?packages=base` tests the base package on its own.
- `?packages=forms` tests the base package with one add-on; `?packages=forms,media` with
  several.
- With no parameter, every package is tested.

## Documentation

The [docs](docs/README.md) cover the editor's API, node types, writing your own node types and
their settings, import and export, the toolbar, and localization.

## Repository layout

```
index.html               the demo page
src/
  index.ts               the base package's entry module
  *.ts, nodes/           the base package
  scriviamo.css          the base stylesheet
  addons/<name>/         each add-on, with its stylesheet
  examples/<name>/       each example node type
  build.mjs              the build
dist/                    built packages
test/
  index.html             the test page
  suites/                tests for the base package, each add-on, and combinations
docs/                    documentation
wrappers/                React, Vue and Angular components, and a web component
```

## License

MIT. See [LICENSE](LICENSE).
