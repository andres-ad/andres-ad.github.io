# Personal website of Andrés Aranda-Díaz

Built with [al-folio](https://github.com/alshedivat/al-folio) (MIT licence, see `LICENSE`).

| To change | Edit |
| --- | --- |
| Home page | `_pages/about.md` |
| Research | `_pages/research.md` |
| Resources | `_pages/resources.md` |
| Language flags | `assets/img/flags/` |
| Contact me | `_pages/contact.md` |
| CV | `_pages/cv.md` |
| Papers | `_bibliography/papers.bib` |
| News | one file per item in `_news/` |
| Links and email | `_data/socials.yml` |

Spanish and Portuguese pages are in `_pages/es/` and `_pages/pt/`; each has the same `ref` as its English page, which is how the language switch finds it. A change to an English page has to be made in the other two as well. Menu, footer and date text is in `_data/i18n.yml`, and each news item holds its translations in `es` and `pt`.

## Preview

    bundle install
    bundle exec jekyll serve

## Publishing

Every push to `main` rebuilds the site and publishes it to <https://andres-ad.github.io> within a few minutes. The built pages are kept on the `gh-pages` branch, so do not edit that branch by hand.

`_includes/`, `_layouts/about.liquid`, `_layouts/default.liquid`, `_layouts/bib.liquid` and `assets/css/main.scss` are local copies of files from the `al_folio_core` gem. Compare them with the gem when you upgrade it.
