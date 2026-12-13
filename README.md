# BEEHAVE models in Go: website

Source of the website that presents the Go versions of the BEEHAVE models:
<https://peterpothmann.github.io/go-beehave-page/>

The site is built with [Hugo](https://gohugo.io) and published on GitHub Pages.

## Where the text lives

All text is in the folder `content`, as Markdown files:

| File | Page |
| --- | --- |
| `content/_index.md` | home page |
| `content/models/_index.md` | list of all models |
| `content/models/<name>.md` | page of one model |

The block between the two `---` lines at the top of a model file holds the facts of the model (original model, species, developer, repository, tools, references). The text below the block is the description of the model. The order of the models follows `weight`, lowest first.

To add a model, copy one of the files in `content/models`, rename it and change its text.

## Editing without programming

Editors change the text in the browser with [Pages CMS](https://pagescms.org) ([guide](EDITING.md)). They save on the branch `content`, and the workflow `content.yml` opens a pull request to `main`.

## Build the site locally

Requires Hugo 0.172 or later.

```shell
hugo server
```

The site is then served at <http://localhost:1313/go-beehave-page/>.

## Publishing

Every push builds the site (`.github/workflows/site.yml`). A push to `main` also publishes it on GitHub Pages. Changes reach `main` only through pull requests.

## Layout

| Folder | Content |
| --- | --- |
| `content` | text of all pages |
| `layouts` | HTML templates: `home.html` (home page), `section.html` (list of models), `models/page.html` (page of one model), `page.html` (any other page) |
| `layouts/_partials` | header, notice, footer and the table of models |
| `assets/css/main.css` | the only style sheet. Colours and fonts follow beehave-model.net |
| `static/fonts` | Oswald and Source Sans 3, served from this site (SIL Open Font License, see the OFL files) |
| `data/site.yaml` | notice below the header of every page |
| `hugo.yaml` | site title, menu, base URL |
| `.pages.yml` | fields of Pages CMS |
| `.github/workflows` | `site.yml` builds and publishes the site, `content.yml` handles the branch `content` |
| `EDITING.md` | guide for editors |
