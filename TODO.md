# TODO

Work still to build. A design that spans the app lives in the app repo.

Mark each item with a t-shirt size for effort and size of change: XS, S, M, L, or XL. Keep each section in that order, smallest first.

Recurring checks live in one place: `docs/agents/maintenance.md`.

## Bugs or pain points

## Features

### Before launch

These have to be done before the app is submitted for review, 8 days before it publishes. The publish date is TBD.

- **XS. Match the new icon.** Before the app is submitted for review, and after it gets its human-designed icon, replace the favicon, the touch icon, and the header icon to match. Waits on the app's human-created icon item: `~/repos/map-checklist/TODO.md`.
- **XS. Submit the sitemap.** Add `https://mapchecklist.app/` in Google Search Console and Bing Webmaster Tools, and submit `https://mapchecklist.app/sitemap.xml` in each. A human does this, because it needs a sign-in and a DNS or file check.
- **XS. Publish Privacy and Make a list for open map search.** The change is committed and not pushed, because it describes an app release that is not out yet. Push it when that release reaches people, and set that day as the date on the privacy page (`privacy/index.html`, `privacy/index.md`) and in `sitemap.xml`. Until then, a push of anything else sends it too.
- **XS. Match the app's Title Case labels.** The app is moving its titles, buttons, and rows to Title Case. When it shows them, change "Change location" to "Change Location" on Make a list, and "Get directions" to "Get Directions" on Privacy where it names the button. Update each `index.md`, `llms-full.txt`, `sitemap.xml`, and the labels in `docs/agents/voice.md` and `docs/agents/privacy.md` in the same change. "Place search" is a switch, so it stays. "Get directions to your saved places." on the home page is a sentence, so it stays. Waits on the app's Make the words match item: `~/repos/map-checklist/TODO.md`.
- **S. Replace the app screens.** The home page's map, place, pin list, and side menu screens show an older app. The side menu one names a starter list the app is dropping, and the map one is also the link preview. Replace all four from the new store screenshots, and update their alt text when what they show changes. Waits on the app's starter lists and store screenshots items: `~/repos/map-checklist/TODO.md`.

### Launch day

- **S. Website goes live.** On the app's publish day (TBD), once the App Store product page loads, swap every install link from TestFlight to the store. If the store page is late, wait. Plan: `docs/plans/website-goes-live.md`.

### After launch ideas

- **XS. Google Play link.** After the app ships on Android, add a Google Play install link next to the iPhone install link. Waits on the app's Ship on Android item: `~/repos/map-checklist/TODO.md`.
- **L. Translate the site.** Waits on the app's Translate the app item: `~/repos/map-checklist/TODO.md`. Pick the first language with the app, then write a plan first. What it covers: `docs/agents/language-and-region.md`.
