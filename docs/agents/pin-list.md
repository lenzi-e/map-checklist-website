# Pin list page

`pin-list/index.html` is the public reference for one pin list file: [For a chat](https://lenzi-e.github.io/map-checklist-website/pin-list/). The link label is For a chat. A person pastes the page into a chat and describes the list they want, or follows it by hand. A model that opens the URL gets the same rules. Sentences follow `voice.md`. The title, the description, and the model files follow `findability.md`.

The app repo owns the behavior in `docs/pin-list-file.md` and `src/data/pin-list-file.ts`. A format change updates this page in the same breath as those files. Screens, plans, and agent notes stay in that repo.

Keep these identical:

- The example on the page and `pin-list/coastal-walks.pinlist`.
- Field rules: format `map-checklist-pin-list`, version `1`, extension `.pinlist`, MIME type `application/vnd.map-checklist.pin-list+json`, UTI `com.erickson.map-checklist.pin-list`, name and place limits, `todo` / `done`, hidden.
- The sentences the app shows when it refuses a file. Those sentences are quoted, not paraphrased.

Notes on the page say what a note is for, and what to write. A note is a short reminder for the visit. It shows on the place and on the pin list. Write the fact you would want in front of you there: which lot, the tide, what to order. One or two sentences. Leave notes out when there is nothing to remember. A description of the place, its history, or its address is not a note. That wording lives on the page.

The page does not accept an upload. The app does not upload the file. Opening an edited file makes another new list.

Done when a person and a model can write one valid file from this page alone, and a file the app would refuse is described with the app's own sentence.
