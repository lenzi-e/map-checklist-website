# Custom domain

A domain the human names becomes the public host. This repository's `robots.txt` is then the file crawlers read, because the site sits at the root of that host.

Today the site is a project page at `https://lenzi-e.github.io/map-checklist-website/`. Crawlers read `robots.txt` from `https://lenzi-e.github.io/robots.txt`, which is not this file. The Disallow paths here are already written for a host root.

## Decisions

### The human names the domain

This plan does not pick a name. One name is the public host, with https and a trailing slash on the home page. If another name also resolves, it only redirects to that host.

### Wait until the domain loads the site

Absolute URLs stay on the GitHub Pages host until `https://` that domain loads this site and HTTPS is enforced. Then one change moves them.

### Relative links stay

Links between pages stay relative. The domain does not switch the pages to root-absolute paths.

### This file is the crawl rule

Disallow paths stay. They already name `docs/agents/`, `docs/plans/`, `AGENTS.md`, `TODO.md`, and `README.md` from the host root. The Sitemap line moves to the new host. The comment that says crawlers do not read this file comes out, because on the domain they do.

Crawl rules stay in this repository's `robots.txt`. That is the host-root file once the domain is live.

### Findability stays in force

`docs/agents/findability.md` and `docs/agents/pages.md` record the new host in the same change. Public wording stays.

## The change

The human:

- Registers the domain they named.
- Sets that domain in this repository's Pages settings. GitHub writes a `CNAME` file with that name.
- Adds the DNS records the Pages settings page lists.
- Turns on Enforce HTTPS once the certificate is ready.
- Confirms `https://` the domain loads this site, and `https://` the domain `/robots.txt` shows this file.

Then, in this repo, in one change:

- Every absolute URL on `https://lenzi-e.github.io/map-checklist-website` becomes the new host. That includes the HTML heads, JSON-LD, each `index.md`, `llms.txt`, `llms-full.txt`, `sitemap.xml`, `README.md`, and the agent docs that state the live host (`docs/agents/findability.md`, `docs/agents/pages.md`, `docs/agents/privacy.md`).
- `robots.txt` keeps its Disallow paths. Its Sitemap line uses the new host. Its comment says this file is the host-root `robots.txt`.
- `docs/agents/findability.md` says crawlers read this `robots.txt`, and the canonical host is the domain.
- `docs/agents/pages.md` records the domain as the public root.
- Remove this item from `TODO.md` when the change ships.

## Done

- `https://` the domain loads the site over HTTPS, and `/robots.txt` there is this file.
- `CNAME` contains the domain.
- A search of the repo finds `lenzi-e.github.io/map-checklist-website` only in this plan, as the host this change replaced.
- Canonicals, the sitemap, and the model files use the domain.
- Disallow paths are unchanged.
- Relative links between pages are unchanged.
