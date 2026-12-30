# Findability

Search engines and models are part of the audience. The pages they should find and quote are the home page, Make a list, Privacy, and Support.

Wording follows `voice.md`. A title, a description, and a heading use those product words, and they match a sentence a person can see on the page.

## On every public page

- One `h1`. Sections go `h2`, then `h3`. The home `h1` stays "A to-do list for places". Make a list says that task in the `h1`. Heading `id`s stay stable, so a link can cite a section.
- `title` is unique and names Map Checklist.
- `meta name="description"` is unique and matches a sentence on the page.
- `link rel="canonical"` is the public URL on `https://mapchecklist.app/`, with a trailing slash. A change of domain updates every canonical in the same change.
- `meta name="robots"` asks to be indexed, with long snippets. The missing page is `noindex`.
- Open Graph: `og:site_name` Map Checklist, `og:type` website, `og:title`, `og:description`, `og:url` equal to the canonical, `og:locale` en_US. `og:image` is `https://mapchecklist.app/images/map.jpg`. `og:image:alt` is the map caption on the home page. `og:image:type` is `image/jpeg`. `og:image:width` is 800. `og:image:height` is 1739.
- A Twitter card `summary` with that same title and description.
- `link rel="alternate"` with `type="text/markdown"` to that page's `index.md`, as a relative link. `link rel="describedby"` to `llms.txt`, as a relative link. GitHub Pages does not set a `Link` header, so these elements are how a client finds the files.
- JSON-LD in `script type="application/ld+json"`. It repeats visible facts. It invents no price, rating, review, or person name. It does not run. The one script that runs is in `pages.md`.
- The same header and footer as the other pages, with `aria-current` on the page you are on.
- No breadcrumb on any page, and no `BreadcrumbList` in the JSON-LD. The site is one level deep, and the header links home.

Links between pages stay relative, so a page reads the same from a local preview and from the domain. The missing page is the exception: it sets `<base href="/">`.

Language: `<html lang="en">`, `og:locale` `en_US`, and JSON-LD `inLanguage` `en` on every page. No `hreflang` until a second language ships (`language-and-region.md`).

## Files models and crawlers read

| File | Job |
| --- | --- |
| `index.md` beside each public page | The visible sentences of that page. The `h1` matches the page. The line under it is the public URL to cite. `llms.txt` links here. |
| `llms.txt` | Index for models. The `h1` is Map Checklist. The blockquote is the home line. A line above the pages says the links are markdown and the public URL is the line to cite. Each page link points at that page's `index.md` and has a note a model can quote. `## Optional` is for the example file and the full text. |
| `llms-full.txt` | The public pages in one file, built from each `index.md` by the command below. Never edited by hand, and no need to read it. |
| `sitemap.xml` | Every indexable URL. `lastmod` is the date that URL's public copy last changed, as `2026-12-12`. Not the example file, not the markdown files, and not working notes. |
| `robots.txt` | Points at the sitemap, and asks crawlers to skip `docs/agents/`, `docs/plans/`, `AGENTS.md`, `TODO.md`, and `README.md`. |

A change to public copy updates that page's `index.md`, and `llms.txt` when its note no longer fits, rebuilds `llms-full.txt`, and sets `lastmod` on the URLs whose copy changed, all in the same change. A new public page also joins the command below, `llms.txt`, `sitemap.xml`, the header, and the footer.

Rebuild `llms-full.txt` from the repo root. Each heading moves down one level, under the file's own `h1`:

```bash
{ printf '# Map Checklist\n\nThe visible sentences of the public pages. The HTML wins if a line here drifts.\n'
  for page in . docs/make-a-list privacy support; do echo; sed 's/^#/##/' "$page/index.md"; done
} > llms-full.txt
```

The HTML is what a person sees. `index.md` quotes it. When they disagree, fix the one that drifted, then rebuild `llms-full.txt`.

Search engines read `robots.txt` from the host root. The site sits at the root of `https://mapchecklist.app/`, so `https://mapchecklist.app/robots.txt` is this file, and its Disallow paths are written from that root. The old GitHub Pages address redirects to the domain.

## Done

The home page can be found from Map Checklist and a to-do list for places. Make a list carries the pin list file fields, one example, and the lines the app shows when it refuses a file. A model can answer from `llms.txt` plus one `index.md`, or from `llms-full.txt` alone, and the answer matches the HTML.
