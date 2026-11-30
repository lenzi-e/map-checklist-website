Static site on GitHub Pages for Map Checklist. Vanilla HTML and CSS. No build and no framework. The repository root on `main` is the site.

Public pages: home (`index.html`), docs (`docs/index.html`), how to make a list (`docs/make-a-list/index.html`), for a chat (`pin-list/index.html`), privacy policy (`privacy/index.html`). `llms.txt` and `llms-full.txt` point models at those pages. Agent docs under `docs/agents/` are for working in this repo.

## Findability

Search engines and models should find and quote the site, especially the home page, Docs, and how to make a list. Before changing a public page, a title, a description, a heading, `llms.txt`, `llms-full.txt`, `sitemap.xml`, or `robots.txt`, read `docs/agents/findability.md`.

## Voice

Page copy, the missing page, and link labels use the app's words. Before writing them, read `docs/agents/voice.md`.

## Privacy

The privacy page states what the app does. Before changing that page, or anything about storage, location, network, cookies, or contact, read `docs/agents/privacy.md`.

## Pin list page

`pin-list/` is the public file contract for a person and a model. Before changing fields, the example, notes, or the lines the app shows when a file is refused, read `docs/agents/pin-list.md`.

## Pages

Before adding a page, a color, or a typeface, read `docs/agents/pages.md`.
