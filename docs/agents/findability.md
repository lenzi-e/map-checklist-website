# Findability

Search engines and models are part of the audience. The pages they should find and quote are the home page, Make a list, and Privacy.

Wording follows `voice.md`. A title, a description, and a heading use those product words, and they match a sentence a person can see on the page.

## On every public page

- One `h1`. Sections go `h2`, then `h3`. The home `h1` stays "A to-do list for places". Make a list says that task in the `h1`.
- `title` is unique and names Map Checklist.
- `meta name="description"` is unique and matches a sentence on the page.
- `link rel="canonical"` is the public URL on `https://lenzi-e.github.io/map-checklist-website/`, with a trailing slash. A rename of the repository updates every canonical in the same change.
- `meta name="robots"` asks to be indexed, with long snippets. The missing page is `noindex`.
- Open Graph: `og:site_name` Map Checklist, `og:type` website, `og:title`, `og:description`, `og:url` equal to the canonical, `og:locale` en_US. `og:image` is `https://lenzi-e.github.io/map-checklist-website/images/map.jpg`. `og:image:alt` is the map caption on the home page.
- A Twitter card `summary` with that same title and description.
- `link rel="alternate"` to `llms.txt`, as a relative link.
- JSON-LD in `script type="application/ld+json"`. It repeats visible facts. It invents no price, rating, review, or person name. This is the only script on the site. It does not run.
- The same header and footer as the other pages, with `aria-current` on the page you are on.
- Visible breadcrumb on Make a list. The JSON-LD `BreadcrumbList` matches those links.

Links between pages stay relative. The site is a project page, so a root-absolute path (`/docs/`) would leave this site.

## Files models and crawlers read

| File | Job |
| --- | --- |
| `llms.txt` | Index for models. The `h1` is Map Checklist. The blockquote is the home line. Each link has a note a model can quote. `## Optional` is for the example file and the full text. |
| `llms-full.txt` | The visible sentences of the public pages, in one file, each section headed by its URL. |
| `sitemap.xml` | Every indexable URL. Not the example file, and not `docs/agents/`. |
| `robots.txt` | Allows the public pages, points at the sitemap, and keeps `docs/agents/` out of the index. Those files are working notes, not public docs. |

A change to public copy updates `llms.txt` and `llms-full.txt` in the same change. A new public page updates those, `sitemap.xml`, the header, and the footer.

The HTML is what a person sees. `llms-full.txt` quotes it. When they disagree, fix the file that drifted.

## Done

The home page can be found from Map Checklist and a to-do list for places. Make a list carries the pin list file fields, one example, and the lines the app shows when it refuses a file. A model can answer from `llms.txt` plus one page, or from `llms-full.txt` alone, and the answer matches the HTML.
