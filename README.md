# bnowak.eu

Source code of my personal website, **[bnowak.eu](https://bnowak.eu)**: my research on interpretable LLMs, projects, publications, CV and
bookshelf.

I'm Bartek Nowak, a Computer Science honours student at TU Delft. My current research is [Glassbox](https://bnowak.eu/projects/glassbox/),
which turns a language model's reasoning into argument maps that people can inspect and challenge.

## Where the content lives

| What                  | File                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------ |
| Home page and bio     | [`_pages/about.md`](_pages/about.md)                                                 |
| News on the home page | [`_news/`](_news/)                                                                   |
| Publications          | [`_bibliography/papers.bib`](_bibliography/papers.bib)                               |
| Projects              | [`_projects/`](_projects/), images in [`assets/img/projects/`](assets/img/projects/) |
| CV page               | [`_data/cv.yml`](_data/cv.yml); the PDF is [`assets/pdf/`](assets/pdf/)              |
| Bookshelf             | [`_books/`](_books/)                                                                 |
| Repositories page     | [`_data/repositories.yml`](_data/repositories.yml)                                   |
| Social links          | [`_data/socials.yml`](_data/socials.yml)                                             |
| Site settings         | [`_config.yml`](_config.yml)                                                         |

## Running it locally

```bash
bundle install
bundle exec jekyll serve
```

The site is then at <http://localhost:4000>.

## Deployment

Every push to `main` builds the site and deploys it to GitHub Pages through
[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

## Built with al-folio

The site is built on [al-folio](https://github.com/alshedivat/al-folio), a Jekyll theme for academic websites, released under the MIT License
(see [`LICENSE`](LICENSE)). The theme's layouts and styles come from its gems. A few of them are overridden locally:

- [`_layouts/about.liquid`](_layouts/about.liquid): the portrait's alt text comes from `profile.alt` in `_pages/about.md`
- [`_includes/footer.liquid`](_includes/footer.liquid): no copyright line
- [`_includes/cv/experience.liquid`](_includes/cv/experience.liquid): a date range within one year shows that year once
- [`_includes/repository/repo_user.liquid`](_includes/repository/repo_user.liquid): the GitHub stats card hides the rank
- [`assets/css/main.scss`](assets/css/main.scss): teal light-mode accent (the favicon colour); no list bullets or borders next to the CV date badges
