# CLAUDE.md

## Project overview

Static site for <https://prompts.rlew.io>. `site/` is committed plain HTML/CSS/JS, served as-is by Cloudflare Pages (no build command, output directory `site`). The content is archived and rarely changes.

## Rules

- No build tooling or package manifests (`package.json`, lockfiles) in the repo. The point is to have nothing that raises Renovate PRs or security alerts.
- `renovate.json` must stay as `"enabled": false`. Do not delete it, as that can trigger a Renovate onboarding PR.
- Do not add the Cloudflare Web Analytics tag; Pages injects it.
- All links are root-relative (`/n/...`), so the site must be served from the domain root.

## Layout

- `site/index.html`: home page. Other pages are `site/<path>/index.html`.
- `site/n/`: content pages; `site/search/`, `site/tags/`: search and tags pages; `site/404.html`.
- `site/app.js`, `site/app.red.css`: the eleventy-notes bundle (Alpine.js). Treat as vendored.
- `site/index.json`: URL-to-title map used by bookmarks.
- `site/pagefind/`: Pagefind search index. After changing page content, run `rm -rf site/pagefind && npx pagefind@1.6.0 --site site` and commit the result.

See `README.md` for how to add a page.

## Writing

- Use UK English.
- Commit messages follow Conventional Commits.
