# Pin list page

`pin-list/index.html` is the public contract for one pin list file. A person can paste the page into a chat, or follow it by hand. A model that opens the URL gets the same rules.

The app repo owns the behavior in `docs/pin-list-file.md` and `src/data/pin-list-file.ts`. A format change updates this page in the same breath as those files.

Keep these identical:

- The example on the page and `pin-list/coastal-walks.pinlist`.
- Field rules: format `map-checklist-pin-list`, version `1`, extension `.pinlist`, name and place limits, `todo` / `done`, hidden.
- The sentences the app shows when it refuses a file. Those sentences are quoted, not paraphrased.

Notes on the page say what a note is for: a short reminder for the visit. That sentence lives here.

The page does not accept an upload. The app does not upload the file. Opening an edited file makes another new list.

Done when a person and a model can write one valid file from this page alone, and a file the app would refuse is described with the app's own sentence.
