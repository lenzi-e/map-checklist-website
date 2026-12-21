# Pages

Vanilla HTML and CSS. No framework and no package. Shared look lives in `styles.css`. Each page repeats the header and footer because there is no build step. Keep those blocks the same, including the app icon, the destinations, and `aria-current` on the page you are on.

The only `script` is JSON-LD structured data. It does not run. Titles, descriptions, and the files models read: `findability.md`. Wording: `voice.md`.

## Files

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `index.md` | Home, for models |
| `docs/make-a-list/index.html` | Make a list |
| `docs/make-a-list/index.md` | Make a list, for models |
| `pin-list/coastal-walks.pinlist` | Example file |
| `privacy/index.html` | Privacy |
| `privacy/index.md` | Privacy, for models |
| `support/index.html` | Support |
| `support/index.md` | Support, for models |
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

Header and footer destinations: Make a list, Privacy, Support, Beta. The app icon links home. Subpage footers also link Home. Beta is off-site, so it never gets `aria-current`. It uses the `external` class, opens in a new tab, and shows an open-in-new mark.

`.nojekyll` keeps GitHub Pages from running Jekyll, so the HTML is served as written.

Links between pages are relative. The public root is the custom domain `https://mapchecklist.app/`, set in the Pages settings and in `CNAME`. Canonical URLs, JSON-LD, `llms.txt`, each `index.md`, and the sitemap use that host. A change of domain updates those and `CNAME` in the same change.

The install link is `https://testflight.apple.com/join/kmA9HKqn`. That is the public TestFlight beta. Buttons say Join the beta and open in a new tab. The App Store record is `https://apps.apple.com/app/id6821230244`. It does not open a product page yet. Keep it off the public pages until the store page loads. The swap is `docs/plans/website-goes-live.md`.

Make a list is the pin list file, laid out as a reference page. Its first reader is a model sent there by the prompt, and its second is a person making a list. That person may write the file by hand, often someone who codes, or want a chat to write it. The page serves both and does not push a chat. A model reads from the top, so the page opens with the file facts and Write the file, the checklist the model follows. Then one example, the fields, the rules for notes and coordinates, and the lines the app shows when it refuses a file. Each rule sits in one section, so a model or a link can cite it by its heading. Make a list with an AI chat, the beginner steps and the prompt, comes last. One light line under the lede offers it, and the app's More help opens it. There is no separate pin list file page. A format change updates that page in the same breath. See `voice.md` and `pin-list.md`.

## Look

Use the custom properties in `styles.css`. They match the app theme: neutral page, warm secondary, brand coral, system font, 17px body, 13px footnote, 4px brand bar, 26px grouped corner, lifted shadow, 44px touch target. The install control is a capsule in brand with the on-brand label. The three device facts sit on the warm canvas, the way a grouped section sits on a page. Code blocks use that same warm canvas. Appearance follows the system, light and dark.

The header mark is the app icon, light or dark with the system. The tab icon is the pin mark. Home screen bookmarks use the light icon. Home shows four screens from the app: the map, a place, a pin list, and the side menu. Those files are the current app icon and store screenshots. When the app icon or those screens change, replace the files here in the same change.

Use `start` and `end` in `styles.css`, never `left` and `right`, and set no fixed text width, so a right-to-left language mirrors and longer text wraps (`language-and-region.md`). Every page sets `<html lang="en">`.

Add a color by extending `styles.css`, matched to the app theme. Add a page by the same header, footer, and column. Preview from the repo root with `python3 -m http.server` and walk home, make a list, and privacy, including the beta link and the example file.

Done when the new page uses this column, these tokens, and relative links, and the public pages still reach each other.

The missing page is served at whatever address was not found, so its relative links would break on a nested path. `404.html` sets `<base href="/">` to keep the styles, images, and links working, because the site sits at the root of its domain.
