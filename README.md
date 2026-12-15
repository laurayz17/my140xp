# Laura Zhou — Personal Website

Source code for my personal website, built with [Quarto](https://quarto.org) and hosted on GitHub Pages.

**Live site:** https://laurayz17.github.io/my140xp/

## Structure

| File | Purpose |
|------|---------|
| `_quarto.yml` | Site settings: navbar, theme (Flatly + `custom.scss`), output to `docs/` |
| `index.qmd` | Home page with photo, short bio, and contact links |
| `about.qmd` | Education, experience, leadership, and skills |
| `custom.scss` | Color and layout customizations |
| `images/` | Profile photo |
| `files/` | Resume (PDF) |
| `docs/` | Rendered website served by GitHub Pages (generated, do not edit) |

## Reproduce

1. Install [Quarto](https://quarto.org/docs/get-started/) (RStudio includes it).
2. Clone this repo and open `my140xp.Rproj` in RStudio.
3. Run `quarto render` in the Terminal (or click **Render** in RStudio's Build tab).
4. The site is written to `docs/`; open `docs/index.html` to view it.
