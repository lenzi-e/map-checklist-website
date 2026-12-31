# Voice

How we write anything a person reads on this site. Same voice as the Map Checklist app.

Upstream, in the app repo:

- Voice: `~/repos/map-checklist/docs/agents/voice-and-tone.md`
- Product words: `~/repos/map-checklist/GLOSSARY.md`

This file is the site's copy of the words a page may use, so it is enough for most writing. Read the two above when an app change reaches the site, or when a word you need is not here. When they change, update this file in the same change. Privacy claims the site may publish live in `privacy.md`, and they stay factual to the app.

## Voice

Voice stays the same. Tone flexes with the moment.

Cheerful friend who respects your time: warm, brief, on your side. Bigger idea, fewer words. Scan first, read second. Playful as a wink, not a bit.

## Who we picture

Someone out exploring. They might be:

- On vacation, with a few days and a list of things to see.
- New to a town, finding their coffee shop, park, and grocery store.
- Re-exploring their own town: the trail they never walked, the restaurant everyone mentions.

Page copy, examples, list names, notes, alt text, the missing page, and ideas for the site start from one of these people. Lists sound like theirs ("Lisbon in 3 days", "New neighborhood", "Saturday hikes near home"), and notes sound like a tip from a friend ("Go at sunset.", "Cash only."). Leave out errands, work, and generic data ("Place 1", "Test list"). Vary the towns and cities around the world, not only one country. The prompt and the list name example under For an AI chat are the exception: they use the app's ideas, which are places in the US for now.

The example file, the prompt, and the four screens come from the app. A change to them starts there.

## Write

- Everyday words and contractions. Lead with the point. One idea per line when you can.
- Address the person as you. Use we for the product team. The app is not "I". For a generic third person, prefer they, or name the role.
- Active voice. Buttons name the action and take no period.
- Sentence-style capitalization for the site's own headings, buttons, and links. Write an app label the way the app shows it today: Map, Settings, Appearance, Privacy, New List, Add Place, New Place, Add List, Share, Save a Copy, Open File, Duplicate, Done, Save, Cancel, Get Directions, Change Location, Copy Prompt, More Help, Let's Go. The app uses Title Case for its titles, buttons, and rows.
- No dashes as punctuation: no em dash, en dash, or hyphen between words or clauses. A hyphen inside a word stays (to-do, built-in). A period, a comma, or a colon can join a thought. A real name keeps its own punctuation.

## Product words

A collection of places is a pin list. A map pin in product copy is a place. Say make a list, and New List. Do not say create a list.

| Say | For |
| --- | --- |
| pin list | A named collection of places |
| pin list file | One pin list as a `.pinlist` file. The rules are on Make a list. |
| full copy | Every pin list and place in one file, with what is done. Page copy says a copy of everything. The format is on Support. |
| place | One place on one pin list: a name, coordinates, notes, to do or done, and whether it is hidden |
| to do, done | Status in the app. The pin list file does not hold it. Every place starts as to do. |
| hidden | Off the map. Not a status, and not notes. |
| notes | The sentences on Make a list. A short reminder for the visit, shown on the place and on the pin list. From an AI chat, it says why this place is worth the visit. Not an address, or the list name again. |
| side menu | Where the lists are. The control is Open Side Menu. |
| New List | Adds a pin list you name |
| Add Place | On a pin list, opens Search on the Map to find places for that list |
| New Place | Adds a place. From the map, you choose a list. |
| Add List | Opens a pin list file as a new list, or adds its places to a list you already have |
| Copy Prompt | On New List and New Place, under Ask an AI Chat. Copies the prompt for an AI chat. |
| Share | Sends one list you choose, or one place as its own list |
| Save a Copy | In Settings. Makes the full copy, and the person chooses where to keep it. |
| Open File | In Settings and on the first screen. Opens a full copy or a pin list file. |
| Duplicate | Copies one pin list, including notes, status, and hidden |
| Get Directions | Opens one place in Apple Maps, Google Maps, or Waze |
| Place search | The switch in the app's Settings that lets a search go to Geoapify. Only the privacy page names it. |
| lists to start | The first screen: "Pick one or more lists to start." Then "Let's Go". |

The first screen of the app says "A to-do list for places", then "Coffee shops, new restaurants, vacation spots. Check each off once you've been."

Leave these out of product copy: checklist as the word for a pin list, pin, location, POI, drawer, hamburger, pack, starter pack, export, backup, sync, completed.

The six lists to start live in the app (`SEED_PIN_LISTS`). Make a list does not name them.

## Writing for translation

Copy is US English for now. Write it so a second-language reader gets it on the first read and a translator can carry it over. These match the app's `docs/agents/voice-and-tone.md`.

- US spelling ("color", "favorite").
- Plain words over idioms, sports metaphors, and puns that only work in English. A wink still works when it is plain.
- One whole sentence per idea. Do not glue fragments together, or build a sentence from pieces in markup, so a translator can reorder the words.
- Spell the month in a date ("January 12"), never `1/12`.
- Do not bake a unit into copy, because readers use miles or kilometers. Say it in a form that works for both ("a short walk"), or name both units.
- Names in an example may use any script.
- Alt text and link labels are real words, not file names.

Layout and what a second language needs: `language-and-region.md`.

## Privacy facts

State what the product does. Invent no guarantee the product does not keep. One claim per line.

Lines any page may use:

- Your places and lists stay on this device.
- Works without an account.
- There is no sync.
- Deleting the app erases your places and lists.
- The app does not upload the file.
- Their copy stays on their device.
- Location shows you on the map and how far each place is.

Anything wider, including maps, search, and directions, is only on the privacy page, and only as `privacy.md` allows.

## Tone

| Moment | Write |
| --- | --- |
| Home | Headline, short why, one beta link, the action lines, four screens of the app (the map, a place, a pin list, the side menu), the three device facts, a second beta link, then Make a list. Home may name Get Directions. It does not name Apple Maps, Google Maps, Waze, or search. |
| Make a list | Plain and exact. A model reads it first, then a person making a list. It offers the prompt for an AI chat and never pushes a chat. The parts and their order: `pages.md`. |
| Missing page | "This page is missing." |
| Refused file | The app's own sentence, quoted. |
| Privacy | Verifiable fact, in plain sentences that read like a person wrote them. The app and the website are separate parts (`privacy.md`). |

## Done

Every public sentence:

1. The point lands in one glance.
2. A missing page or a refused file names what happened.
3. Privacy lines stay true and specific.
4. Humor removed still leaves a clear line.
5. The sentence uses the product words above.
6. No dashes as punctuation.
7. Any example pictures someone exploring (Who we picture).
