# zijie.ca

Personal website of William Zijie Zhang, built with [Astro](https://astro.build) and deployed to GitHub Pages at <https://zijie.ca>.

## Develop

Requires Node 22.23.4 or newer and npm 10.8.2 or newer. With
[nvm](https://github.com/nvm-sh/nvm), install and select the Node 22 release
specified by `.nvmrc`, then install the locked dependencies and start the site:

```sh
nvm install
nvm use
npm ci
npm run dev
```

Open the local URL printed by Astro (normally <http://localhost:4321>); press
Ctrl+C to stop the server. If port 4321 is in use, Astro may select another port.

To build the static site into `dist/` and preview that build locally:

```sh
npm run build
npm run preview
```

## Layout

| Path | What |
| --- | --- |
| `src/pages/index.astro` | Home page: bio, photo, selected work, recent posts |
| `src/data/papers.yaml` | Papers and reports, with optional BibTeX (feeds `/papers` and the home page) |
| `src/data/talks.yaml` | Talks (the "Talks" section of `/papers`) |
| `src/content/posts/YYYY/` | Blog posts grouped by year, one Markdown file each |
| `src/lib/site.ts` | Name, CV link, footer links |
| `src/styles/global.css` | All styling (light + dark) |
| `public/` | Files served as-is: CV and PDFs in `documents/`, images, favicons, `og.png`, old-URL redirects |
| `scripts/og-image.html` | Template for `public/og.png`, the link-preview image (regenerate command inside) |

## Write a post

Create `src/content/posts/YYYY/YYYY-MM-DD-Slug.md` (for example,
`src/content/posts/2026/2026-01-24-MyPost.md`):

```md
---
title: My post
subtitle: Optional one-liner   # shown under the title
draft: true                    # optional; drafts are not published
---

Text with inline math $x^\star$ and display math:

$$
\min_x \; f(x) \quad \text{s.t.} \quad Ax = b
$$
```

The date and URL slug come from the filename, not the folder. It is published at
`/YYYY/MM/DD/Slug.html` (the same URL scheme as the old Jekyll site, so old links
keep working). Moving a post into its year folder does not change its URL.
Write a literal dollar sign as `\$`.

## Add a paper or talk

Add an entry to `src/data/papers.yaml` or `src/data/talks.yaml`. The fields are documented at the top of each file. For arXiv papers, paste the entry from "Export BibTeX Citation" into `bibtex:` to get a `[bibtex]` toggle.

## Deploy

Every push to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to GitHub Pages. In the repo settings, **Pages → Source** must be set to **GitHub Actions**, and the custom domain is set under **Pages → Custom domain** (the `CNAME` file is ignored for Actions deployments).

If the separate **pages build and deployment** workflow fails with invalid YAML
front matter in `.astro` files, Pages is still building the source branch with
Jekyll. Under **Settings → Pages → Build and deployment**, change **Source**
from **Deploy from a branch** to **GitHub Actions**. The Astro workflow above
will then be the only deployment workflow; do not use `.nojekyll` to publish the
unbuilt source.

Pull requests (including Dependabot's monthly dependency updates, see `.github/dependabot.yml`) are built but not deployed, so a red check means the update broke the build.
