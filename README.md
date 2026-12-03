# SR-177 Property Owner Guide (West Point – West Haven)

A plain-language guide for property owners affected by the proposed SR-177 freeway extension. It covers 1800 North in West Point (Davis County) to about 3600 South in West Haven (Weber County). Built with [Eleventy (11ty)](https://www.11ty.dev/) and deployed with GitHub Pages.

**Live site:** https://xeroip.github.io/sr177-weber-analysis

The site covers:

1. **The project:** UDOT's Draft State Environmental Study and its Preferred Alternative, impacts, phasing, funding, and how to comment.
2. **Selling to UDOT:** the standard acquisition process after funding, and owners' rights.
3. **Early sale:** voluntary sales through the Marda Dillree Corridor Preservation Fund, and their trade-offs.
4. **The Property Rights Ombudsman:** free, neutral help.
5. **What should I do?** A decision guide by situation.

The earlier technical analysis (through November 2026) is kept, unchanged, under `/archive/`.

---

## Editorial policy

- **Audience and voice.** The site is written by an affected owner for neighbors. Use plain language and second person ("you"). Keep sentences short.
- **Every factual claim links to its official source,** inline: UDOT documents, the Utah Code, or state and regional records. Shared URLs live in `src/_data/guide.json` → `links`.
- **Mark what isn't confirmed.** Anything not yet checked against a primary source gets `<span class="verify">Being verified</span>` and a line under "Still being verified" on the Sources page.
- **Recommendations are situational and sourced**, not personal opinion. No named attorneys, appraisers or firms.
- **No parcel-level personal data.** Don't publish owner names, or addresses beyond what is needed to describe the corridor's extent. Point readers to UDOT's Volume 2 maps instead.
- **Anecdotes** must be short, anonymized and labeled as anecdotes.
- **Not legal advice.** Keep the footer disclaimer and the AI-assistance banner on every page.

---

## Development

**Prerequisites:** Node.js 20+ (see `.nvmrc`)

```bash
npm install
npm run dev      # local dev server at http://localhost:8080/sr177-weber-analysis/
npm run build    # production build to _site/
```

---

## Project structure

```
src/
  _data/
    guide.json        # site name, nav, comment deadline, shared source links
    changes.json      # "What's changed" entries for the guide (newest first)
    oldPages.json     # redirects from old top-level URLs (*.html) to archive or new pages
    nav.json, references.json, updates.json, site.json   # archive only
  _includes/
    layouts/guide.njk # layout for the new guide
    partials/         # ai-banner, header, deadline strip, footer
    archive/          # frozen layouts/partials for the archived site
  assets/
    css/guide.css     # styles for the new guide
    archive/css/      # frozen styles for the archived site
    img/              # favicon and archived exhibits
  index.njk           # home
  project/ selling-to-udot/ early-sale/ ombudsman/ what-should-i-do/
  glossary/ sources/ ai-assistance/
  archive/            # frozen copy of the earlier technical analysis (/archive/*.html)
  redirects.njk       # generates redirect stubs from oldPages.json
docs/
  redesign/outline.md     # approved redesign outline (Dec 2026)
  ai-research-updates.md  # recurring AI research workflow
  research/               # research records
```

---

## Periodic AI-assisted research updates

See the [AI research update workflow](docs/ai-research-updates.md). Every research pass adds an entry to `src/_data/changes.json`, even when nothing substantial changed. Research passes don't edit `src/archive/`.

---

## License

Code: MIT. Prose: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
