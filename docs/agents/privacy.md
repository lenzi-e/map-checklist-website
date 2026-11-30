# Privacy

The privacy page is the public wording of what Map Checklist does with information: [Privacy](https://lenzi-e.github.io/map-checklist-website/privacy/). Sentences follow `voice.md`. The title and the description follow `findability.md`. The app repo (`map-checklist`, beside this one) owns the Privacy screen in `src/components/privacy-content.tsx`. Behavior lives in `docs/agents/privacy-and-security.md`. The app part of this page stays in line with that screen: the same facts, in site copy. A change on the screen updates this page in the same breath.

The page has two parts, in this order. The app, then this website. The opening lines name both, so a reader can tell which part they are in. The app part is an `h2`, and its sections are `h3`: On this device, Location, Maps and search, Directions, and Share. This website is its own `h2`. Contact stays a separate `h2`. The Privacy screen in the app matches the app part only.

The site is static. It does not receive a list, a place, or a location. It does not set cookies. The website part may say that this part is what this website does with information, that the site does not ask for places, lists, or location, that it does not set cookies, and that GitHub Pages hosts the site. Do not add analytics, a form, or an account.

## Claims the page may make

Only claims the app actually keeps. The Privacy screen's facts belong on this list. A new fact on that screen joins this list in the same change.

- Places, lists, appearance, and which lists show on the map stay on the device. There is no account and no sync. Deleting the app erases places and lists.
- Location is while the app is in use, to show the person on the map.
- Map tiles stay with the map provider.
- A search the person starts may ask Apple Maps, including suggestions while typing, with the map area. Geoapify runs only when Apple finds nothing and that copy of the app includes Geoapify search. Geoapify is not asked while typing. Notes, pin lists, status, saved places, and the person's location stay out of the request. Without a map area, Geoapify is asked not to rank by country.
- Get directions opens one place in Apple Maps, Google Maps, or Waze. Apple Maps gets the name and coordinates. Google Maps and Waze get the coordinates.
- Share hands one list, or one place as its own list, to the share sheet. The app does not upload the file. The other person's copy stays on their device.

Invent no guarantee the product does not keep. A wider location use, a new search provider, backup, or sync changes this page in the same breath as the app, and the human approves the wording before it ships.

The contact address on the page is the one Apple has for the app. Change it only when the human names a new address.

Done when the page still names the app and the website as separate parts, the app part is still in line with the Privacy screen and the list above, and the website part still names GitHub Pages as the host.
