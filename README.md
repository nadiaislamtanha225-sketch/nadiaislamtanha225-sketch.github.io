# Portfolio website

The personal website of Nadia Islam Tanha: a single static page with no build
step.

| File | What it holds |
|---|---|
| `index.html` | All the content: about, research, projects, publications, experience, education, skills, contact |
| `assets/style.css` | Layout, colours (light and dark) and type |
| `assets/site.js` | The light/dark switch and the footer year |
| `assets/nadia-islam-tanha.jpg` | Portrait shown at the top of the page |
| `assets/nadia-islam-tanha-square.jpg` | Square image used for link previews |

## Edit

Open `index.html` in a text editor. The profile column (photo, name,
affiliation, links) is the `<aside class="sidebar">` block. Each section of
the main column is marked with an `id` (`about`, `research`, `publications`,
`software`, `experience`, `education`, `service`, `contact`).

To add a publication, copy one `<li>` inside the matching
`<ol class="refs">` list (journal articles or conference papers), put it
first so the list stays newest-first, and edit the authors, year, title and
venue. The numbers are generated automatically. Her own name is wrapped in
`<b>` in every entry.

Colours are defined once, at the top of `assets/style.css`.

## Preview

Open `index.html` in a browser. Nothing needs to be installed.

## Publish with GitHub Pages

Put these files in a repository named `<username>.github.io`. GitHub then
serves the site at `https://<username>.github.io/`. The empty `.nojekyll`
file tells GitHub to publish the files as they are.

The page loads its fonts (Source Serif, Source Sans and Source Code) from
Google Fonts and falls back to system fonts when they are unavailable.
