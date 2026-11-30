# Pages

Vanilla HTML and CSS. No framework and no package. Shared look lives in `styles.css`. Each page repeats the header and footer because there is no build step. Keep those blocks the same, including the pin mark, the destinations, and `aria-current` on the page you are on.

The only `script` is JSON-LD structured data. It does not run. Titles, descriptions, and the files models read: `findability.md`. Wording: `voice.md`.

## Files

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `docs/index.html` | Docs |
| `docs/make-a-list/index.html` | How to make a list |
| `pin-list/index.html` | For a chat |
| `privacy/index.html` | Privacy |
| `404.html` | Missing page |
| `llms.txt` | Index for models |
| `llms-full.txt` | Public pages in one file |
| `sitemap.xml` | Indexable URLs |
| `robots.txt` | Crawl rules |
| `favicon.svg` | Pin mark |

Header and footer destinations: Docs, Make a list, For a chat, Privacy. The pin mark links home. Subpage footers also link Home.

`.nojekyll` keeps GitHub Pages from running Jekyll, so the HTML is served as written.

Links between pages are relative. The site is a project page, so the public root is `https://lenzi-e.github.io/map-checklist-website/`. Canonical URLs, `llms.txt`, and the sitemap use that host. A rename of the repository updates those in the same change.

The download link is `https://apps.apple.com/app/id6821230244`. That is the App Store record. Until Apple lists the app, the URL does not open a product page. There is no other store link.

How to make a list uses the controls the app shows: New List, Add Place, New Place, Edit Place, Add notes, Update notes, Duplicate, Share, Add List, Let's go. The six lists on that page are the starter pin lists. A rename, or a new way to make a list, updates that page in the same breath. See `voice.md`.

Add notes on that page, and the notes lines on Docs, match the notes rule on For a chat.

## Look

Use the custom properties in `styles.css`. They match the app theme: neutral page, warm secondary, brand coral, system font, 17px body, 4px brand bar, 44px touch target. The download control is a capsule in brand with the on-brand label. Code blocks use the warm canvas. Appearance follows the system, light and dark.

Add a color by extending `styles.css`, matched to the app theme. Add a page by the same header, footer, and column. Preview from the repo root with `python3 -m http.server` and walk home, docs, how to make a list, pin list, and privacy, including the download and the example file.

Done when the new page uses this column, these tokens, and relative links, and the public pages still reach each other.
