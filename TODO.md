# TODO

Work still to build. A design that spans the app lives in the app repo.

Mark each item with a t-shirt size for effort and size of change: XS, S, M, L, or XL. Keep each section in that order, smallest first.

## Bugs or pain points

-

## Features

### Before launch

These have to be done before the January 4 submission.

- **XS. Match the new icon.** Before the January 4 submission, after the app gets its human-designed icon, replace the favicon, the touch icon, and the header icon to match. Waits on the app's human-created icon item: `~/repos/map-checklist/TODO.md`.
- **XS. Submit the sitemap.** Once the custom domain loads, add the site in Google Search Console and Bing Webmaster Tools, and submit `sitemap.xml` in each. A human does this, because it needs a sign-in and a DNS or file check. Until the domain is live, search engines ignore this repo's `robots.txt` and `sitemap.xml`, because they read them from the host root. Waits on the custom domain item below.
- **S. Custom domain.** Before launch. Pick and register a domain for the GitHub Pages site, then point it at the site with HTTPS loading. Waits on the human naming and registering the domain. That domain becomes the public host, so the `robots.txt` in this repo is the file crawlers read. Absolute URLs move to that host in one change, and the app's Privacy and Support links move with them. Best done before the January 4 submission, so App Store Connect gets the final privacy and support URLs. Plan: `docs/plans/custom-domain.md`.

### Launch day

- **S. Website goes live.** On the morning of Tuesday, January 12, 2027 (US Pacific), once the App Store product page loads, swap every install link from TestFlight to the store. If the store page is late, wait. Plan: `docs/plans/website-goes-live.md`.

### Site

- **S. Ready prompt on Make a list.** Make a list offers a prompt a person copies into an AI chat they already use, such as a list of coffee in Seattle, so the chat writes a pin list file. The app's Copy a prompt uses the same words, so write them together. Item: `~/repos/map-checklist/TODO.md`.

### After launch ideas

- **XS. Google Play link.** After the app ships on Android, add a Google Play install link next to the iPhone install link. Waits on the app's Ship on Android item: `~/repos/map-checklist/TODO.md`.
