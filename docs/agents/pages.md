# Pages

Vanilla HTML and CSS. No framework and no package. Shared look lives in `styles.css`. Each page repeats the header and footer because there is no build step. Keep those blocks the same, including the app icon, the destinations, and `aria-current` on the page you are on.

The only `script` is JSON-LD structured data. It does not run. Titles, descriptions, and the files models read: `findability.md`. Wording: `voice.md`.

## Files

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `docs/make-a-list/index.html` | Make a list |
| `pin-list/coastal-walks.pinlist` | Example file |
| `privacy/index.html` | Privacy |
| `404.html` | Missing page |
| `llms.txt` | Index for models |
| `llms-full.txt` | Public pages in one file |
| `sitemap.xml` | Indexable URLs |
| `robots.txt` | Crawl rules |
| `favicon.svg` | Pin mark, browser tab |
| `images/icon-light.png` | App icon, light |
| `images/icon-dark.png` | App icon, dark |
| `images/apple-touch-icon.png` | Home screen icon |
| `images/map.jpg` | The map |
| `images/place.jpg` | A place |
| `images/list.jpg` | A pin list |
| `images/menu.jpg` | The side menu |

Header and footer destinations: Make a list, Privacy. The app icon links home. Subpage footers also link Home.

`.nojekyll` keeps GitHub Pages from running Jekyll, so the HTML is served as written.

Links between pages are relative. The site is a project page, so the public root is `https://lenzi-e.github.io/map-checklist-website/`. Canonical URLs, `llms.txt`, and the sitemap use that host. A rename of the repository updates those in the same change.

The download link is `https://apps.apple.com/app/id6821230244`. That is the App Store record. Until Apple lists the app, the URL does not open a product page. There is no other store link.

Make a list is the pin list file. Most of the page is the fields, one example, and the lines the app shows when it refuses a file. There is no separate pin list file page. A format change updates that page in the same breath. See `voice.md` and `pin-list.md`.

## Look

Use the custom properties in `styles.css`. They match the app theme: neutral page, warm secondary, brand coral, system font, 17px body, 13px footnote, 4px brand bar, 26px grouped corner, lifted shadow, 44px touch target. The download control is a capsule in brand with the on-brand label. The two device facts sit on the warm canvas, the way a grouped section sits on a page. Code blocks use that same warm canvas. Appearance follows the system, light and dark.

The header mark is the app icon, light or dark with the system. The tab icon is the pin mark. Home screen bookmarks use the light icon. Home shows four screens from the app: the map, a place, a pin list, and the side menu. Those files are the current app icon and store screenshots. When the app icon or those screens change, replace the files here in the same change.

Add a color by extending `styles.css`, matched to the app theme. Add a page by the same header, footer, and column. Preview from the repo root with `python3 -m http.server` and walk home, make a list, and privacy, including the download and the example file.

Done when the new page uses this column, these tokens, and relative links, and the public pages still reach each other.
