# MEMORY.md — Calatrava LGU Website: project history & status

Running log of decisions, status, and open items for this project. Update
this file (don't just accumulate context in chat) whenever something here
changes materially — a decision gets made, real data replaces a placeholder,
or a new open question comes up. Keep entries short; link out to
`claude/standards-and-checklist.md` in the Claude Project for the full
research writeups rather than duplicating them here.

## Project goal

Build the official LGU website for the Municipality of Calatrava, Romblon,
following DICT and DILG standards, with a more modern UI, integration with
current systems, and eventually a one-stop-shop for LGU services. Plan first
(data gathering + design), build with code after. Owner: RJ, freelance
developer, working under a Job Order arrangement with the Calatrava
municipal government.

## Key decisions (resolved)

- **Site relationship to the tourism portal** — `calatravaromblon.gov.ph` is
  RJ's own earlier project, a tourism portal, built first because tourism is
  the current mayor's priority. It shows a Tourist-vs-Local popup gate on
  load; "Local" redirects to this LGU site. The two are one connected system
  sharing a domain/gateway. Resolved 2026-08-31 — previously an open
  question about domain ownership.
- **Design direction** — plain HTML/CSS/JS, no build step, no framework, no
  backend. Chosen for simplicity of handoff/maintenance to LGU staff and
  because there's no ICT staff confirmed yet to maintain a more complex
  stack. IA modeled on a comparable PH municipal site (San Agustin,
  Romblon) and on GWTD conventions; brand carries over from the tourism
  portal (green + gold, motto "Abante pang gador, Calatrava!").
- **Content collection process** — rather than RJ chasing every department,
  a single consolidated checklist (12 sections, source office per item) was
  compiled and delivered to the Mayor's secretary as
  `Calatrava_LGU_Website_Data_Collection_Checklist.docx` (2026-08-31,
  in `assets/contents/`) for her to collate across offices.
- **Source documents become structured JSON, not linked files** (2026-09-06)
  — when real LGU documents (Citizen's Charter, org chart) arrive as PDF/PPTX,
  they get parsed into `data/*.json` rather than just linked as downloads.
  JSON is what the rest of the site already runs on, is diffable in git, and
  is what a future non-technical editor could update. The original PDF/PPTX
  stay in `assets/contents/` and are still linked from Transparency for
  legal/compliance completeness (DILG FDP expects the actual document to be
  available), but the site's own pages render from the JSON.

- **The two sites became one repo** (2026-11-01) — the tourism portal
  (`rjfabella/calatrava-tourism-portal`) was merged into this repo, with its
  history, so both halves of `calatravaromblon.gov.ph` deploy as one GitHub
  Pages site. Layout: the tourism portal keeps the domain root, the LGU site
  moved to `/lgu/`. Root was the portal's because it already held the `CNAME`
  and the Tourist/Local gate, and its pages reference absolute `/manifest.json`,
  `/icons/`, `/assets/` paths that only resolve at a domain root; the LGU
  site's paths are all relative, so it relocated without a single path edit.
  RJ chose this layout over LGU-at-root (which DICT GWTD would mildly favour)
  and over a shared gate page at root, on the grounds that nothing about the
  live tourism site should change. What the merge bought: "Local" on the gate
  is now a same-site navigation instead of a cross-origin hop to github.io,
  one deploy instead of two, and one place to keep the shared green + gold
  identity honest.

  **Cut over the same day.** PR #4 merged, then the custom domain moved: the
  old repo's Pages settings released `calatravaromblon.gov.ph` (GitHub
  auto-committed a `Delete CNAME` there, so it cannot re-claim it) and this
  repo took it, reusing the already-approved certificate — no DNS change and
  no certificate wait. Verified live end to end: the gate's "Local" lands on
  `calatravaromblon.gov.ph/lgu/`, and a pre-merge URL like `/services.html`
  forwards to `/lgu/services.html`. `rjfabella/calatrava-tourism-portal` is
  archived, so its copy of `admin.html` can no longer publish; nothing had
  been published to it in the gap, so no content was stranded. Its Pages site
  still serves the frozen pre-merge copy at
  `rjfabella.github.io/calatrava-tourism-portal/`.

  Worth knowing if a domain is ever moved between Pages sites again: GitHub's
  CDN went on serving the 404s it had cached for `/lgu/` and the old root
  URLs from before the swap, so the site looked half-broken for about fifteen
  minutes after it was in fact correct. Requesting a fresh Pages build
  (`gh api -X POST repos/<owner>/<repo>/pages/builds`) purges the edge.

  **Still open:** a fresh fine-grained PAT for `admin.html`, scoped to
  `rjfabella/calatrava-lgu` with Contents read & write. The token on the LGU's
  device is scoped to the archived repo, so the content editor cannot publish
  until it is replaced.

## 2026-12-01 — full-site QA, and the fixes it produced

Functional QA of all 17 pages, both halves. The LGU half came through almost
clean; nearly everything found was on the tourism half, which has never had
the accessibility pass the government half got in Sept 2026.

**Fixed**
- **The visitor gate was not a modal in any keyboard sense.** It carried
  `role="dialog" aria-modal="true"`, and the blur rule sets
  `pointer-events:none` behind it — which stops the mouse and nothing else.
  Focus began on `<body>`, two Tabs put you in the nav behind an opaque
  overlay, and Escape did nothing. Now moves focus in, traps Tab, closes on
  Escape (as "Tourist"), and restores focus on close.
- **The activity modal** on destinations took no focus either. Escape and
  click-outside already worked. Its triggers were `<a href="#">` with
  `preventDefault` — now real `<button>`s, since they open a dialog and were
  never links.
- **Tourism contrast and type.** `:root` is byte-identical across the five
  tourism pages, so the tokens fixed in one place fixed all five:
  `--muted` #717B7B→#626B6B, and a new **`--gold-ink` #846332** for the 29
  `color:var(--gold)` uses, leaving `--gold` for fills and rules (then
  darkened to #946F38 so white text on gold badges clears 4.5:1). Footer
  credit text was 12–28% white on navy (1.44–2.50:1) and is now 75%. Badge
  scrims raised to .95, category colours darkened, Facebook blue #1877F2 →
  #1256AE. **Every font-size below 12.5px raised to 12.5px**, matching the
  LGU floor — 94 undersized styles down to **zero site-wide**.
- `accommodation.json` had 12 image paths with **Windows backslashes** and 8
  with no extension. Not broken in practice — `fixAssetPath()` rewrites them
  at runtime — but normalised at source, since the helper hard-codes `.jpg`
  and any new consumer that forgets it breaks.
- admin.html: four unlabelled controls given `aria-label`; meta description
  added, and to 404.html.
- The destinations lightbox had `<img src="">`, which re-requests the page in
  some browsers. The `src` attribute is simply gone now; the lightbox is
  `opacity:0` until opened, so nothing shows.
- The visit counter was still keyed to `rjfabella.github.io/
  calatrava-tourism-portal` — the **archived** repo — so it counted the wrong
  site. Re-keyed to `calatravaromblon.gov.ph`.

**Privacy (RA 10173), RJ's call: amend the tourism side.** `lgu/privacy.html`
claimed "no advertising or analytics trackers" and named only Google Fonts,
Maps and GitHub — but the domain root runs a **hits.sh visit counter**, plus
YouTube, Facebook, Instagram and two googleapis hosts, and the tourism half
had **no privacy notice at all**. New **`/privacy.html`** discloses all of it
in a table, linked from every tourism footer; the LGU notice is now explicitly
scoped to `/lgu/` and points across. The counter stays.

**A regression I caused and caught:** raising the type floor widened the logo
subtitle enough to **wrap the tourism nav onto two lines at ~1280px**, with
the CTA overflowing its box. Caught by screenshot, not by the numeric suites —
they reported "no overflow" because the nav wrapped rather than overflowed.
Fixed with `white-space:nowrap` on the nav items and two tightening
breakpoints. **Lesson: a wrap is not an overflow; look at the page.**

**Six findings I reported and then disproved** — worth recording so nobody
re-opens them. `tel:911` is the real PH emergency number, not a stub. The LGU
stat tiles read 1.00:1 only because my first checker did not composite rgba
alpha. The tourism nav reads ~1.06:1 because the hero is a *sibling*, not an
ancestor — it is white on a dark photo and fine. The giant "404" and the route
step numbers are deliberate watermarks at 8–12% alpha. The activity-card text
sits on a photo with a scrim. And the tourism homepage "timeout", the Google
Maps embed and hits.sh all fail only because this container's proxy blocks
those hosts. **I also wrongly reported the accommodation images as 404s and
the booking cards as dead links; both were wrong and are corrected above.**

Final state: 17/17 pages with no JS errors, no broken images, no missing alt,
no unlabelled inputs, no undersized text, no 375px overflow; 57 internal links
all resolve; the 11 remaining contrast readings are the false positives above.

## 2026-11-16, eighth pass — UI fixes, including one regression I shipped

**I broke the elected-officials grid in the sixth pass and it went live.**
Rewriting `about.html`'s boot block to load `offices.json` alongside
`officials.json`, I dropped the line that renders `d.elected` — so the
Government page shipped with **no elected officials at all**, not merely
missing portraits. Restored. **The lesson: when replacing a whole boot block,
diff it against the old one rather than rewriting from memory**; the
office-panel tests I wrote at the time checked `.dept-card` and never asserted
that `.official` existed, so a green suite hid an empty section.

**`.lead-official` had been dead since 28ba55a**, separately from that. The
class and its CSS have existed since the first build and `MEMORY.md` has long
said the Mayor and Vice Mayor render as wide cards, but the renderer stopped
applying it when it was rewritten for the Government restructure. Re-applied
to the first two, **and resized**: the grid is four-up, so at the original
`170px` photo column the Mayor's portrait came out *smaller* than a
councillor's, inverting the hierarchy the wide card exists to create. Now
250px with a green top rule.

**Forms rows were leaving dead space.** `.doc-row`'s text block was
`flex:0 1 auto`, so it wrapped at its content width and left up to 79px empty
before the Download label. One rule — `.doc-row>span:not(.doc-go){flex:1 1
auto;min-width:0}` — fixes it; the worst gap is now 16px. This applies to
`transparency.html` too, which uses the same row markup.

**Back to top is now a floating button** (`buildBackToTop()`, `.to-top`) on
every page, instead of a link inside the sticky page-title strip. The strip
only exists on pages with a hero and only once you scroll past it, so the
homepage — the longest page on the site — never offered one at all. 48px
target, appears past 0.6 of a viewport, and **moves focus to `#main`**, since
scrolling alone would leave a keyboard user still at the bottom of the page.

**New Downloads section on the LGU homepage** (`#downloads`), signposting
`services.html#forms`. The heading/lede/button come from `site.json`, but
**the card list is built from `forms.json`** with live counts, so it cannot
advertise a category that has no forms; with no groups the section stays
hidden entirely. Two gotchas met on the way: `index.html` had **no `esc`
helper** (the other two pages each declare their own, and `app.js` must not
declare one globally or those page-level `const esc` declarations would
collide in the shared global scope), and `.btn-primary` is white-on-dark for
the eLGU band, so on a light section it needs the solid treatment.

**Fixed in passing: the homepage overflowed 26px sideways at 375px.** The
`.stat` tiles are grid items, whose default `min-width:auto` floors them at
the width of "11,342" set at 2.5rem plus 3.5rem of padding — wider than half a
phone screen. Now `min-width:0` with reduced padding and a 2rem figure. This
was pre-existing and contradicts the "no horizontal scroll" claim in the
2026-09-10 audit, so **the audit's mobile findings are stale for `index.html`;
re-run the sweep rather than trusting it.**

Verified: 13 officials with 13 unbroken portraits and 2 lead cards, Downloads
renders 2 cards with live counts, back-to-top hidden at top and working on
scroll, 33 Transparency links resolve, no WCAG AA contrast failures, zero text
under 12.5px across all nine pages, no overflow at 375px on any page checked,
no console errors.

## 2026-11-16, seventh pass — MASSO parsed; the MDRRMO file was something else

**MASSO is parsed** — mandate, vision, mission and seven services, from
`Masso_for_website.docx`, a document the office wrote for the site. **Seven of
sixteen offices now have content** and five of the twelve org-chart cards
expand. Worth knowing: only three of MASSO's seven services appear in the
Citizen's Charter (pp. 38–45); the other four are office services the Charter
does not list, so a reader following the "see the Charter" link will not find
them. The services are listed in capitals in the source and are set in
sentence case in the data.

**The file sent as MDRRMO's was not an office profile.** `MDRRMO.pdf` is the
**LDRRMF monthly utilisation series (FDP Form 8, January–July 2026)** — the
document this repo already had a pending Transparency row for. Split into seven
monthly files and published; the placeholder row is replaced by the real set.
Transparency now carries **33 available documents against 17 pending**, up from
6 available when this session started.

**MDRRMO is now the only office whose panel cannot be built**, and it has still
never supplied a mandate, vision, mission, services, staff, programmes,
evacuation centres or hazard maps. **Asking for "the MDRRMO documents" has
twice produced financial reports instead — ask for the profile fields by
name.** Its hotline discrepancy (the office's own document says RHU
0962 462 4365, `services.json` carries Health 0907 237 1460) is still
unresolved and still recorded in its `gaps`.

**Rotation, fixed the lossless way.** Every page of the LDRRMF scan was
sideways. Each file carries `/Rotate 270`, a viewer instruction, so the scan is
never re-encoded — **don't "fix" these by rasterising.** The Sept audit warned
that alternate pages ran in opposite directions; in this copy all seven run the
same way. Verified page by page after rotating, not assumed: all seven render
landscape and upright.

Re-verified after the change: 33 Transparency links resolve, five office panels
open, no WCAG AA contrast failures, zero text under 12.5px across all nine LGU
pages, no console errors.

## 2026-11-16, sixth pass — the office panels are built (batch 5)

`offices.json` now renders. A department card on
`about.html#departments-section` whose office is `parsed` becomes a
`<details>`; everything else stays a plain card, so an office that has sent
nothing still reads as a gap rather than as an office with nothing to say.
Four of the twelve org-chart cards expand (MSWDO, MAO, MBO, MEO/OBO).

**Design decisions worth not re-litigating:**
- **An open panel takes `grid-column:1/-1`.** A mandate and a seven-item
  service list do not read in a one-third column, and pulling the card out of
  the grid would have been far more code for a worse result.
- **BPLO and MNAO get a second grid, "Other offices & units."** Neither is a
  separate office on the 2026 plantilla — BPLO sits under the Mayor, MNAO is a
  designated officer — so neither has a card in `officials.json`. Forcing them
  into the org-chart grid would break the rule that it matches
  `organization.json`. Matching is on the Charter acronym, falling back to the
  office name; the Accountant's office has no acronym and matches by name.
- **Proposed budget figures are NOT rendered.** The renderer drops any
  statistic whose `source` says `PROPOSED`, which is MBO's and MEO's CY2027
  LBP Form 4 figures. They are proposals on a preparation form, not
  appropriations, and a peso figure on a "who does what" card reads as money
  spent. Budget belongs on `transparency.html`. This is the open question the
  third pass flagged, now answered — the data keeps the figures, the page does
  not show them. Verified by test: none of the six amounts appears anywhere in
  the section. MEO's ten planned projects DO render, labelled, because they
  carry no money.
- **Fees, requirements and processing times are never restated** in a panel.
  Each service block links to `services.html#charter` instead, so there is one
  number to keep current. Four such links render.
- **An office with no head on file gets no portrait slot at all.** The
  monogram stands for a person, and initials built from an office name read as
  one — BPLO rendered as "BPA" before this was fixed. Caught by looking at the
  render, which is the only way it would have been.

**Fixed in passing, pre-existing:** `.dept-acr` (the acronym chip) was 12px,
below this half's 12.5px floor. It post-dates the 2026-09-06 readability audit,
so the audit never saw it. Now 12.5px, and **all nine LGU pages sweep clean at
zero text nodes under 12.5px** — that sweep is worth re-running after any type
change.

Verified: no WCAG AA contrast failures in the panels (computed colour against
real backdrop, not eyeballed), no console errors, `<summary>` toggles on Enter
and takes a visible focus ring, open card spans the full grid width, and at
375px there is no overflow, no undersized text and no summary shorter than 44px.

## 2026-11-16, fifth pass — the building-permit form was actually broken, and is fixed

**Correcting what the fourth pass said.** I reported that the unified building
permit form was "visually correct" and that "CEBU" survived only in the hidden
text layer. **That was wrong**, and it mattered: of the three occurrences, two
were header text hidden under the Calatrava/Romblon overlays, but the third
**printed plainly** on the Location of Construction line, which read
`CITY/ MUNICIPALITY OF CEBU`. Anyone downloading the form would have filed a
sheet naming the wrong municipality. The Sept 2026 audit row had this right all
along; my render check read a downscaled image and I downgraded it. **A
pixel-diff is what caught it — the eyeball check is what missed it.**

**The file is now fixed in place** (RJ's instruction, rather than waiting on the
LGU). The three `[...]TJ` text-showing operators that draw "CEBU" on page 1 were
replaced with empty `[]TJ` arrays in the page content stream — fonts, geometry
and every other operator untouched. The Location line now prints blank for the
applicant to fill in; the header still reads *City/Municipality of Calatrava,
Province of Romblon*.

**Why this method, if it ever has to be redone:** painting over the text is what
the LGU did and is what failed — it leaves the old words readable by copy-paste
and by screen readers. Rasterising the page would have destroyed the text layer
and the form's accessibility. Removing the operators is the only option that
fixes both the print and the text layer. The script used is
`strip_cebu.py`, kept in the scratchpad, not the repo — it is a
one-off, and committing it would imply the repo has PDF tooling, which it
deliberately does not.

**Verified, not assumed:** no "CEBU" anywhere in the text layer; page 2
pixel-identical; page 1 differing in exactly one region of 268 pixels at 150 dpi,
which is the corrected line; "Calatrava" and "Romblon" still present once each.
The file grew 290 KB → 370 KB — that is pypdf's serialisation, not the content:
decoded content streams and image bytes are byte-identical in both.

**This is the only published file in the repo that we have modified rather than
passed through unchanged**, and `forms.json` now records that in
`_corrections`. Everything else under `lgu/assets/contents/` is exactly as the
LGU supplied it. **The LGU's own copy is still the uncorrected one** — if they
re-send this form, re-check it rather than assuming it supersedes ours.

## 2026-11-16, fourth pass — permit forms published; MNAO wording settled

**MNAO's vision/mission conflict is RESOLVED (RJ): the Office Profile
(`MNAO.docx`) is the reference**, being the later of the two uploads
(06:09:16.05 vs 06:09:15.88 — checked, not assumed). So the data now reads
"We envision **a** nutritionally educated people … **to** abundance …" and the
mission ends at "preschool and school children", **without** "and other
vulnerable groups". The Services Offered document's variant is explicitly
marked do-not-reinstate in `offices.json`, since on wording alone it looks like
the better text and someone will be tempted. Its *services* list is still the
source for `services[]` — the Office Profile has none. "thru" is the office's
own wording and stays verbatim. MSWDO was confirmed as-is, "family alleviation"
included.

**Twelve permit forms are now downloadable** — `lgu/assets/contents/forms/`,
rendered from the new `lgu/data/forms.json` on a fourth `services.html` tab,
**Forms & Permits**. Grouped into Building & occupancy (the two unified forms)
and Ancillary permits (ten NBC forms), each group linking across to
`services.html#charter`.
- **`forms.json` deliberately carries no fees, requirements or processing
  time.** Those live in `citizens-charter.json`; restating them here would give
  the site two numbers to keep current. Keep it that way.
- Files renamed to carry their NBC number
  (`NBC-Form-A-01_Architectural-Permit.pdf`). **Form numbers were read off each
  PDF**, not copied from the audit index — all twelve matched.
- **The generic B-02 excavation form was deliberately not published**: it
  duplicates the Calatrava-branded one, and offering two identical forms helps
  nobody. 13 files in, 12 published.
- Eight forms have a blank LGU header. **That is correct** — they are national
  NBC forms and the applicant writes in the municipality. Don't "fix" it.
- The occupancy unified form has gained a Calatrava header since the Sept
  audit recorded it as generic.

**The "CEBU" leftover is not fixed, and the standalone re-upload is not a fix.**
Both copies extract identical text; only the MD5 differs. What renders is
correct — header reads Calatrava/Romblon, the Location of Construction line is
blank — but three "CEBU" strings, including `CITY/ MUNICIPALITY OF CEBU`, sit in
the PDF's text layer **underneath** the correction. Invisible on screen and in
print; still extractable by copy-paste and readable by a screen reader.
Published anyway, because a usable form beats no form; recorded in `forms.json`.
**Ask the LGU for a clean master rather than another re-save.**

Verified in a browser: 12 downloads resolve as PDFs, `#forms` deep-links to the
tab, arrow-key roving tabindex still works with four tabs, no overflow or
undersized text at 375px, no console errors.

**Worth doing later:** the site search (`buildSearchIndex` in `assets/app.js`)
indexes `citizens-charter.json` + `services.json` only, so a resident searching
"building permit form" finds the service but not the downloadable form. Adding
`forms.json` to the index is a small change to shared code — not done here to
keep this pass to what was asked.

## 2026-11-16, third pass — six of sixteen offices parsed; two permits corrected

A second upload of five documents (two MEO PDFs, two MNAO .docx, one MSWDO
.docx). **MEO, MNAO and MSWDO are now parsed**, joining BPLO, MBO and MAO —
six of sixteen offices. Only MASSO and MDRRMO are still `pending-parse`; the
rest sent nothing.

**The Engineering re-send of Charter pp. 64–67 found three real errors** in
`citizens-charter.json`, which is the first time a duplicate has earned its
keep twice over:
- Both permits had **empty `fees`** where the form says "No fixed amount,
  computed based on Rule II, Section 6 (6.10 for occupancy) of the IRR of
  P.D. 1096" — a real answer to "what does a building permit cost", now recorded.
- **`processingTime` had been split on the word "to"** because the ranges wrap
  across table cells: "1 hour to 1 day" had become "1 hour" + "1 day". All four
  ranges per service restored.
- **`sourcePages` were wrong on both** (64-66 → 64-65, 66-69 → 66-67).
- **Then swept the whole Charter for the same fault**: it holds only four
  "X to Y" ranges in total, all on pp. 64–67, all now fixed. **Not systemic —
  don't re-check the other services for this.** Requirements, classification,
  transaction type and who-may-avail all matched exactly, again confirming the
  bordered-cell fields are the reliable ones.

**A conflict the LGU has to settle: MNAO's vision and mission differ between
its own two documents.** The Services Offered version is the one in the data
(fuller — "and other vulnerable groups" — and grammatical: "in abundance",
"through"); the Office Profile version reads "a nutritionally educated people …
to abundance …" and stops at "preschool and school children". **That choice is
a judgement, not a confirmation.** Ask the office which is current before it
renders.

**Left exactly as written, deliberately:** MSWDO's mission says "contribute to
family alleviation", almost certainly meant as "poverty alleviation". Changing
it would alter meaning rather than fix a spelling, so it stands with a flag.
Plain spelling fixes that *were* made: "FURTHER MIDECATION" → "further
medication", "PWD TREGISTRATION" → "PWD registration", MEO's "continuos" →
"continuous", and MEO's mandate item 4 lost its duplicated "compliance with
existing" (the sentence is still awkward — confirm the wording).

**Two standing rules this pass added to `offices.json`'s `_schema`:**
- `developmentFundProjects` (MEO's ten CY2027 20%-DF projects) carries **titles
  only — the form has no cost figures.** Never render these with an implied budget.
- CY2027 figures for **both MBO and MEO are a PROPOSED budget** on a preparation
  form. If they ever render, the page must say "proposed", not just the data.

Also new in the data: `requirementSets` (MSWDO's nine "what to bring"
checklists), `committee` (MNAO's 16-member Municipal Nutrition Committee),
`barangayNutritionScholars` (7, Poblacion vacant as an empty name, not "TBA").
MNAO's Weight-for-Age counts do total 900; the "C.Y. 2026" label is still
unconfirmed and may be CY2025 data reported in 2026. MNAO's two staff mobile
numbers are personal mobiles from the office's own profile — confirm the office
wants them public before they render. MEO's office number is still unrecorded:
the Sept profile's "+6939 695236538" is not a valid PH length.

## 2026-11-16, later — five uploaded documents: Accounting's FDP forms published

RJ was away from his main machine and uploaded five documents to the session
instead, which is how work continued without the gitignored batch. Three were
re-sends of Sept 2026 files (BPLO, OMAG, MBO) — which is exactly what made them
parseable here. One was a duplicate. One was new and substantial.

**The Accounting office's submission is 20 FDP forms in a single 20-page scan**,
covering CY2025 Q3–Q4 and CY2026 Q1–Q2: Form 6 (Trust Fund), Form 8 (LDRRMF),
Form 9 (Statement of Cash Flows), Form 11 (SEF) and Form 12 (Unliquidated Cash
Advances), four quarters each. Accounting had submitted nothing before.
- **Split one file per form per quarter** into `lgu/assets/contents/fdp/` and
  linked individually from a new "Quarterly Financial Reports (Full Disclosure)"
  section on `transparency.html`. RJ's call, and it matches how DILG FDP expects
  them posted — a reader can reach one period without paging a bundle.
- **The scans were NOT re-encoded**, deliberately: ~267 DPI CamScanner JPEGs,
  ~400 KB each, 7.9 MB total against a repo already carrying 155 MB of tourism
  assets. These are financial forms whose peso figures must stay readable, and
  re-encoding an already-compressed LGU export has backfired before (portraits).
- `transparency.html` gained support for an optional per-section `intro`; the
  renderer ignored the field before, so it would have been silently dropped.
- **Flagged to the Accountant, published anyway on RJ's explicit decision:** the
  CY2025 Q3 Form 12's listed balances sum to ₱731,332.00 while the form's total
  reads ₱651,357.00 — the ₱79,975 gap is exactly the three aged rows, so the
  total looks like it counts only the current column. Same form carries an
  advance dated 01/09/2019 sitting in the under-30-days column. Form 12 also
  names ~24 individuals with amounts; FDP prescribes that column, so it is
  required disclosure. All three are written up in the reference-docs README so
  they reach the office rather than living in a chat log.

**Three offices are now actually parsed** in `offices.json` — BPLO (mandate,
4 key functions, 6 services), MBO (mandate of 5, vision, mission, organizational
outcome, CY2027 figures) and MAO/OMAG (6 staff, 7 statistics, 12 programmes,
letterhead email). Nothing renders them yet.
- **MBO's CY2027 figures are a PROPOSED budget** on a budget-preparation form,
  not an approved appropriation. Recorded with that label in `source`; decide
  whether a proposed figure belongs on a public page at all before rendering it,
  and if it is shown, say "proposed" on the page itself.
- MBO's scan is **cropped at the foot of page 1**, cutting the last performance
  indicator across the page break. Needs the LGU's original.
- OMAG's **"Total rice area 60 hectares"** against 5,987.502 ha of agricultural
  land looks low by an order of magnitude — confirm before rendering.
- OMAG's missing organisations list is now **confirmed from the file itself**,
  not inferred: the heading is the document's last line and nothing follows it.

**The MCR re-send verified part of the Citizen's Charter.** It duplicates
pp. 21–26, so no new content, but it is legible: Marriage Licence ₱450.00,
Marriage Certificate ₱100.00 and Death Certificate ₱50.00 are now **confirmed
against the source**, and two services that had empty `fees` were filled with
the form's own "Based on Revenue Code" rather than left blank. A stray
"30 minutes" on the birth-registration entry belonged to the facing page and was
removed. The Charter's own requirement numbering jumps 1 → 6 for births —
**that is the source document, not a parse error; don't "fix" it.** This clears
the civil-registry half of next-step 2 below; business permit and RPT are next.

**IA decision taken (RJ, 2026-11-16):** office profiles render as **expandable
panels on `about.html#departments-section`**, not as per-office pages and not as
a combined offices page. Not built yet — only 3 of 16 offices have content.

## 2026-11-16 — admin PAT diagnostics, and the reference-doc parse structure

**The admin editor's token (the job left over from the merge).** The code side
was already right — `GH_REPO` in `admin.html` has pointed at
`rjfabella/calatrava-lgu` since commit `1dcee55`. What was missing was a
usable failure message: GitHub answers **404, not 403**, for a repo a
fine-grained token cannot see, so the old token (scoped to the archived
`calatrava-tourism-portal`) failed identically to a typo'd password. The LGU
staffer had no way to tell the two apart.
- `validateGhToken()` now returns `{ ok, reason }` — `invalid` / `scope` /
  `readonly` / `offline` — and the sign-in screen prints the matching
  sentence from `GH_TOKEN_ERRORS` instead of "Incorrect password".
- **This repo is public, so a bad token can still get 200** with public repo
  data. GitHub only returns a `permissions` object on an *authenticated*
  request, so the absence of `permissions` is what distinguishes a dead token
  from a genuinely read-only one. Don't "simplify" that back to
  `permissions?.push`.
- The error `<p>` got `role="alert"`, a line-height and left alignment, since
  the messages are now sentences rather than four words.
- **Fixed a pre-existing invisible-text bug on the same screen**: the helper
  paragraph under the Sign In button was `color:rgba(255,255,255,.45)` on a
  white card — white on white, unreadable, and it was the one line telling
  staff a token is needed. Now `var(--muted)` (4.83:1 on white) and rewritten
  to name the repo and the exact permission. The `.auth-box` was evidently
  dark once; the leftover `rgba(0,0,0,.1)` divider is the other survivor.
- All four messages verified in a real browser, including a stubbed 404 and a
  stubbed read-only response.
- **Still a human job: RJ generates the token.** Step-by-step instructions are
  now in `README.md` under "The admin editor's GitHub token" so nobody has to
  reconstruct the scopes. Nothing in the repo can create it.
- Noticed, not changed: the visit-counter badge on the login screen still
  points at `hits.sh/rjfabella.github.io/calatrava-tourism-portal.svg`.
  Repointing it at the live domain restarts the count from zero — RJ's call.

**The reference-doc parse: structure agreed and committed, content still
blocked.** `lgu/data/offices.json` is new and is the target shape for the
Sept 2026 office submissions — 16 offices plus KALAHI-CIDSS and GFPS, each
with `status`, `sourceDocs`, `charterPages`, `has` (what the document
actually contains) and `gaps` (what it doesn't, plus any quality warning).
**Every content field is deliberately empty.** `_schema` in the file defines
each field; `_statusValues` defines `pending-parse` / `covered-elsewhere` /
`awaiting-submission` / `fdp-only` / `parsed` (nothing is `parsed` yet).
- **Why no content: the raw submissions are gitignored** (`lgu/assets/
  reference docs/*`, ~30 MB of scans and DOCX) and exist only on RJ's
  machine. A cloud session clones from GitHub, so they are simply not here —
  and no computer folder is shared with this session. The parse has to run
  where those files are, or the files have to be uploaded.
- **Do not fill these fields from the audit `README.md`.** It is a
  second-hand index written to catalogue the batch, not a transcript. Five
  documents are scans with no text layer (MSWDO, MBO, MEO LBP4, LDRRMF,
  Supplemental Budgets) and must be re-typed with figures checked against
  the scan.
- Offices that submitted nothing (MPDO, MTO, MHO, Accountant, SB, Mayor's
  Office, HRMO) are listed as `awaiting-submission` rather than omitted, so
  the file doubles as the chase-list.
- **A real conflict surfaced, left unresolved on purpose:**
  `MDRRMO_Municipal Emergency Hotline Calatrava.docx` gives **RHU
  0962 462 4365**, while `services.json` carries **Health 0907 237 1460**
  from the LGU's "Calatrava Hotlines" infographic. Both look like live
  numbers and only one can be right. Recorded in the MDRRMO entry's `gaps`;
  **confirm with MDRRMO before touching either.** (Note this also corrects a
  stale line in next-step 6 below: the four hotlines are *not* pending rows —
  all six have been real since 2026-09-10.)
- The `MAO` / `OMAG` label split is recorded too: the office calls itself
  OMAG in its own documents, the site uses MAO from the Citizen's Charter.
  One label per surface.
- **Nothing renders `offices.json` yet, by design.** The IA decision comes
  first: per-office detail pages linked from `about.html#departments-section`,
  or an expandable panel per office there. Whichever wins, office-level
  vision/mission must stay visually distinct from the *municipal* vision and
  mission on the homepage, and any service already in
  `citizens-charter.json` should link to `services.html#charter` rather than
  restate a fee that can then drift.

**Transparency page now lists what the batch actually delivered.**
`transparency.json` gained four rows — Supplemental Budgets Nos. 1–4 CY2025,
Annual GAD Accomplishment Report CY2025 (FDP Form 5), Annual GAD Plan and
Budget FY2027, and LDRRM Fund Utilization Reports Jan–Jul 2026 (FDP Form 8).
The combined "GAD Plan & Accomplishment Report" row was split in two, since
FDP posts them as separate documents for different periods, and the "Annual
Budget" row now says plainly that only supplementals have come in.
- **All four are `pending`, because the files are not in the repo.** DILG FDP
  expects the actual document to be publicly posted, so flipping one to
  `available` means committing that file — un-ignore just it, or copy it into
  the tracked `lgu/assets/contents/` — and setting `href` with spaces
  URL-encoded. The reasoning is in `_pendingNote` in the file.
- The LDRRMF scan needs re-orienting before it is linked: landscape pages,
  alternate pages scanned upside down.
- Verified in a browser: 24 rows, 18 pending, no console errors.

## Standards research

Full governing-standards table (DICT GWTD, WCAG 2.0 AA, RA 10173, DILG FDP,
Citizen's Charter/RA 11032, FOI, SGLG, Transparency Seal) and the 12-section
checklist are in the Claude Project doc `claude/standards-and-checklist.md`
— treat that as the source of truth, this file only tracks status.

## Current repo status (updated 2026-09-06)

> Paths in this section predate the 2026-11-01 repo merge: everything it calls
> `assets/…` or `data/…` now lives under `lgu/`. The status itself has not been
> re-audited since 2026-09-06 — trust `git log` over this section.

Site scaffold is built and functional (7 pages, shared chrome via
`assets/app.js`, content via `data/*.json`) — see `CLAUDE.md` for the
architecture.

**Real / confirmed:**
- Motto, brand colors (green/gold), contact number (0966 439 3711), email
  (andagaotour@gmail.com), Facebook page ("Calatrava Romblon")
- Population: 11,342 (2020 PSA)
- The 7 barangay names and population figures
- **Elected officials** (Mayor, Vice Mayor, 8 SB Members, 3 ex-officio SB
  members) and **13 department heads** — sourced from `Organizational Chart
  2026.pptx`, now in `data/officials.json` and the fuller `data/organization.json`
  (all 61 plantilla positions with salary grade, by office)
- **All 45 frontline services** from the Citizen's Charter 2023 (Edition
  II) — office, classification, transaction type, who may avail, and the
  full requirements checklist with where-to-secure — now in
  `data/citizens-charter.json` and rendered as a browsable accordion on
  `services.html#charter`

**Newly added this session:**
- `data/organization.json` — full org chart (13 offices, 61 positions,
  names + position titles + salary grade), parsed from
  `assets/contents/Organizational Chart 2026.pptx`
- `data/citizens-charter.json` — all 45 services from
  `assets/contents/Citizen's Charter 2023.pdf`, grouped by office
- `data/officials.json` updated with real names for the Mayor, Vice Mayor,
  Sanggunian, and department heads (photos still placeholder)
- `data/transparency.json` now links the actual Citizen's Charter PDF and
  Organizational Chart PPTX under Plans & Reports / Governance
- `services.html` gained a "Citizen's Charter directory" accordion section
  (id `charter`) rendering `citizens-charter.json` — requirements table,
  fees, processing time, per service, with a link to the source PDF page

**Added in a second session on 2026-09-06 (after the parse session above):**
- `data/officials.json` gained `mandate` and `servicePledge` — the official
  RA 11032 mandate text and the LGU's Service Pledge, transcribed from the
  Citizen's Charter's front matter (pages 2–3). `vision`/`mission` were also
  replaced with the Charter's exact approved wording (the previous text was
  a written-for-the-site paraphrase, not the approved statements).
- `about.html` gained a "Mandate & service pledge" section (id `mandate`)
  rendering those two fields, plus a source link to the Charter PDF and a
  download link for the Org Chart PPTX under the departments list.
- `data/transparency.json` restructured: every document now carries a
  `status` of `available` or `pending`, and `transparency.html` renders
  pending rows as non-clickable grey rows instead of dead `href="#"` links.
  Real links added for the Charter PDF, the Org Chart PPTX, the on-site
  charter directory, and the DILG FDP portal.
- `data/contact.json` — the office directory now carries the 13 real
  department heads, with office names matched to `organization.json`.
  The invented `@calatrava.gov.ph` addresses and `0000-000-0000` numbers
  were removed rather than left looking real; `contact.html` renders a
  missing phone/email as a plain em dash instead of a broken `mailto:`.
  **Real per-office emails and mobile numbers were supplied later the same
  day** from the LGU's official office directory sheet and are now in place
  for all 13 offices (personal/office Gmail and Yahoo accounts — the LGU
  does not use `@calatrava.gov.ph` mailboxes today). MDRRMO carries its
  acronym in the office name per the source sheet.
- Elected officials on `about.html` now render the Mayor and Vice Mayor as
  wide `lead-official` cards, with the other 11 in the standard grid.

**Also this session:**
- **The LGU email is `andagaoutour@gmail.com`** (note the `u` in
  "andagaou") — confirmed by RJ against the official directory sheet. The
  site previously carried `andagaotour@gmail.com` in `contact.json` and the
  `assets/app.js` footer; both corrected.
- **Emergency band** added to the shared chrome (`buildEmergencyBand()` in
  `assets/app.js`, `.emg-band` in the stylesheet). It renders **directly
  above the footer** on every page — same placement as the tourism portal —
  with the portal's red (`#B3261E`, sampled from the live site) and the same
  hotline, **0930 326 4161**. The number lives in one constant,
  `EMERGENCY_HOTLINE`. The old hardcoded `.emerg` strip on `index.html`
  (placeholder numbers, homepage only) was removed in favour of it;
  `services.json`'s first hotline entry now carries the real number too.
- **Brand accent green is `#1E740F`** (RJ's choice, 2026-09-06) — set on
  `--ocean`, the token used for links, icons, and highlights. `--deep`
  (`#0E3D1B`) and `--teal` were left alone. Contrast checked for the WCAG
  2.0 AA requirement: 5.9:1 on white, 5.6:1 on cream, 5.1:1 on sand, and
  5.9:1 for white text on the accent — all pass for normal text.

**Readability pass for older users (2026-09-06):**
- **Fonts changed** — display is now **Merriweather** (was Cormorant Garamond,
  a light-stroke serif that read as thin on screen) and body is **Source Sans 3**
  (was Jost, a geometric sans with a small x-height). Both were picked for a
  large x-height and sturdy strokes. Headings run at 700 where they used to be
  300–500. The Google Fonts `<link>` is identical in all seven pages — change
  it in all of them together.
- **Base font size 16.8px → 18.5px**, body line-height 1.6 → 1.7, and every
  component size was raised with it. **Nothing on the site renders below
  12.5px now**; body copy sits at 16–18.5px.
- **Palette adjusted for contrast, not taste** — the antique gold was too light
  to carry small text (3.2:1), so `--gold` went `#B8862F` → `#8A6218` for text
  and `--gl` (`#E6C173`) is now the gold used on dark backgrounds. `--muted`
  darkened to `#586255`, `--deep` to `#123F1E`, and low-opacity white text in
  the footer/breadcrumbs was raised from .45–.55 to .82–.88.
- **Result: zero WCAG AA contrast failures** across index, services and
  transparency (measured, not eyeballed — every text node's computed colour
  against its real backdrop). Was 8 failing styles before.
- **Also added:** a skip link, a real `<main id="main">` landmark (injected by
  `wrapMain()` in `initChrome`, since the pages had no landmark at all),
  `:focus-visible` outlines, `aria-current` on the active nav item, 44px
  touch targets on nav/footer/social links, a 26px hit area on the hero dots,
  and a `prefers-reduced-motion` block. The hero slider now pauses on
  hover/focus and does not auto-advance for reduced-motion users (WCAG 2.2.2).

**Agency logos for the Good Governance section (done 2026-09-06):**
- The homepage "Recognition & certifications" band now shows real agency
  marks instead of generic line icons. `data/site.json` recognitions take an
  optional `logo` path; `index.html` renders it on a white circular plate
  (`.seal-logo`, 72px) because the band is dark green and the marks are
  full-colour. If the image 404s the line icon reappears automatically.
- Logos in `assets/logos/`: **`dict.png`** (supplied by RJ; renamed from
  "DICT Logo.png" so the URL has no `%20`), **`dilg.png`** and **`npc.png`**
  (downloaded from Wikimedia Commons via `Special:FilePath?width=320` —
  official PH government works, public domain under RA 8293/10372).
- **The real SGLG seal arrived** — RJ added `assets/logos/DILG_SGLG.png`, so
  that entry no longer falls back to the plain DILG seal. He also supplied
  `NPC_Logo_1.webp` (the full NPC lockup with wordmark), which replaced the
  downloaded keyhole-only `npc.png` everywhere; `npc.png` was deleted as
  unused. `Bagong_Pilipinas_Logo.png` was already in the folder.
- Two gotchas worth remembering: the `hidden` attribute **does not hide an
  `<svg>`** (it is an HTML-only IDL attribute), so the icon fallback is
  toggled with an `.is-fallback` class; and in the `onerror` handler you must
  grab `closest('.seal-chip')` **before** calling `this.remove()`, or the
  element is already detached and the lookup returns null.
- **Still unresolved: nobody has confirmed Calatrava actually holds these
  statuses.** "NPC Registered", "SGLG" and "eGovPH Ready" came from the
  original placeholder scaffold. A real agency seal beside an unverified
  claim reads as a false certification — worse than a generic icon. Confirm
  each with the Mayor's office, and drop any entry that does not check out,
  before this page goes public. "Full Disclosure Policy" is the safest of the
  four now that the Transparency page backs it up.
- **All logos were cropped and downscaled (2026-09-06)** with Pillow (now
  installed): transparent margins trimmed to the artwork's alpha bounding box,
  then capped at 480px on the long side. `dict.png` had ~30% empty margin,
  which is why it looked shrunken in its plate — it now fills the 104px plate
  at 84×104. Total saving ~360 KB. **If a logo is ever replaced, crop it the
  same way** or it will render small next to the others.

**Homepage layout work (2026-09-06):**
- **Recognitions are now certification cards** (`.certs` / `.cert-card`,
  replacing the old `.seals` / `.seal-chip` pills). White card on the dark
  band, inset gold hairline to read as a certificate, a **fixed 104px logo
  plate** and a `min-height` so all four cards stay identical even though the
  marks differ wildly in proportion — DICT is portrait, SGLG and NPC are
  landscape, DILG is square. Verified: all four render 282×268.
- **Footer "In partnership with" now shows logos**, not text chips — DILG,
  DICT, NPC and Bagong Pilipinas on uniform 138×70 white plates (the footer
  is dark, the marks are full-colour). Driven by the `PARTNERS` array in
  `assets/app.js`; each falls back to its old text chip if the file is
  missing. The agency name lives in `alt`, so nothing is lost to screen
  readers.
- **The header CTA** (`.nav-cta`) is a solid accent-green button with a gold
  underline, symmetrical 14/28px padding, a drop shadow and a hover lift. It
  carried an icon briefly; RJ had it removed. **Its selector must stay
  `.nav-links .nav-cta` (0,2,0)** — plain `.nav-cta` (0,1,0) loses to
  `.nav-links a` (0,1,1) and the button silently collapses to a text link's
  padding.
- **The "Services" tab was removed from the nav** (RJ, redundant with the
  Online Services button). `services.html` is now reached only through that
  button and the footer links. **Watch this:** that page holds the whole
  Citizen's Charter (45 services), the service groups and the emergency
  hotlines — far more than "online services" — so if constituents report
  trouble finding the charter, the fix is to relabel the button "Services" or
  point it at the top of the page rather than `#online`.
- **The mobile menu had no Online Services entry at all**, so removing the
  Services tab left `services.html` unreachable on phones. A `.mob-cta`
  button was added to the mobile nav to match the desktop header.
- **Vision & Mission now appear on the homepage** (`#vision-mission`, placed
  between the eLGU band and the Mayor's welcome so the light/sand/light
  rhythm holds). Framed two-up card, gold top rule, circled icons, and a
  faint municipal seal watermark behind it.
  **The mission is rendered as a list, not a paragraph** — the Citizen's
  Charter states it as eight numbered commitments, and a long centred
  paragraph is hard to read, especially for this site's older audience. That
  meant adding `missionLead` + `missionPoints` to `data/officials.json`
  alongside the existing single-string `mission`, which `about.html` still
  uses. **Keep the two in sync when either changes.**

**Mobile audit — all 7 pages at 375px (2026-09-06):** no horizontal scroll, no
text under 12.5px, no WCAG AA contrast failures, no undersized tap targets.
Two 21–22px `.mandate-note` links (about + services) were padded to clear 24px.
The charter tables and the contact map scroll inside their own containers by
design and are excluded from the overflow check. Mobile menu items measure
59–64px tall with a 48×48 close button.

**Facebook → News sync: BUILT AND THEN SCRAPPED (2026-09-10). Do not retry.**
- **Why it's dead: the municipal PIO account is a personal Facebook *Profile*,
  not a Page.** Meta's Graph API exposes no endpoint for reading a Profile's
  posts — that is a deliberate platform restriction, not a permissions or
  App Review problem, so no token, app, or workaround makes it work. Every
  automated route (Graph API, Page Plugin, third-party widgets like Juicer or
  EmbedSocial) depends on the account being a Page.
- **The one thing that would change this:** Facebook can convert a Profile
  into a Page. If the LGU ever does that, the approach below was sound and
  the removed code is recoverable from git history (commits `4c4c2a7` and
  `ca0da4c`, removed after).
- What was built and removed: `scripts/sync_facebook.py`, the
  `.github/workflows/sync-facebook.yml` cron job, `docs/facebook-sync-setup.md`,
  `data/news-fb.json`, and `assets/news/`. `news.html` and the homepage no
  longer merge two sources; `data/news.json` is the sole source again, and
  the repo is back to zero build tooling and zero CI.
- **Findings worth keeping if this is ever revisited:** reading a Page you
  administer with your own app needs no App Review (Standard Access covers
  `pages_read_engagement`); Facebook's CDN image URLs are signed and expire
  within weeks, so photos must be copied locally rather than hotlinked; and
  Meta retires Graph API versions on a ~2-year cycle.
- **The Page Plugin iframe was rejected earlier for separate reasons** that
  still stand if anyone suggests it: it can't take alt text or honour the
  site's 18.5px type, and it contacts Meta for every visitor before any
  consent (RA 10173).
- **Consequence: the News page has no content pipeline at all.** It renders an
  empty state until someone adds items to `data/news.json` by hand. If news
  matters, the realistic options are a small admin form following the tourism
  portal's `admin.html` GitHub-API pattern, or staff editing the JSON.

**The under-construction popup was removed (2026-09-10)** at RJ's request —
`buildNotice()`, `closeNotice()`, `TOURISM_URL`, and the whole `.uc-*` CSS
block are gone. It had become a dead end anyway: its "Continue" button was
hidden in commit `2a3b767`, leaving only "Go back to Tourism Portal".

**Live-site bug sweep and fixes (2026-09-10, after PR #1 went live):**
Audited https://rjfabella.github.io/calatrava-lgu/ and fixed everything found.
- **Fake emergency numbers were dialable.** Police / RHU / BFP rendered
  `0000-000-0000` as working `tel:` links. `renderHotlines()` now only emits a
  link when a number is real (7+ digits, not all zeros); anything else renders
  as a non-clickable pending row pointing at the MDRRMO number. **Never let an
  unconfirmed hotline look callable** — a dead `tel:` in an emergency is worse
  than a blank.
- **All five news items were fabricated** (invented permit extensions,
  ordinances, bid invitations) and 87 days stale. Removed. `data/news.json`
  now holds an empty `items` with a documented `_example`; `news.html` shows an
  empty state, and the homepage hides its news section entirely when empty.
- **The DPO email `dpo@calatrava.gov.ph` was invented** and unreachable (the
  LGU has no `@calatrava.gov.ph` mailboxes). Removed from the footer. A `dpo`
  object now sits in `data/contact.json`, empty on purpose, and `privacy.html`
  renders it automatically once filled.
- **New `privacy.html`** — the footer's "Privacy Notice" was `href="#"`, which
  RA 10173 requires to be real. Written to describe what the site *actually*
  does: no collection, no analytics, no cookies of ours, with Google
  Fonts/Maps and GitHub Pages named as the third parties that do see requests.
  Revisit it the moment any form or online transaction is added.
- **`[Punong Barangay]` placeholders** replaced with a graceful "To be
  announced"; captains are empty strings in `barangays.json` until real names
  arrive.
- **The Mayor's photo rendered as a 614px solid green block** (`<img src="">`
  failing into an `onerror` that painted the wrapper `--deep`). Replaced with
  a `monogram()` helper in `app.js` — initials on the sand tone — used for the
  mayor's welcome and all 13 official photo slots. Reads as pending, not
  broken. **Don't reintroduce `<img src="">`.**
- Single-slide hero no longer renders a lone slider dot; the charter PDF link
  got a real tap target.
- Re-audited all 8 pages at 375px: no overflow, no text under 12.5px, no
  contrast failures, no tap targets under 24px, no images missing alt.

**Portraits replaced with a matched set (2026-09-16).** The LGU re-shot all
13 as one composite series — same municipal-hall green backdrop with flag,
same seal, **no caption bands**, all 1536×2047 (3:4) — and dropped them in
under the same filenames, so `officials.json` needed only one change: the
Mayor's file is now `Portrait_Mayor.jpg` (the old `Portrait_Mayor1/2.jpg`
and `MBF Portrait.png` went into `assets/images/Archive/`, which is now
gitignored — they survive in git history). Faces were cross-checked against
the previously verified set; the mapping is unchanged.
**Lesson: don't re-encode the LGU's exports.** They arrive already compressed
harder than a q86 re-save, so downscaling 1536→960 *grew* the files by ~23%
(2.0 MB → 2.4 MB total). The 960×1280 versions are what's committed — fine
visually and correctly sized for every render — but the next drop should be
used as-is. If bytes ever matter, ask RJ for the originals rather than
re-encoding a second generation.

**Officials' portraits — all 12 first added 2026-09-12.**
- The LGU dropped 14 files into `assets/images/` named by initials
  (`Portrait_VM-EFF.jpg`, `Portrait_SB-HFF.jpg`, …). **Every mapping was
  confirmed against the name printed on the photo itself**, not just the
  filename — the studio portraits carry a "HON. NAME / ROLE" caption band.
  `SB-EMM` didn't match Emil Ralph M. Fajel's initials, but its caption reads
  "HON. EMIL RALPH F. FAJEL", which settled it.
- Two officials came with a second file. **RJ chose the candids** (`SB-VCM`,
  a selfie; `SB-RFR`, an event photo) over the studio "2" versions, which
  were then deleted. Both candids were cropped to 3:4 — RFR anchored to the
  top edge because his head sits right at it, VCM trimmed evenly at the
  sides. RFR is only 508×677 (its native width); at the grid's 153×203 that
  is still 2.5× density, so it is fine, but it will look soft if the frame
  ever grows much.
- **The files were cropped and downscaled in place** (originals are with the
  LGU). The studio photos are 2:3 with the caption band in the bottom ~11%;
  the grid frame is 3:4. Removing the band by cropping to `width × 4/3` from
  the top yields exactly 3:4 — the template was clearly built as a 3:4 photo
  plus a band — so no side crop and no `object-position` hacks. `SB-NFF`'s
  caption sat higher than the others and needed a tighter crop. All are now
  900×1200 JPEG, roughly half their original weight. **If a new portrait
  arrives, crop it the same way** or its caption will show through the frame.
- **Two names differed between the org chart and the photo captions; RJ
  ruled the photos are correct** and both `officials.json` and
  `organization.json` were updated to match (2026-09-12):
  1. *Emil Ralph M. Fajel* — **the org chart was right after all.** RJ first
     said to follow the photo caption ("F."), then corrected himself: the
     middle initial is **M.** The photo's caption is the one with the typo.
  2. **NorvelKimwell F. Falcutila** — also the org chart's version, with RJ's
     capitalisation (one word, capital K, "F." restored). The photo caption's
     two-word spelling without the initial was the error. Briefly changed to
     the caption's form and reverted the same day.
  **Net result: both names follow the org chart. The photo captions are the
  ones with typos.** The order of events matters only so nobody "corrects"
  either name from the photos again.
  The org chart PPTX in `assets/contents/` still has the old spellings; it is
  the source document and is left untouched.
- `Banner.jpg` (2048×853) arrived in the same drop with no instruction. It
  is committed but not wired in — presumably a future hero slide.

**Mayor's portrait — RESOLVED 2026-09-11.** The LGU supplied two portraits
(`assets/images/Portrait_Mayor1.jpg`, `Portrait_Mayor2.jpg`, both 1536×2047)
and asked for **#2** on the homepage welcome and the Government page. It is
the same person as the earlier `MBF Portrait.png`, so the "M.B.F." monogram
question is settled by the LGU's own instruction — the initials are simply
not R.M.F. Both `welcome.photo` and `elected[0].photo` in `officials.json`
now point at `Portrait_Mayor2.jpg`. The portrait is 3:4, which is exactly the
officials-grid frame (no crop) and a ~3% top/bottom crop in the 4:5 welcome
frame — the face is nowhere near it. `Portrait_Mayor1.jpg` and
`MBF Portrait.png` are now unused; the latter (1.3 MB) could be deleted.

**Known gaps / needs a human decision before this goes further:**
- **`fees` and `processingTime` in `citizens-charter.json` are auto-extracted
  from the PDF's tables and are best-effort, not verified** — the PDF's
  multi-row step tables don't extract perfectly (wrapped cells, occasional
  merged lines). `requirements`, `classification`, `transactionType`, and
  `whoMayAvail` came from cleanly bordered table cells and are reliable.
  Before quoting a fee to a resident from this data, cross-check the cited
  `sourcePages` in the actual PDF.
- **Discrepancy resolved 2026-09-06:** `data/services.json` was reconciled
  by hand against the Charter PDF (not against the auto-extracted JSON) and
  expanded from 20 to 41 services across the same 8 groups. Both known
  discrepancies were real and the PDF won: Death Certificate is **₱50**
  (was ₱100) and the Marriage License is **₱450** (was ₱200). Figures
  spot-checked directly in the PDF: birth/death/marriage registration
  (pp. 21–26), cedula (p. 51), RPT (pp. 53–54), building permit (pp. 64–65).
  Where the Charter does not fix an amount the card now says
  "Per Local Revenue Code" or, for a genuinely unstated fee,
  "See Citizen's Charter" — rather than inventing a peso figure.
  Still worth considering longer term: have the cards pull fee/time from
  `citizens-charter.json` so there is only one number to keep current.
- **"Municipal Administrator's Office" does not appear in the 2026 org
  chart at all** — the old placeholder department list in `officials.json`
  assumed one existed. Removed from the department list rather than left as
  a placeholder. Worth confirming with HR whether Calatrava's plantilla
  simply doesn't have this position (common for smaller municipalities) or
  whether it was omitted from the chart by mistake.
- **Salary grades are included in `organization.json`** (as supplied in the
  PPTX) but not surfaced on any public page yet — decide whether to show SG
  per position on a public "full org chart" page (common practice for PH
  LGU transparency pages) or keep it as backing data only.
- One typo in the source PPTX was corrected during parsing: the Assessor's
  slide read "OFFICE OF THE OFFICE OF THE MUNICIPAL ASSESSOR" (doubled
  prefix) — normalized to "Office of the Municipal Assessor" in
  `organization.json`.
- Term dates ("2025–2028") for elected officials are carried over from the
  prior placeholder and are NOT confirmed by the org chart (which has no
  term-date field) — verify against the 2025 SOCE/COMELEC proclamation.
- **Source documents are linked from `assets/contents/`, not copied
  elsewhere.** A second session briefly created a parallel
  `assets/documents/` folder with renamed copies of the same PDF/PPTX;
  it was removed. One folder, one copy — `assets/contents/` — linked from
  `transparency.json` with URL-encoded spaces
  (`assets/contents/Citizen's%20Charter%202023.pdf`).
- **Uncommitted work sat in this repo across two same-day sessions.** The
  second session started from a `git status` snapshot that predated the
  first session's writes and overwrote `data/officials.json`, briefly
  dropping the `welcome` object that `index.html` renders. Recovered.
  Commit at the end of a session, and re-check `git status` before writing
  any `data/*.json` that another session may have just produced.

**Still placeholder — pending real data:**
- ~~Official photos~~ **DONE 2026-09-12** — all 13 elected officials now have
  portraits. See "Officials' portraits" below for how the files were prepared
  and two name discrepancies the photos surfaced.
- ~~Barangay captains for all 7 barangays~~ **DONE 2026-09-22** — names +
  mobile numbers from the LGU's printed directory (photo), emails from the
  LGU's Google Contacts "Barangay's" label (screenshot), official seals
  pulled from the MNAO office-profile .docx into `assets/images/barangays/`.
  Three emails (Linao, Pagsangahan, San Roque) were cut off after "@gm…" in
  the screenshot and were completed as @gmail.com — confirm with the LGU.
  Falcutila's spelling follows the earlier org-chart decision
  ("NorvelKimwell"); the printed directory writes it "NORVEL KIMWELL".
- ~~Emergency hotlines~~ **DONE 2026-09-10** — the site-wide emergency band
  now carries a second line with Police, Fire, Health and Coastguard beneath
  the Emergency Command Center number. Those four are read from
  `data/services.json` at runtime by `fillEmergencyDepartments()` rather than
  duplicated into `app.js`, so the band and the Services page can never
  drift; only the order and the command-centre number are hardcoded. If the
  fetch fails the second line stays hidden and the main hotline is
  unaffected. Sanitation is deliberately left off — not an emergency service.
  All six are real, from the
  LGU's official "Calatrava Hotlines" infographic: Emergency Command Center
  0930 326 4161, Police 0998 598 5883, Fire 0999 433 3661, Health
  0907 237 1460, Coastguard 0995 660 2401, Sanitation 0929 436 2082. Office
  names follow the infographic so they match the posted version residents
  see. These are public hotlines and remain distinct from the office-head
  mobile numbers in `contact.json`.
- Real news items — `data/news.json` is deliberately empty; the page shows an
  empty state until someone adds items by hand (no automated source exists —
  see the scrapped Facebook sync above)
- A designated Data Protection Officer (`dpo` in `contact.json`, empty)
- Real news items, ongoing programs, Full Disclosure Budget/Procurement
  PDFs (Annual Budget, SRE, APP, ordinances, resolutions, executive orders
  — all marked `"status": "pending"` in `transparency.json`)
- Real recognition/award seals (currently placeholder labels)
- Municipal Hall map embed URL (currently a generic Google Maps embed)
- Founding year / municipal history details

## Open questions (unresolved, need Mayor's office input)

- Who is the designated ICT/MIS focal person?
- Any existing online systems (permits, e-payment) that this site needs to
  integrate with?
- Hosting preference: GovCloud vs. GitHub Pages (current plan is GitHub
  Pages — confirm this is acceptable, since GWTD favors GovCloud/DICT-vetted
  hosting)
- Is there a branding guide beyond the seal that this site and the tourism
  portal should both follow?
- Does the Municipal Administrator position exist? (see gap above)
- Should salary grades be public on the site, or internal-only?

## Next steps

1. ~~Reconcile `data/services.json`'s fee/time summary cards~~ — done
   2026-09-06. Optional follow-up: refactor `services.html` to source
   fee/time from the Charter data directly so there's only one number to
   keep current.
2. Spot-check `data/citizens-charter.json`'s `fees`/`processingTime`/
   `personResponsible` arrays against the PDF for the highest-traffic
   services first (business permit, civil registry, RPT) before treating
   them as authoritative.
3. Chase the Mayor's secretary for the remaining checklist items: photos,
   barangay captains, hotlines, FDP budget/procurement documents, term
   dates. **2026-09-22 update:** a first batch of 30 office documents
   arrived and was audited into `assets/reference docs/` (see its
   `README.md`). Still nothing for: Cicha (item 1, unclear), Pledge, Brief
   History, CLUP, LDIP, MPDO, the Annual Budget ordinance itself (only
   the four 2025 supplementals came), Punong Barangay contacts. Three files
   are duplicates of content already parsed (Citizen's Charter pp. 21–26
   and 64–67; a generic NBC B-02 form).
4. **2026-09-24 IA change.** Government lost Vision/Mission and Mandate
   (still in `officials.json`, still rendered on the homepage); History moved
   to a new **About Us** tab along with the Find-us map from Contact. Header
   CTA is now plain "Services". The history text is DRAFT, compiled from
   Wikipedia and **not yet verified by the LGU** — see `_historyNote` in
   `officials.json`. Department acronyms come from the Citizen's Charter; the
   Accountant's and Vice Mayor's offices have none there, so their chips are
   deliberately blank rather than invented. One dept-head portrait is unused
   (MLGOO — a DILG-assigned officer, not an LGU office). The Mayor's and
   Vice Mayor's offices are deliberately absent from the departments grid;
   both lead the Elected Officials grid above it.
5. **2026-09-24, later.** Barangays left the main menu and is now a tab in
   About Us (History / Barangays / Map); `barangays.html` is a redirect stub.
   Emergency hotline tiles carry generic inline pictograms, deliberately NOT
   the PNP/BFP/PCG official seals — those are government marks and need the
   agencies' written authorisation before a municipal site reproduces them.
   See `_hotlineIconsNote` in `services.json`.
6. Parse the reference-docs batch into JSON — office profiles (mandate/
   vision/mission/services for BPLO, MASSO, MBO, MEO, MSWDO, MNAO, OMAG,
   KALAHI), the 4 emergency hotlines (replace the pending rows), the 7
   barangay seals from the MNAO doc, permit forms as downloads, and the FDP
   documents (GAD AR 2025, GAD PB 2027, LDRRMF Jan–Jul 2026, Supplemental
   Budgets 1–4 CY2025) into `transparency.json`. Not started — RJ wants
   structure agreed first.
5. Decide the Municipal Administrator and salary-grade-visibility questions
   above.
6. Run a WCAG 2.0 AA pass once real content (esp. photos, PDFs) is in place.
7. Decide on hosting (GitHub Pages vs GovCloud) with the Mayor's office
   before final launch, given GWTD's hosting guidance.
