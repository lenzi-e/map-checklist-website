# Map Checklist website

Public pages for [Map Checklist](https://lenzi-e.github.io/map-checklist-website/): a short home page, docs, how to make a list, for a chat, and the privacy policy. GitHub Pages serves the repository root on `main`.

## Preview

From the repository root:

```bash
python3 -m http.server
```

Then open http://127.0.0.1:8000/. Stop the server with Control-C.

## Pages

- `/` home, with the App Store download
- `/docs/` how the app works, for a person and for a model
- `/docs/make-a-list/` how to make a pin list
- `/pin-list/` for a chat: paste the page into a chat so it writes a pin list file
- `/privacy/` what the app does with information

`llms.txt` is the index for models. `llms-full.txt` is those pages in one file. `sitemap.xml` and `robots.txt` are for crawlers. Notes for working in this repo: `AGENTS.md`.
