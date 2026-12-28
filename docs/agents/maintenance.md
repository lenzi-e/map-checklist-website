# Maintenance

Recurring checks that keep the site, its accounts, and its docs current. They stay on the list. Nothing here gets checked off. This is the one place they live: `TODO.md` points here instead of repeating them.

Staying in sync is not a check. A change in the app (voice, product words, the Privacy screen, the pin list file, the prompt, the icon, the screens) updates this site in the same change, by `voice.md`, `privacy.md`, `pin-list.md`, and `pages.md`. A change to public copy updates each `index.md`, `llms.txt`, `llms-full.txt`, and `sitemap.xml` in the same change, by `findability.md`. This file schedules what goes stale on its own.

A check that finds work does that work in its own commit, then previews from the repo root with `python3 -m http.server` and walks the pages (`pages.md`). Work bigger than a check becomes a `TODO.md` item with a size. A check that finds nothing changes nothing. Wording a person reads, or a privacy claim, waits for the human's approval.

When a check runs, the agent states which checks ran, what changed, and what it skipped and why.

## Each month

### Links

- Every relative link, image, and the example file resolve in the local preview, on every public page and the missing page.
- The TestFlight link opens the public beta.
- The App Store link stays off the public pages until it opens a product page (`docs/plans/website-goes-live.md`).
- The GitHub privacy statement link on Privacy still opens.

Done when no link or image fails.

### Agent docs

- Every path, file, and page that `AGENTS.md`, `README.md`, `TODO.md`, and `docs/agents/` name still exists (`rg` each one), including the app repo paths they name.
- `AGENTS.md` names every public page.
- Two docs do not state the same rule. One owns it and the other links.
- Each `TODO.md` item still has a size, and its deadline and blocker are current.

Done when every path resolves and no rule is stated twice.

## Every three months

Each check reads current sources, compares them with the repo doc, and edits the doc where practice moved. The doc keeps its own rules and voice (`voice.md`).

### Findability practice

Compare `findability.md` with:

- Google Search Central: titles, snippets, canonical URLs, structured data, and robots rules.
- Bing Webmaster Guidelines.
- schema.org for the types the JSON-LD uses, and the Open Graph protocol.
- The `llms.txt` proposal, and how current models read a site.

Once the sitemap is submitted, open Google Search Console and Bing Webmaster Tools and look for crawl errors and pages left out of the index.

Done when the doc matches current practice and the search consoles show no unexplained errors.

### Privacy practice

Compare the website part of `privacy.md` and the Privacy page with:

- GitHub's privacy statement and GitHub Pages docs: what the host logs about a visit.
- The site itself: no cookies, no script that runs except the prompt copy on Make a list (`pages.md`), no form, no analytics, no account.

Done when each website claim on the page is still true.

### Accessibility

Check the public pages, light and dark, against WCAG 2.2 AA: contrast of the tokens in `styles.css`, alt text, one `h1` and heading order, visible focus, and 44px touch targets.

Done when every page passes, or the gap is a `TODO.md` item.

### Language and region

Compare `language-and-region.md` with the app's `~/repos/map-checklist/docs/agents/language-and-region.md`, and check that every page still sets `lang="en"`, `og:locale`, and `inLanguage`, that `styles.css` has no `left` or `right`, and that examples still vary places around the world.

Done when the two docs agree and the pages pass.

### Agent docs practice

Compare `AGENTS.md` and `docs/agents/` with current agent guidance: Anthropic's Claude Code docs and the AGENTS.md convention. `AGENTS.md` stays short and routes to docs instead of repeating them. Each doc ends with a "Done when" a reader can check.

Done when the docs follow current guidance.

## Each year

- The `mapchecklist.app` registration is current and set to renew at the registrar. A lapsed domain takes the site down.
- GitHub Pages still serves the custom domain, `CNAME` matches it, and Enforce HTTPS is on. A `.app` domain only loads over HTTPS.
- The Google Search Console and Bing Webmaster Tools ownership checks still verify.
- `mapchecklistapp@gmail.com` still receives mail.

Done when each check above has run on its schedule, and the doc it compares against reflects what it found.
