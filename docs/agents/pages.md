# Pages

Vanilla HTML and CSS. No framework, no package, no script. Shared look lives in `styles.css`. Each page repeats the header and footer because there is no build step. Keep those blocks the same, including the pin mark, the three destinations, and `aria-current` on the page you are on.

## Files

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `pin-list/index.html` | Make a pin list |
| `privacy/index.html` | Privacy |
| `404.html` | Missing page |
| `llms.txt` | Links for models |
| `favicon.svg` | Pin mark |

`.nojekyll` keeps GitHub Pages from running Jekyll, so the HTML is served as written.

Links between pages are relative. The site is a project page, so the public root is `https://lenzi-e.github.io/map-checklist-website/`. Canonical URLs and `llms.txt` use that host. A rename of the repository updates those in the same change.

The download link is `https://apps.apple.com/app/id6821230244`. That is the App Store record. Until Apple lists the app, the URL does not open a product page. There is no other store link.

## Look

Use the custom properties in `styles.css`. They match the app theme: neutral page, warm secondary, brand coral, system font, 17px body, 4px brand bar, 44px touch target. The download control is a capsule in brand with the on-brand label. Code blocks use the warm canvas. Appearance follows the system, light and dark.

Add a color by extending `styles.css`, matched to the app theme. Add a page by the same header, footer, and column. Preview from the repo root with `python3 -m http.server` and walk home, pin list, and privacy, including the download and the example file.

Done when the new page uses this column, these tokens, and relative links, and the three public pages still reach each other.
