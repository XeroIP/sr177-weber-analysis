# SR-177 Owner Guide — Redesign Outline (for approval)

Status: **DRAFT for owner review. No site files changed yet.**
Prepared: 2026-11-30 · Updated: 2026-12-03 (open questions 1, 2 and 4 answered)

Site name: **SR-177 Property Owner Guide (West Point – West Haven)**. The URL stays `xeroip.github.io/sr177-weber-analysis`.

## Decisions from interview

| Topic | Decision |
|---|---|
| Archive | Freeze the current site under `/archive/`. Every page gets an "Archived" banner. Old URLs redirect to their archived copies. |
| Voice | Written by an affected owner, neighbor to neighbor. Plain language, second person ("you"). |
| Audience | Phase 3 owners only: 1800 North in West Point (Davis County) to about 3600 South in West Haven. The freeway runs to 4000 South, but the Draft SES Volume 2 mapbook shows the northernmost residential relocation at 3632 S 5100 W. |
| Recommendations | A decision guide by situation, sourced. No personal opinion. |
| Stories | Short, anonymized anecdotes, clearly labeled. There are none yet; collect them later. |
| Design | New, fresh, plain-language look. Mobile-first. Still built with Eleventy on GitHub Pages. |
| Citations | Inline links to official sources plus one Sources page. Drops the numbered [n] system. |
| Referrals | Generic guidance only: when to hire an attorney or appraiser, and the Utah State Bar. No firms named. |
| Contact | None. |
| Review | This outline first, then build on the dev branch, then a PR. |
| AI disclosure | Carry the old site's AI banner and AI-assistance notice forward unchanged in substance (decided 2026-12-03). See "AI banner and notice" below. |

---

## Site map (new)

```
/                       Home: "Is my property affected? What do I do now?"
/project/               1. The project
/selling-to-udot/       2. Selling to UDOT (standard acquisition)
/early-sale/            3. Early sale: Corridor Preservation Fund
/ombudsman/             4. How the Property Rights Ombudsman helps
/what-should-i-do/      5. What should I do? (decision guide)
/glossary/              Plain-English terms
/ai-assistance/         How AI was used (carried over from the old site)
/sources/               Sources, last-verified dates, what's changed
/archive/...            Frozen copy of the old technical-analysis site
```

The top navigation has 5 items (Project · Selling to UDOT · Early sale · Ombudsman · What should I do?). The glossary, sources and AI-assistance pages go in the footer.

### AI banner and notice (kept from the old site)

- **Site-wide banner** at the top of every page, new and archived. Same wording as today: "**AI-assisted research notice:** This site and contents were compiled with AI assistance. *Learn how AI was used*". The link goes to `/ai-assistance/`. Restyled to match the new design but just as prominent.
- **AI Assistance Disclosure page** (`/ai-assistance/`). Keeps the current sections and substance:
  - What AI helped with;
  - Human review;
  - Verification limits, including the "Important limit" callout;
  - Source policy;
  - Reader guidance.
- **Wording updates only:** "SR-177 Weber County analysis" becomes "SR-177 Property Owner Guide". "References & Sources" becomes the new Sources page. The "Report source problems" bullet is reworded because the site has no contact form; it now says to send corrections to the official agency or check the Sources page.
- The archived copy keeps its original banner and its original `/archive/ai-assistance.html` page.

---

## Home

- **Hero:** "SR-177 is coming through west Davis and Weber County. Here's what it means for your property, in plain English." Byline: "Written by a neighbor whose property is affected. Not UDOT. Not legal advice."
- **Urgent box, shown until Dec 11, 2026:** the Draft SES comment period closes **Dec 11, 2026**. There are four ways to comment: email sr177extension@utah.gov, the online form, mail, or (past) the hearing. A comment is the only way to get your concern into the official record before the Final SES.
- **Three-step "Start here":**
  1. Find your parcel in the Draft SES **Volume 2 Mapbook** (Right-of-Way Impacts). The page links to it and explains how to read it.
  2. Work out which situation you're in: full take, partial take, next to the freeway, or tenant.
  3. Go to the matching section of "What should I do?".
- **Four cards** linking to Project, Selling to UDOT, Early sale and Ombudsman.
- **Key facts strip:**
  - Draft published Nov 6, 2026
  - Comments due Dec 11
  - Final SES expected early 2027
  - No construction funding in UDOT's 2027–2032 draft program

## 1. The project

- **What's proposed (Preferred Alternative):**
  - A 4-lane freeway on a "hybrid" 5100 West alignment, about 3.5 miles.
  - Interchanges at 1800 N and 5500 S (SR-97), and a SPUI at 4000 S. The 4000 S interchange is deferred to a future project.
  - A frontage road, the 5300 W extension, a list of closed and cul-de-sac'd streets, and a trail.
- **Where it starts and ends:** the freeway runs from 1800 N (West Point) to 4000 S (West Haven). Home relocations shown in the Volume 2 mapbook reach as far north as about 3600 S. The 4000 S interchange is deferred to a future project, so impacts near 4000 S may be studied again.
- **Map:** link to the Volume 2 mapbook pages. Optionally add an author-made, simplified overview, labeled "not official."
- **Who's affected, from the Draft SES:**
  - 73–77 residential relocations (the document gives both numbers).
  - 3 commercial properties, about 6 businesses.
  - About 116–120 partial acquisitions.
  - 324 of 620 noise receivers impacted; 3 sound walls recommended, subject to balloting.
  - 3 historic homes.
  - 33 water-right diversion points.
  - Plain-language explanation of each number.
- **Phasing and money:**
  - Phase 1 runs 1800 N → 5500 S; Phase 2 runs 5500 S → 4000 S, "as funding becomes available."
  - The regional plan (RTP) assumes 2033–2042.
  - UDOT's draft 2027–2032 program has no construction money for this segment.
  - 2032 is a modeling year, not an opening date.
- **What happens next:**
  - Comments close Dec 11.
  - Final SES expected early 2027, possibly with changes.
  - Funding, then right-of-way acquisition, then construction.
  - A simple vertical timeline shows each step.
- **How the route was chosen:** short summary of the East Shift, West Shift and Hybrid concepts, and why the hybrid was picked (fewest relocations).

## 2. Selling to UDOT (standard acquisition)

Covers what happens when the project is funded and your parcel is in the final right-of-way.

- **When:** after the Final SES approval *and* after funding is secured. That isn't scheduled yet.
- **Step by step:**
  1. First contact from a UDOT right-of-way agent.
  2. Appraisal by an independent appraiser, then a review appraiser. You can go along on the inspection.
  3. A written offer of "just compensation."
  4. Negotiation. Disclosures UDOT must give you, including Ombudsman info and that "oral promises are not binding."
  5. Agreement and closing, or condemnation (eminent domain) as a last resort, where a court sets compensation.
  6. Possession and move-out notice.
- **Full take vs. partial take:**
  - Severance damages: lost value to the land you keep.
  - Access changes and cul-de-sacs.
  - Fences, wells and irrigation. Water-right diversions are relocated, or abandoned with compensation.
- **Relocation benefits (if you're displaced):** moving costs, replacement-housing payments for owners and tenants, and business re-establishment. These come from the Utah Relocation Assistance Act and the federal Uniform Act. Tenants can qualify on their own.
- **Your rights checklist:**
  - Request an appraisal.
  - Get your own appraisal.
  - Ask for an Ombudsman-ordered appraisal paid for by the agency.
  - Negotiate.
  - Mediation and arbitration.
  - Get everything in writing.
- **Taxes and mortgage:** a brief "talk to a tax professional" note about condemnation sales and IRC §1033. No tax advice.
- **"What it looks like" anecdote slot:** anonymized, added later.

## 3. Early sale: Corridor Preservation Fund

- **What it is:** the Marda Dillree Corridor Preservation Fund (Utah Code 72-2-117, current version effective 5/7/2025). It's state money UDOT uses to buy land in a planned corridor *before* a project is funded. Spending is authorized by the Utah Transportation Commission. ✅ verified
- **Key point:** these sales are **voluntary only**. The law says corridor preservation "should be done on a voluntary basis and not by the use of eminent domain powers" (72-5-402(2)). You can say no. ✅ verified
- **Purchases can be made up to 40 years before construction** (72-5-403). ✅ verified
- **The law's priorities for the fund** (72-2-117(6)): fast-growing areas, saving on future acquisition costs, cost-effectiveness, and minimizing impact on prime farmland. Bond proceeds are reserved for "the acquisition of real property in hardship cases" (72-2-117(7)). ✅ verified
- **Who it's for:**
  - Hardship cases, such as an owner who can't sell, refinance or develop because of the corridor.
  - Owners who simply want out early.
  - Priority goes to "cost-effective" purchases.
- **How to ask:** contact UDOT Region 1 right-of-way. The hardship route uses a Hardship Acquisition Questionnaire with supporting documents. The Transportation Commission approves or denies, and a denial letter explains your appeal rights.
- **What you get:** fair market value based on appraisal.
- **✅ Relocation benefits: VERIFIED against Utah Code 72-5-407 (current text).** If you sell voluntarily for corridor preservation, you are **not eligible for relocation assistance** under the Utah Relocation Assistance Act. This applies to all property, greenbelt or not. UDOT must give you a written notice saying so and get your signed acknowledgment before buying. If you wait and the property is later acquired under eminent domain, or under the threat of it, you "may be eligible" for relocation assistance. This is the most important trade-off on the site. Lead the Early Sale page with it.
- **✅ Greenbelt land (verified, 72-5-407(2)):** a voluntary corridor-preservation sale **triggers the rollback tax**. An eminent-domain acquisition (or one under its threat) does **not** trigger it (59-2-511(3)).
- **Partial interests (verified, 72-5-405(2)):** if UDOT buys less than full ownership for a corridor (for example an easement or development rights), you have the right to petition for it to buy the whole property.
- **It's already happening here:**
  - The hybrid alignment uses 33 parcels UDOT already owns.
  - The Transportation Commission approved 3 corridor-preservation items in West Haven and Hooper on Sep 25, 2026.
  - The draft program shows about $35.5M of corridor-preservation money for this corridor in 2027. Aggregate figures only; no owner names.
- **Pros and cons table:**
  - Pros: certainty, a sale now, and an end to living in limbo.
  - Cons: you may give up relocation benefits; the price is based on today's value; the route could still change before the Final SES.
- **Early sale vs. standard acquisition:** a side-by-side comparison table.

## 4. How the Property Rights Ombudsman helps

- **Who they are:** the Utah Office of the Property Rights Ombudsman, in the Department of Commerce. A small team of state attorneys. They're **free** and **neutral**: they don't represent you, and they don't represent UDOT.
- **What they can do:**
  - Explain your rights and check what UDOT tells you.
  - Answer questions by phone or a 1-on-1 virtual call.
  - Mediate a compensation or relocation dispute. UDOT must take part if you ask and mediation is appropriate.
  - Arrange arbitration (optional; you keep your right to go to court).
  - Order an extra independent appraisal, paid for by the agency, when it's reasonably necessary. ✅ 78B-6-522(4): the mediator or arbitrator decides, and the condemnor pays for the *first* additional appraisal.
  - Publish the "Your Guide to Just Compensation" booklet, which UDOT must give you. ✅ 78B-6-505.
- **✅ Mediation and arbitration rules (13-43-204):**
  - They cover takings and eminent-domain disputes, and **relocation-assistance disputes**.
  - Once the Ombudsman arranges it, the agency must take part "as if ... ordered ... by a court."
  - Arbitration is not binding unless both sides agree in advance. Either side can take it to district court within 30 days.
  - You don't need arbitration before going to court.
- **✅ Disclosures UDOT must make (78B-6-505, current 2025 text).** UDOT must give a written statement as early as practical, and at least 14 days before a vote to file eminent domain. It says you are entitled to:
  - just compensation;
  - negotiation;
  - an explanation of how the offer was calculated;
  - accompany the appraiser;
  - talk to the Ombudsman's attorneys;
  - free mediation or arbitration, with a free independent valuation.

  It also says oral promises aren't binding. UDOT can't file suit until 30 days after the disclosures.
- **What they can't do:** be your lawyer, stop a project, or change the route.
- **When to call:** early, *before* you sign anything; when an offer seems low; when you disagree on relocation benefits; when you're unsure whether something is binding.
- **Contact** (⚠ still unverified: propertyrights.utah.gov blocks automated access, so confirm by hand before publishing): (801) 530-6391; toll-free 1-877-882-4662; propertyrights@utah.gov; propertyrights.utah.gov.
- **Coverage:** the statute covers disputes "involving taking or eminent domain issues" and relocation assistance. Whether the office will mediate a purely voluntary corridor-preservation price is unclear; say "call and ask" rather than promising it. The office can always answer questions.

## 5. What should I do? (decision guide)

- **Everyone, right now:**
  - Find your parcel in the Volume 2 mapbook.
  - Comment by Dec 11.
  - Sign up for UDOT updates.
  - Start a property file: photos, video, improvements, receipts, wells and water shares, leases.
  - Don't sign anything without reading it and calling the Ombudsman.
- **By situation.** Each card has three parts: *What the Draft SES shows · Your realistic options · Recommended next steps · Watch-outs.*
  1. **Your home is a full acquisition:**
     - Compare waiting for funded acquisition (full relocation benefits) with an early corridor-preservation sale (certainty now, possible loss of relocation benefits).
     - Hardship route if you need to move.
  2. **Partial acquisition (strip of land, frontage, access change):** severance damages, access, fences and irrigation. Usually no early sale.
  3. **Next to the freeway, or your street is closed:** noise walls and balloting, access and cul-de-sac changes, property value, commenting.
  4. **Vacant land, farmland or greenbelt:** corridor-preservation interest, rollback tax, development limbo, water rights.
  5. **Tenant (renter):** your own relocation rights, the 90-day notice, and how to talk to your landlord.
  6. **Business owner:** business relocation and re-establishment.
  7. **Planning to sell to someone else, or to build:** disclosure, buyer hesitancy, permits in a preserved corridor, and the hardship route.
- **When to hire help:** eminent-domain attorney, independent MAI appraiser, tax adviser. Questions to ask them, and the Utah State Bar lawyer referral service. No firm names.
- **Anecdote slot** (anonymized, added later).

## Glossary
Right-of-way, full or partial acquisition, severance damages, just compensation, condemnation, corridor preservation, SES / Draft / Final, Preferred Alternative, SPUI, frontage road, noise receiver, balloting, greenbelt, rollback tax, relocation benefits, Uniform Act.

## Sources & updates
- Official sources grouped by agency, each with a last-verified date.
- A short "What's changed" log, newest first.
- A link to the full AI Assistance Disclosure page (see above). Not shortened.

### Owner-supplied page captures (2026-12-03)

- **UDOT Acquisition Services** (connect.udot.utah.gov/public/acquisition-relocation/, printed 12/3/26):
  - Confirms the process: identify the property, value it, review the valuation to set just compensation, make an offer, then negotiate. Negotiation can end in "real estate purchase contracts to occupancy agreements to litigation."
  - Confirms "relocation assistance is also available to property owners that are displaced."
  - The page splits into two sub-pages: "Acquisition and Relocation Services (active projects)" and "Corridor Preservation (future project)". **Those sub-pages hold the details and are still needed.**
- **OPRO Takings and Eminent Domain** (commerce.utah.gov/propertyrights/takings-and-eminent-domain, printed 12/3/26):
  - The office has moved under **commerce.utah.gov/propertyrights**. Use this URL, not propertyrights.utah.gov.
  - It invites owners to "call the Office for further information and free assistance."
  - The FAQ answers were collapsed in the print, so only the question list was captured. The questions are useful as section prompts: Can I see the appraisal? Must I let surveyors on my land? I can't afford an appraisal? Is there a fee? Do I need an attorney?
- **UDOT corridor-preservation practice** (search results; UDOT pages, not yet primary-read):
  - Voluntary only, and "eminent domain cannot and will not be used."
  - A hardship acquisition program exists.
  - An SR-73 project FAQ says "relocation benefits are not available as part of the corridor preservation process." This matches 72-5-407.
  - **A tenant may be allowed to stay under a state lease until the project begins.**
  - Preserved parcels that aren't needed can be resold.
  - The Right-of-Way Division page lists a Corridor Preservation Program Manager and Lead Agent. Their contact details are needed.

---

## Build notes

- Eleventy stays. New layouts and CSS replace the old ones; the old `src/` moves to `src/archive/` with permalinks `/archive/*.html` and an archived banner. Old top-level URLs get redirect stubs.
- The citation shortcode stays only for archived pages. New pages use inline links.
- The README editorial policy is rewritten for the owner-guide voice.
- The research workflow docs (`docs/ai-research-updates.md`) are kept and pointed at the new pages.
- Link-check CI is kept.

---

## Open questions

Resolved 2026-12-03:

1. **North end:** describe the coverage area as "1800 North (West Point) to about 3600 South (West Haven)." **Verified 2026-12-03** against Draft SES Volume 2, Right-of-Way Impacts Map 17 of 17. The northernmost residential relocation (red dot) is 3632 S 5100 W, and the proposed right-of-way line ends just north of it, short of 3575 South. The Draft SES text calls the project "1800 North to 4000 South", but the mapped right-of-way runs about a half mile past 4000 South. Say this plainly on the Project page.
2. **PR #43:** merged into `main` on 2026-12-03. The archive will capture the post-Draft-SES state.
4. **Name:** "SR-177 Property Owner Guide (West Point – West Haven)." The current URL is kept.

Still open:

3. **Verification (2026-12-03):** all five hosts are allowed now.
   - **Verified from current statute text:** Utah Code 72-2-117, 72-5-402/403/405/407, 78B-6-505, 78B-6-522 and 13-43-204.
   - **Comment deadline:** still Dec 11, 2026; Final SES "Late 2026/Early 2027" on udotinput.utah.gov.
   - **Still unverified:** propertyrights.utah.gov and connect.udot.utah.gov sit behind Cloudflare bot protection, which blocks this session. I did not try to get around it. Unconfirmed until checked by hand in a browser: the Ombudsman phone and email; UDOT's relocation-benefit amounts; the hardship questionnaire process; administrative rule R940-7 (adminrules.utah.gov is not allowed). The ⚠ items above came from search results, not the primary text, so they need checking before publishing.
5. **Any changes to this outline?** Once approved, the build starts on the dev branch.
