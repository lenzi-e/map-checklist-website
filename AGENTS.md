Static site on GitHub Pages for Map Checklist. Vanilla HTML and CSS. No build and no framework. The repository root on `main` is the site.

Public pages: home (`index.html`), Make a list (`docs/make-a-list/index.html`), privacy policy (`privacy/index.html`), Support (`support/index.html`). The example pin list file is `pin-list/coastal-walks.pinlist`. `llms.txt` links each page's `index.md`. `llms-full.txt` is those pages in one file. Agent docs under `docs/agents/` are for working in this repo.

## Findability

Search engines and models should find and quote the site, especially the home page and Make a list. Before changing a public page, a title, a description, a heading, `llms.txt`, `llms-full.txt`, a page `index.md`, `sitemap.xml`, or `robots.txt`, read `docs/agents/findability.md`.

## Audience

Picture someone exploring: on vacation, new to a town, or seeing their own town again. Page copy, examples, and ideas for the site start from that person (`docs/agents/voice.md`).

## Voice

Page copy, the missing page, and link labels use the app's words. Before writing them, read `docs/agents/voice.md`.

## Privacy

The privacy page states what the app does, then what this website does. Before changing that page, or anything about storage, location, network, cookies, or contact, read `docs/agents/privacy.md`.

## Pin list file

The file rules are on Make a list. Before changing fields, the example, notes, or the lines the app shows when a file is refused, read `docs/agents/pin-list.md`.

## Pages

Before adding a page, a color, a typeface, or a rule in `styles.css`, read `docs/agents/pages.md`.

## Language and region

Copy is US English and the site is not translated yet. Pages stay plain, whole-sentence English, with logical CSS, so another language can come later. Before adding copy, a rule in `styles.css`, or a language: `docs/agents/language-and-region.md`.

## Maintenance

Recurring checks (links, agent docs, findability, privacy, accessibility, and yearly domain and account checks): `docs/agents/maintenance.md`. Staying in sync with the app is not one of them. That happens in every change.

## TODO

Work still to build: `TODO.md`.
