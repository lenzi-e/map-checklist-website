# Pin list file

The public rules are on Make a list (`docs/make-a-list/index.html`). There is no separate pin list file page. A person writes one `.pinlist` file from that page, or a model does, then opens it in the app. Sentences follow `voice.md`. The title, the description, and the model files follow `findability.md`.

The app repo owns the behavior in `docs/pin-list-file.md` and `src/data/pin-list-file.ts`. A format change updates Make a list in the same breath as those files. Screens, plans, and agent notes stay in that repo.

Keep these identical:

- The example on Make a list and `pin-list/coastal-walks.pinlist`.
- Field rules: format `map-checklist-pin-list`, version `1`, extension `.pinlist`, MIME type `application/vnd.map-checklist.pin-list+json`, UTI `com.erickson.map-checklist.pin-list`, name, place, and size limits, and hidden. The file does not hold status. Every place starts as to do. A status in the file is ignored.
- The sentences the app shows when it refuses a file. Those sentences are quoted, not paraphrased.
- The prompt under Make a list with an AI chat and the text Copy Prompt copies in the app (`src/data/pin-list-prompt.ts`), word for word. The prompt links this page for the file rules and does not repeat them, so the rules change here only. Change the prompt in the app first, then paste its text here. Write the file is the checklist a model follows from that link, so it carries every rule the prompt leaves out, such as how to name the list.
- The steps under Make a list with an AI chat and the numbered steps on New List in the app. Same order, same words, same control names. The page adds the first step (opening New List) and the last (Save). The app's help link under Copy Prompt opens `#ai-chat`, so that `id` stays wherever the section sits.

The file stays locale-free: UTF-8, numbers as JSON numbers with a period, and names and notes in any language. Examples on Make a list may use places anywhere. See `language-and-region.md`.

Notes on Make a list say what a note is for, and what to write. A note is a short reminder for the visit. It shows on the place and on the pin list. Write the fact you would want in front of you there: which lot, the tide, what to order. One or two sentences, the way a friend who has been there would say it. A note does not repeat the list name or why the list exists, since the person already knows both, and skips praise like must-see. Leave notes out when there is nothing to remember. A description of the place, its history, or its address is not a note. That wording lives on the page.

The page does not accept an upload. The app does not upload the file. Opening an edited file makes another new list.

Done when someone who has never used an AI chat can get a list into the app from the steps alone, a person and a model can write one valid file from Make a list alone, and a file the app would refuse is described with the app's own sentence.
