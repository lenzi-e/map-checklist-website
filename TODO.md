# TODO

Work still to build. A design that spans the app lives in the app repo.

## Bugs or pain points

## Check now and then

Recurring checks live in one place: `docs/agents/maintenance.md`.

## Features

Mark each item with a t-shirt size for effort and size of change: XS, S, M, L, or XL. Keep each section in that order, smallest first, except Before Launch, which is in the order the work happens.

### Website

Work to do now, or as soon as the app change it names is done. It does not wait for launch. An item marked _Launch blocker_ has to be done before the app is submitted to the App Store.

- **XS. Submit the sitemap.** _Launch blocker._ Add `https://mapchecklist.app/` in Google Search Console and Bing Webmaster Tools, and submit `https://mapchecklist.app/sitemap.xml` in each. A human does this, because it needs a sign-in and a DNS or file check.
- **XS. Line up Privacy with the open map search release.** _Launch blocker._ Privacy and the `credits` field on Make a list describe the app's latest changes, which are not in a release yet. The human chose that on December 29, 2026, for now. When the release reaches people, TestFlight testers included, check both pages against that build. If the wording changes, update the date on the privacy page (`privacy/index.html`, `privacy/index.md`), in `llms-full.txt`, and in `sitemap.xml`.
- **XS. Match the app's Title Case labels.** The app is moving its titles, buttons, and rows to Title Case. When it shows them, change "Change location" to "Change Location" on Make a list, and "Get directions" to "Get Directions" on Privacy where it names the button. Update each `index.md`, `llms-full.txt`, `sitemap.xml`, and the labels in `docs/agents/voice.md` and `docs/agents/privacy.md` in the same change. "Place search" is a switch, so it stays. "Get directions to your saved places." on the home page is a sentence, so it stays. Waits on the app's Make the words match item: `~/repos/map-checklist/TODO.md`.

### Before Launch

Only work that waits for launch goes here, because the app can still change and doing it early would mean doing it again. Anything that can be done now goes under Website. The publish date is TBD. When each step happens, and why: `~/repos/map-checklist/docs/plans/app-store-launch.md`.

- **XS. Match the new icon.** Before the app is submitted for review, 8 days before it publishes. Replace the favicon, the touch icon, and the header icon to match the app's human-designed icon. Waits on the app's Human-created icon and splash screen item: `~/repos/map-checklist/TODO.md`.
- **S. Replace the app screens.** Before the app is submitted for review, 8 days before it publishes. The home page's map, place, pin list, and side menu screens show an older app. The side menu one names a starter list the app is dropping, and the map one is also the link preview. Replace all four from the new store screenshots, and update their alt text when what they show changes. Waits on the app's Replace the copied starter lists and Capture and verify previews and screenshots items: `~/repos/map-checklist/TODO.md`.
- **S. Website goes live.** On the app's publish day (TBD), once the App Store product page loads, swap every install link from TestFlight to the store. If the store page is late, wait. Plan: `docs/plans/website-goes-live.md`.

### After launch ideas

- **XS. Google Play link.** After the app ships on Android, add a Google Play install link next to the iPhone install link. Waits on the app's Ship on Android item: `~/repos/map-checklist/TODO.md`.
- **L. Translate the site.** Waits on the app's Translate the app item: `~/repos/map-checklist/TODO.md`. Pick the first language with the app, then write a plan first. What it covers: `docs/agents/language-and-region.md`.
