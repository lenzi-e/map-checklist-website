# Privacy

The privacy page is the public wording of what Map Checklist does with information: [Privacy](https://mapchecklist.app/privacy/). Sentences follow `voice.md`. The title and the description follow `findability.md`. The app repo (`map-checklist`, beside this one) owns the Privacy screen in `src/components/privacy-content.tsx`. Behavior lives in `docs/agents/privacy-and-security.md`. The app part stays in line with the Privacy screen. The screen states the short facts. This page carries the rest, from the list below. A change on the screen updates this page in the same breath.

The page is one policy in two parts, in this order: The app, then This website. One page, because the app and App Store Connect link to this address. The line under the `h1` names both, then two links jump to the parts. Each part is an `h2` with a rule above it and says only what is true of that part, so a reader never has to work out which one a sentence is about. Say "the app" or "the website", never "it" across parts. The app part has `h3` sections: What the app saves, Deleting your information, Location, Maps and search, Directions, Sharing, and Other companies. Questions and changes is the last `h2` and covers both. Heading `id`s stay as they are when a heading's words change.

It reads like a good privacy policy, not a list of facts. Say who does what: "The app sends Geoapify", "GitHub logs". Join related facts in a short paragraph, and use a list for things saved or sent. Do not explain how the page works. Say "your device", not "this device", because people read the page on a computer too. This page may say backup and sync, which other copy leaves out (`voice.md`).

The site is static. It does not receive a list, a place, or a location. It does not set cookies. The website part may say that this part is what this website does with information, that the site does not ask for places, lists, or location, that it does not set cookies, that it has no accounts, forms, ads, or analytics, and that GitHub Pages hosts the site and GitHub logs a visitor's IP address for security. Do not add analytics, a form, or an account.

## Claims the page may make

Only claims the app actually keeps. The Privacy screen's facts belong on this list. A new fact on that screen joins this list in the same change.

- Places, lists, appearance, and which lists show on the map stay on the device. There is no account and no sync. Delete a place or a list in the app to erase it from this device. Deleting the app erases places and lists. A device backup the person makes may hold a copy, which we cannot see.
- The app has no accounts, ads, or analytics, and no server that stores places or lists.
- Location is while the app is in use, to show the person on the map and how far each place is. Turn location off in the Settings app. The map still works.
- Map tiles stay with the map provider.
- The map comes from Apple Maps on iPhone and iPad. Search does not.
- The first search asks before anything goes to Geoapify, and the Place search switch in the app's Settings changes the answer. With it off, nothing goes to Geoapify, and the person's own places and typed coordinates still work.
- A search the person submits goes to Geoapify with the map area. When the map is centered on the person, that map area is a view of where they are. Typing sends nothing. Notes, pin lists, status, and saved places stay out of the request. The location fix is not its own field. The app rounds the area to about 1 km. The page leaves that detail out.
- A coordinate the person searches for, or a spot they choose on the map for a place, goes to Geoapify to suggest a name, on the same terms.
- A Geoapify request also carries the device's two-letter language and, like any request, the IP address. Geoapify says it generally keeps a successful request for no more than 24 hours.
- Get Directions opens one place in Apple Maps, Google Maps, or Waze. Apple Maps gets the name and coordinates. Google Maps and Waze get the coordinates.
- Share hands one list, or one place as its own list, to the share sheet. The file includes each place's notes and whether it is hidden. Every file carries the same line crediting OpenStreetMap and Geoapify. It leaves out to do or done. The app does not upload the file. The other person's copy stays on their device.
- Save a Copy makes one file with every list and place, including notes, hidden, and to do or done. The person chooses where to keep it, and the app does not upload it. Deleting something in the app does not delete it from a copy they saved.
- Apple Maps, Geoapify, Google Maps, and Waze receive only what those sections name, and only when the person takes that step. Their privacy policies cover what they do with it. The app does not sell this information. The page does not claim those parties keep data the way the app does.

Invent no guarantee the product does not keep. A wider location use, a new search provider, backup, or sync changes this page in the same breath as the app, and the human approves the wording before it ships.

The contact address on the page is the app-only address, `mapchecklistapp@gmail.com`. Support shows the same one. Change it only when the human names a new address.

Done when a person can tell which part they are in from any sentence, the page still names the app and the website as separate parts, the app part is still in line with the Privacy screen and the list above, and the website part still names GitHub Pages as the host.
