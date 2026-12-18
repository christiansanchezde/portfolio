# Engineering portfolio

![Jekyll: static site](.github/badges/jekyll.svg)
![GitHub Pages: hosted](.github/badges/github-pages.svg)
[![Copyright: all rights reserved](.github/badges/all-rights-reserved.svg)](LICENSE)

A lightweight Jekyll portfolio for embedded software, electronics, research
and personal projects. The site is hosted on GitHub Pages.

## Project structure

- `index.md`: homepage content and section structure.
- `_data/projects.yml`: project descriptions, technologies and links.
- `_data/publications.yml`: theses and publications.
- `_layouts/default.html`: shared layout, navigation and footer.
- `assets/css/main.css`: responsive styling.
- `assets/images/`: profile images.
- `_config.yml`: site settings and build exclusions.
- `privacy.md`: privacy information.
- `LICENSE` and `rights.md`: the rights notice and its website page.

## Local development

With Ruby and Jekyll installed, run the following commands from the repository
root:

```bash
jekyll build
jekyll serve
```

The development server displays its local address in the terminal. The build
output in `_site/` and Jekyll's local cache are ignored by Git.

After building, run the standard-library checks with:

```bash
python3 -m unittest discover -s tests -v
```

## Updating content

Edit the data files to update projects or publications; the homepage renders
them automatically. Keep project descriptions factual and distinguish
completed work from ideas still being explored. Review text and images for
private or sensitive information before publishing.

## Rights and reuse

The portfolio's original content, photographs, design and source code are
**all rights reserved**. Viewing the published site is permitted; other reuse
requires prior written permission, subject to applicable law and platform
terms. See [LICENSE](LICENSE) for the full notice. Linked publications and
third-party materials may have their own rights or licenses.
