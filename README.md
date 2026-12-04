# AI Prompts

The static site behind <https://prompts.rlew.io>: an archived collection of AI prompt guides.

## How it is served

Cloudflare Pages serves the `site/` folder as it is. There is no build step and no dependencies. Every URL maps to a file in `site/` (for example, `/n/guides/tips/` is `site/n/guides/tips/index.html`).

To preview locally:

```bash
python3 -m http.server -d site
```

Then open <http://localhost:8000>.

## Editing

Edit the HTML files in `site/` by hand and commit. Pushing to `main` deploys.

Each page carries its own copy of the header, sidebar and footer. A change to shared parts, such as a sidebar link, has to be made in every `index.html` (and `404.html`).

### Adding a page

1. Copy an existing page, for example `site/n/guides/tips/index.html`, to `site/n/<path>/index.html`, then replace its per-page parts:
   - `<title>` and `<meta name="description">` in the `<head>`
   - the `<h1 class="page__title">` heading and the article content inside `<div class="page" data-pagefind-body ...>`
   - the table of contents (`<div class="toc">`), which lists the page's headings
   - the previous/next links (`<div class="page-nav">`)
   - which sidebar link carries `aria-current=page`
2. Add a link to the sidebar in every page. The "Documentation" links are the `<a href="/n/guides/...">` items in the sidebar `<nav>`.
3. Add the page's URL and title to `site/index.json`. The bookmarks feature reads titles from it.
4. Rebuild the search index. Search uses [Pagefind](https://pagefind.app/); its index lives in `site/pagefind/` and does not update itself. Regenerate it with `rm -rf site/pagefind && npx pagefind@1.6.0 --site site` (needs Node.js; nothing is installed in the repo) and commit `site/pagefind/`.

## History

The site was built with [Eleventy](https://www.11ty.dev/) and the [eleventy-notes](https://github.com/rothsandro/eleventy-notes) template by Sandro Roth (MIT). The Markdown sources and build tooling are in the git history before the switch to plain HTML.
