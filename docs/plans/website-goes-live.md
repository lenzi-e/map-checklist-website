# Website goes live

When the App Store product page loads, this site stops pointing at the TestFlight beta and points at the store. The pitch, the action lines, the screens, and the three device facts stay. Only the beta words and the install URL change.

The app can launch in the App Store and Google Play on different days. This plan is written for the App Store. Google Play gets the same swap on its own day, and its links and button words are added here once its listing exists.

The app launch morning is in `~/repos/map-checklist/docs/plans/app-store-launch.md`.

## Decisions

### Wait for the store page

The trigger is `https://apps.apple.com/app/id6821230244` loading the Map Checklist product page. That happens on the app's publish day, after the approved build is released. The date is TBD, and the page can take a few hours to load. If review slips, or the store is still catching up, wait. Public pages never name that date.

### One install path for each platform

Until that morning, the install link for iPhone and iPad is `https://testflight.apple.com/join/kmA9HKqn`. After the swap, it is the App Store URL. TestFlight and the App Store are not both on the public site, so a model has one link to give for each platform.

### One store can go first

While one platform is in its store and the other is still in beta, each link says which it is. Beta words come off only for the platform that launched. The header and footer have one link, so while the platforms differ it says Get the app and goes to the install links on Home.

### Findability and voice stay in force

Titles, descriptions, JSON-LD, each page's `index.md`, `llms.txt`, and `llms-full.txt` change in the same edit as the visible sentences. Wording follows `docs/agents/voice.md`. Titles and model files follow `docs/agents/findability.md`.

## The change

All of this is in this repo, in one change:

- Buttons say **Download on the App Store**. Header and footer say **Download**, not Beta, unless [one store goes first](#one-store-can-go-first).
- Every install `href`, plus JSON-LD `installUrl` and `downloadUrl`, becomes `https://apps.apple.com/app/id6821230244`.
- Download keeps the `external` class, the new tab, and the open-in-new mark. The store is still off this site.
- The quiet line returns to “For iPhone and iPad.” Drop “public beta”, “Opens TestFlight.”, and the “listing is not up” line from the pages and from `llms.txt`.
- Each page's `index.md`, `llms.txt`, and `llms-full.txt` quote the store URL and drop the TestFlight URL.
- `docs/agents/pages.md` records the store URL as the only install link for iPhone and iPad. The Home row in `docs/agents/voice.md` matches the live button.
- Remove this item from `TODO.md` when the change ships.

## Done

- The public HTML, each page's `index.md`, `llms.txt`, and `llms-full.txt` contain the store URL and do not contain the TestFlight URL.
- Buttons for iPhone and iPad say Download on the App Store. Header and footer say Download, or Get the app while Android is still in beta.
- A search of the public pages finds no “Opens TestFlight.”, and “Join the beta” only for a platform still in beta.
- This plan may still name the TestFlight link as the one this change replaced.
