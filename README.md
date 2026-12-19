# arnaudriess.dev

Static site built with [Zola](https://www.getzola.org) and deployed to GitHub Pages on every push to `main`.

```sh
brew install zola   # once; CI pins the version in .github/workflows/pages.yml
zola serve          # http://127.0.0.1:1111, live reload
zola build          # writes public/
```

| Path | Content |
|---|---|
| `config.toml` | site title, description, social handles, Cal.com, Umami |
| `content/` | text pages in Markdown (Impressum, Datenschutz, blog) |
| `templates/index.html` | home page layout and copy |
| `templates/` | Tera templates; `components.html` holds the `email` component |
| `sass/assets/main.scss` | design system (logo colors ink `#1B1B1B` / paper `#F6F4F3`, condensed uppercase headlines), compiled to `/assets/main.css` |
| `static/` | copied as-is: logo, favicon, OG image `og-1200x630.png`, self-hosted fonts |

## Blog

One Markdown file per post in `content/blog/`, named `YYYY-MM-DD-slug.md` (the date prefix is dropped from the URL: `/blog/slug/`). Copy `2026-11-20-hello-blog-draft.md` as a starting point. `draft = true` keeps a post out of the build; `zola serve --drafts` shows it locally. Text above `<!-- more -->` is the summary. Feed: `/blog/atom.xml`.

Content files are templated: use `{{ <email /> }}` for the contact address.

## Branches

| Branch | Content |
|---|---|
| `main` | live site, deployed by `.github/workflows/pages.yml` |
| `zola` | work branch for the general site; merge into `main` to release |
| `binding-audit` | Rust ↔ C Binding Audit specialization, not released yet. Built by `pages.yml` into a hidden preview; `preview.yml` refreshes it on every push. Merge `zola` into it for shared changes; never rebase it. |

SEO: `templates/base.html` sets title, description, canonical, Open Graph, `robots` and JSON-LD for every page type.
