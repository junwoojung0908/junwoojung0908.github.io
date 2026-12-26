# junwoojung0908.github.io

Source of my personal website: <https://junwoojung0908.github.io>

It is built with [Jekyll](https://jekyllrb.com/) on the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license, see [LICENSE](LICENSE)). Every push to `main` is built and published by GitHub Actions.

## Where things are

| What              | File                                                                   |
| ----------------- | ---------------------------------------------------------------------- |
| Home page         | `_pages/about.md`                                                      |
| Publications      | `_data/publications.yml` (used by the home, publications and cv pages) |
| Talks             | `_pages/talks.md`                                                      |
| CV page           | `assets/json/resume.json`                                              |
| CV PDF            | `_cv_source/Junwoo_Jung_CV.tex`                                        |
| Gallery           | `_pages/gallery.md`                                                    |
| Travel            | `_data/travel.yml`                                                     |
| Colors and layout | `_sass/custom.scss`                                                    |

## Preview locally

```bash
bundle install
bundle exec jekyll serve
```

Run `npx prettier --write .` before committing; the format check runs on every push.
