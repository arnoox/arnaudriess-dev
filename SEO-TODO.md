# SEO to-do (temporary)

Temporary checklist for making the Zola site indexable. Delete this file once
everything is done.

Status on 2026-12-03: the code on `zola` is ready for go-live. The Rust ↔ C
offer page is not part of this release; it lives on the `binding-audit` branch
(hidden preview `/preview-fa097ef96557/`).

## Done on `zola`

- [x] Rust ↔ C page removed from this release (moved to `binding-audit`).
- [x] Example post is a draft.
- [x] Blog index has its own title, description and canonical.
- [x] Home title under 60 characters: "Arnaud Riess · Safety-Critical Rust Consultant".
      Pages and sections: "<title> · Arnaud Riess".
- [x] Impressum has its own description. 404 is `noindex`.
- [x] `robots` meta on every indexable page: `index, follow, max-snippet:-1,
      max-image-preview:large, max-video-preview:-1`.
- [x] JSON-LD: `WebSite` + `Person` + `ProfessionalService` on home (`sameAs`
      LinkedIn, GitHub), `BlogPosting` on posts, `Blog` on the blog index.
- [x] Posts: `og:type = article`, `article:published_time` / `modified_time`.
- [x] OG image 1200×630 (`static/assets/og-1200x630.png`),
      `twitter:card = summary_large_image`.
- [x] Sitemap `<lastmod>` comes from the post date (set `updated` in a post's
      front matter when it changes).
- [x] `main` merged into `zola`: `jekyll.yml` removed, `pages.yml` deploys the
      Zola site and keeps the hidden `binding-audit` preview.

## Go-live day

- [ ] Merge `zola` into `main` (fast-forward). `pages.yml` deploys; the Jekyll
      site and the `/preview-377cf0ec9ccb/` preview disappear.
- [ ] Check: `curl -s https://arnaudriess.dev/ | grep -i robots` shows
      `index, follow`, and `https://arnaudriess.dev/sitemap.xml` lists home,
      blog, post and Impressum.
- [ ] Google Search Console: verify the domain (DNS TXT), submit `sitemap.xml`,
      request indexing for `/` and `/blog/rust-is-safe-stops-at-extern-c/`.
- [ ] Bing Webmaster Tools: import from Search Console (also feeds DuckDuckGo
      and ChatGPT search).
- [ ] Test a post URL in the LinkedIn Post Inspector so LinkedIn caches the new
      OG image.

## Content (ongoing)

- [ ] 3 to 5 articles that target search terms, e.g. "Rust C interop ISO 26262",
      "bindgen pitfalls", "Rust FFI safety argument". Link them from LinkedIn posts.
- [ ] Link the site from the LinkedIn profile and GitHub profile.
