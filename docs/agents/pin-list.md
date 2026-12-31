# Pin list file

The public rules are on Make a list (`docs/make-a-list/index.html`). There is no separate pin list file page. A person writes one `.pinlist` file from that page, or a model does, then opens it in the app. Sentences follow `voice.md`. The title, the description, and the model files follow `findability.md`.

The app repo owns the behavior in `docs/pin-list-file.md` and `src/data/pin-list-file.ts`. A format change updates Make a list in the same breath as those files. Screens, plans, and agent notes stay in that repo.

The full copy is a different format with the same extension. Its public rules are on Support (`#full-copy-format`), and the app repo owns them in `docs/full-copy-file.md`. Keep it off Make a list, because AI chats follow that page and would write the wrong file.

Keep these identical:

- The example on Make a list and `pin-list/coastal-walks.pinlist`.
- Field rules: format `map-checklist-pin-list`, version `1`, extension `.pinlist`, MIME type `application/vnd.map-checklist.pin-list+json`, UTI `com.erickson.map-checklist.pin-list`, name, credits, place, and size limits, and hidden. Credits is a line the app writes and never reads. The file does not hold status. Every place starts as to do. A status in the file is ignored.
- The sentences the app shows when it refuses a file. Those sentences are quoted, not paraphrased.
- The prompt Copy this prompt copies on Make a list and the text Copy Prompt copies in the app (`src/data/pin-list-prompt.ts`), word for word. The prompt links this page for the file rules and does not repeat them, so the rules change here only. Change the prompt in the app first, then paste its text here. A model follows the whole page from that link, so the page carries every rule the prompt leaves out. A rule only a chat needs, such as how to name the list or choose coordinates, goes under For an AI chat. The prompt names that section, so its heading stays, and a new heading changes the prompt too. More Help under Copy Prompt in the app opens `#stuck`. Older builds open `#ai-chat`, on the line that copies the prompt. Both `id`s stay.

The file stays locale-free: UTF-8, numbers as JSON numbers with a period, and names and notes in any language. Examples on Make a list may use places anywhere. See `language-and-region.md`.

Notes on Make a list is one short line for a person. A note is a short reminder for the visit. It shows on the place and on the pin list. Notes from an AI chat, under For an AI chat, says what a chat writes: why this place is worth the visit, in one or two specific sentences, the way a friend who has been there would say it. The full wording lives on the page.

The page does not accept an upload. The app does not upload the file. Opening an edited file makes another new list.

Done when Copy this prompt copies the app's prompt word for word, a person and a model can write one valid file from Make a list alone, and a file the app would refuse is described with the app's own sentence.
