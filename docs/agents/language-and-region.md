# Language and region

How the site stays ready for another language and region before it is translated. The app's rules are the source: `~/repos/map-checklist/docs/agents/language-and-region.md`. When they change, update this file in the same change.

## Today

- The site is US English. It is not translated.
- Every page sets `<html lang="en">`, `og:locale` is `en_US`, and the JSON-LD `inLanguage` is `en`.
- There are no `hreflang` links and no language switcher. They wait for a real second language. A link to a page that does not exist would be wrong.
- The example pin list file is already locale-free: UTF-8, JSON numbers, and names in any language. It makes no promise about US places only.

We are not translating yet. We do the cheap parts now, so a translation later is finishing work and not a rewrite.

## Do now, in every change

- **Plain English.** Follow Writing for translation in `voice.md`. A second-language reader gets it on the first read, and a translator can carry it over.
- **Whole sentences.** Each sentence on a page stands alone. Do not build a sentence from pieces in markup, so a translator can reorder the words.
- **Dates** spell the month ("January 12"), never `1/12`. Dates in `sitemap.xml` stay ISO (`2026-12-12`).
- **Units** are not baked into examples. When copy needs a distance, say it in a form that works for both ("a short walk") or name both units.
- **Places around the world.** Examples, list names, and notes vary the towns and cities (`voice.md`). Coordinates always use a period as the decimal mark and are numbers, because the pin list file is JSON.
- **Any script.** Examples may use names in other scripts. The page font is the system font stack, which covers them. Do not set a font that lacks other scripts.
- **Start and end, not left and right.** `styles.css` uses logical properties (`inset-inline-start`, `padding-inline-start`, `margin-inline-start`), so a right-to-left page mirrors. A new rule does the same.
- **Room to grow.** Text has no fixed width or height. Translated text runs longer, so headings and buttons wrap.
- **Alt text and link labels** are real words in the page's language, not file names.

## Not yet

No second language, no language folders such as `/es/`, no `hreflang`, no translated `index.md`, and no translated `llms.txt`. The app is not translated, so a translated site would describe an app nobody can use in that language.

## When a first language is chosen

Write a plan in `docs/plans/` before any page. It covers:

- The app's first language and region, which this site follows.
- The URL shape, such as `/es/`, with the English pages kept at the root.
- For each page: `lang`, `og:locale`, `inLanguage`, a canonical per language, and `hreflang` pairs including `x-default`, all in the same change (`findability.md`).
- A translated `index.md` per page, `llms.txt`, `llms-full.txt`, and `sitemap.xml` entries.
- The product words in that language, matched to the app's glossary (`voice.md`).
- The refused file lines, quoted from the app in that language, and the prompt exactly as the app copies it (`pin-list.md`).
- A privacy page in that language that says the same facts (`privacy.md`). The human approves the wording.
- The shared header and footer, the same in every language page.

## Done when

1. Every page has the right `lang`, `og:locale`, and `inLanguage` for its language.
2. No new `left` or `right` rule in `styles.css`.
3. Copy is plain, in whole sentences, with dates spelled out.
4. Examples vary places around the world.
