# TODO

Work still to build. A design that spans the app lives in the app repo.

## Bugs or pain points

- 

## Check now and then

Recurring checks live in one place: `docs/agents/maintenance.md`.

## Features

Mark each item with a t-shirt size for effort and size of change: XS, S, M, L, or XL. Keep each section in that order, smallest first, except Before Launch, which is in the order the work happens.

### Website

Work to do now, or as soon as the app change it names is done. It does not wait for launch. An item marked _Launch blocker_ has to be done before the app is first submitted to a store.

- **S. Add the Android beta.** When Android testers can join, and not before. Waits on the app's Ship on Android item: `~/repos/map-checklist/TODO.md`. Each page's `index.md`, `llms.txt`, and `llms-full.txt` change in the same edit.
  - Home: the “iPhone and iPad” line, an Android install link beside the TestFlight one, and the JSON-LD, which names only iOS. The first Android beta is a closed test that people join through a Google Group, so the page may need a join step as well as a link.
  - Privacy: the map on Android comes from OpenFreeMap, and what an Android backup copies. Start from the draft in `~/repos/map-checklist/docs/plans/ship-on-android.md#privacy-wording`. The human approves the wording (`docs/agents/privacy.md`).
  - Support: ask for an Android phone or tablet model and version too.
  - Make a list: how to move the file from a computer to an Android device. Today it names only AirDrop.

### Before Launch

Only work that waits for launch goes here, because the app can still change and doing it early would mean doing it again. Anything that can be done now goes under Website. The publish date is TBD. When each step happens, and why: `~/repos/map-checklist/docs/plans/app-store-launch.md`.

- **XS. Match the new icon.** Before the app is submitted for review, 8 days before it publishes. Replace the favicon, the touch icon, and the header icon to match the app's human-designed icon. Waits on the app's Human-created icon and splash screen item: `~/repos/map-checklist/TODO.md`.
- **S. Replace the app screens.** Before the app is submitted for review, 8 days before it publishes. The home page's map, place, pin list, and side menu screens show an older app. The side menu one names a starter list the app has dropped, and the map one is also the link preview. Replace all four from the new store screenshots, and update their alt text when what they show changes. Waits on the app's Capture and verify previews and screenshots item: `~/repos/map-checklist/TODO.md`.
- **S. Website goes live.** Once for each store, on the day the app launches there (TBD). When that store's product page loads, swap its beta link for the store link. If the store page is late, wait. Plan: `docs/plans/website-goes-live.md`.

### After launch ideas

- **L. Translate the site.** Waits on the app's Translate the app item: `~/repos/map-checklist/TODO.md`. Pick the first language with the app, then write a plan first. What it covers: `docs/agents/language-and-region.md`.
