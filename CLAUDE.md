# Trail Visitor Spending Ledger — instructions for Claude

This repo is one file. `index.html` is the whole tool: markup, CSS, JavaScript and
data, no build step and no dependencies. It must keep running by double-clicking it.

**Read the file-map header comment at the top of `index.html` before editing
anything.** It is a table of contents plus a maintenance manual, and its "TO ADD…"
lines give the one-line edit paths.

There is a `pmr-build-standard` skill. Load it before any substantial change — this
file is the repo-specific layer on top of it, not a replacement for it.

## Who this is for

Jon has no coding background and edits through GitHub's web UI, not git.

- **Deliver complete files, not diffs.** He pastes whole files into GitHub's editor.
  A patch fragment is unusable. For a large file, say what changed and where, then
  give the whole thing.
- **Never say "add this to your CSS."** Name the file and hand over the finished
  result.
- **Name what a choice costs, not only what it buys.** No solutions, only tradeoffs.
- **Ask before restructuring.** A refactor that touches the whole file means he has
  to re-paste and re-verify the whole file. Sometimes worth it; always his call.

## Where it lives

| Thing | Where |
|---|---|
| Tool repo | `postmillennium-MTB/studies` (lowercase — renamed from `Studies`, and Pages paths are case-sensitive) |
| Served from | `https://postmillennium-mtb.github.io/studies/` |
| Site wrapper | `postmillennium-MTB/pmr-website` → `studies/index.html` |
| **Canonical URL** | `https://www.postmillenniumrenaissance.com/studies/` |

The canonical host is the **www** form: it matches the `CNAME` file in
`pmr-website` and the sitemap, so a shared link never eats a redirect. github.io is
an origin, not an address to hand anybody — `<link rel="canonical">`, `og:url` and
the Share button all point at PMR.

**This tool always runs inside a cross-origin iframe** — the PMR wrapper page, and
Pinkbike articles under the handle `redfoxrun`. Everything below about `target="_top"`,
permission policy and the postMessage bridge follows from that.

## Structure

```
<head>
  pre-paint theme shim ...... the ONLY logic outside the main script; see below
  <style>  theme palettes (default FIRST, and why), then components
<body>
  utility bar ............... PMR home link · theme switch · share · print
  masthead, tab bar, filter bar, panels — mostly empty shells that JS fills
  <script>
    ==== one contiguous DATA block ====
    SITES · CONF_META · UNIT_META · link icons · FOREIGN_SITES · STORIES
    SHARE/HOME URLs · PMR_ORIGINS · EXCLUSIONS · THEMES · TABS
    /* ===== END OF DATA — everything below is logic ===== */
    tuning constants, render functions, theme, share, deep links, init()
```

## The rules that matter here

**One file.** No framework, no build step, no `package.json`, no CDN link, no
splitting CSS or JS out. The single file is the point.

**All data above `END OF DATA`.** Content — figures, labels, citations, URLs, theme
palettes, tab definitions — lives in that block. Logic lives below it. A label typed
inline in a render function, or a threshold living inside an `if`, is a bug.

**Anything repeating is a registry.** `SITES`, `FOREIGN_SITES`, `EXCLUSIONS`,
`CONF_META`, `UNIT_META`, `THEMES`, `TABS`. Adding one of a thing should be one line:

| To add | Do |
|---|---|
| a site | one entry in `SITES`, including its `place` (a city only if certain, else the state or country; left out, its Show-study-names label is the bare name) |
| a non-USD study | one entry in `FOREIGN_SITES` — same field contract plus `cur` and `curSym`. It lists in the Sources tab and is held out of the chart. Read that array's comment before wiring up a normalized-currency view |
| a tab | write the render function, add one line to `TABS` (it becomes shareable at `/studies/#<id>` for free) |
| a theme | one entry in `THEMES` + one CSS `[data-theme="…"]` block. Nothing else — not even the pre-paint shim |
| an exclusion | one entry in `EXCLUSIONS` |
| the corner logo | not a registry: two words on the `.pmr-link` tag, under `CORNER LOGO SETTING`. `data-logo` is `script` or `text`, `data-logo-color` is `orange` or `slate` |
| a place story | one entry in `STORIES` — `ids` are the `SITES` / `FOREIGN_SITES` ids it covers (two rows about one place share one entry), `paras`, and up to three `links`. A new site with no story simply shows no chevron |

**Mobile-first.** Base styles are the phone; `@media (min-width: …)` adds the desktop.
Touch targets ≥ 40px.

**Never color alone — and tiers have no color at all.** A confidence tier is a badge
**fill treatment** (solid / tinted / dashed outline, in the theme's own ink) **plus** a
letter **plus** a word. It used to be green/amber/red; the green was the Local bar's
green and the red sat next to the Non-local bar's, so "verified" read as "local".
Every bar carries its cohort as a text label. Every value carries its unit badge.
Themes move the cohort colors, which is only safe because none of the meaning ever
rested on the color.

## Sourcing discipline — the part that is not negotiable

This tool's entire value is that it does not inflate certainty.

- **Never invent a figure, and never invent a URL.** A row with no verified link
  renders as plain text.
- **Every figure traces to a page number in a named study**, or is marked `calc`
  with the arithmetic written out in its note **and the reason for it** (what the source
  printed instead, and why the conversion puts the row on the same footing as its
  neighbours). The tool's own text never says who did the arithmetic; it says what was
  done and why.
- **A gap beats a guess.** If a source printed no rate and none can be derived from
  its own printed numbers, the field stays empty.
- **`mtb` grades the study, not the place.** Bentonville is a famous mountain bike town and its row is `mtb:"n"`, because the figure was read from a study of all bicycling in Northwest Arkansas. If an MTB-specific figure for the same place is ever found in a source, it is a new row (`mtb:"y"`), not a change to this one.
- **Tier honestly.** `conf` grades *how the number was obtained*, not how good the
  study or the trail is. Chattanooga is `V` on a narrow study; that is correct and
  has been questioned once already. The reason for every row's tier is written in the
  README, under "Why each study sits in its tier": a new row, or a changed `conf`, needs
  its line there too.
- **Units are not normalized, and neither is currency.** Forcing everything to "per
  day" would require inventing an average trip length for studies that never reported
  one. Non-USD studies go in `FOREIGN_SITES` and are held out of the chart: the
  chart shares one dollar axis, and a figure in another currency drawn on it reads as
  directly comparable when it is not. A normalized view is wanted eventually, and it
  needs an FX table — but "normalized" means nothing until the screen says *which*
  rate and *as of when*. Year-of-study and today's rate answer different questions.
  Never pick one silently.
- **"via TPL" rows link the compilation as the primary source and the original study
  as a second, differently-iconed link.** The citation must point where the number
  was actually read. The two documents did not get the same scrutiny and must never
  look interchangeable.
- **Check whose figure it is.** A report's literature review quotes other places' numbers. The Oakridge row carried a Jackson Hole, Wyoming survey as its own riders' for this reason, tiered `V`, with a note saying the opposite.
- **Two numbers are a range only if the source says so.** Keene's $145 includes mountain bike equipment and its $106 does not; Central Ohio's old $22 high end was a meals-only average among buyers.
- **A blend goes in the column most of its users belong to.** Where a source averages locals and visitors together, use the column the source says the majority belong to, and say in the note that it is a blend. Central Ohio and Keene are both in Local for this reason. Eastern Trail is the known exception: nothing says how many of its users are local.
- **Write down the judgment calls.** A decision that moves, drops or re-reads a figure gets an entry in the README's "Decisions and why": the question, the evidence with page numbers, the options, the choice and what it costs.
- **Every figure is in the study's own dollars, and a compilation usually is not.** The TPL Green Paper restates everything to 2024 dollars (its footnote says so). Four rows carried those figures until December 2026, and one of them, Kingdom Trails, was a different trail's figure from the same report. Open the original before a row ships.
- **Do not host study PDFs in this repo.** Copyright exposure on consultancy and
  university reports, and the credibility cost is worse than the legal one. Use
  Wayback snapshots — `archiveUrl` and `origArchiveUrl` are wired and take precedence
  over the live URL when populated.

## Recorded traps — do not "clean these up"

Several comments in `index.html` mark bugs that already happened. Deleting one to
tidy up reintroduces the bug.

- **CSS theme order.** `:root` and `[data-theme="x"]` have identical specificity,
  so whichever is declared last wins. The default theme's block (**Daylight**) goes
  **first** and carries the bare `:root` selector, which is also what paints before JS
  runs. Every other theme is a plain `[data-theme]` block after it and must state
  *every* variable itself, or it inherits Daylight's. Changing the default means
  moving that selector, moving the block, giving the old default a `[data-theme]`
  selector, setting `DEFAULT_THEME`, and updating the `theme-color` meta. It also means
  changing the starting color in the wrapper (`pmr-website/studies/index.html`, the
  `theme-color` meta and the `html, body` background), or the PMR page flashes the old one.
- **`--card-glow` is a transparent shadow, not `none`.** It sits inside
  comma-separated `box-shadow` lists, and `none` is illegal as a list item — it would
  kill the whole rule.
- **`fmtMoney` rounds to cents before deciding on decimals.** A naive trailing-zero
  strip turned $245.40 into "$245.4".
- **`TABS[].render` is a function name string, not a reference.** The render functions
  are declared further down the file; looking them up by name at click time dodges a
  declaration-order trap.
- **A range bar draws two segments,** solid to the low bound and hatched beyond it.
  Drawing only the high bound made GMUG's $329–$617 read as a flat "$617".
- **An unrecognized `conf` stays visible** (`filterTiers[s.conf] !== false`, not
  `=== true`) and renders a grey `?` badge instead of throwing. A typo in one data row
  used to blank the whole tab.
- **The ranges control is read from the registry in `init()` too,** not only in the
  click handler. It used to be correct on first load purely by luck of `TABS` order.
- **The source table always prints the full reported range,** ignoring
  `filterShowRanges`. That control is hidden on the Sources tab, so a viewer who
  switched it off on a chart would otherwise see bare low bounds with no way back.
- **Never put a `min-width` on `.srctable`, and never let it grow much past ~460px
  of intrinsic width on a phone.** A wide `table-layout:auto` table inside
  `overflow-x:auto` does *not* stay inside it: Chromium propagates the table's
  intrinsic width to the root scroller and the whole page pans sideways (166px at
  360px wide, measured). `max-width:100%` on the wrapper, `overflow:hidden` on the
  card, `grid-template-columns:minmax(0,1fr)`, and `contain` all fail to stop it.
  `table-layout:fixed` stops it and gives six 50px columns; `overflow-x:hidden` on
  `<html>` only blocks the *user* from panning and is unreliable on iOS. The fix in
  place is that phones get stacked cards instead of a table. **And beware the probe:
  `document.body.scrollWidth` stays at 360 and reports no problem — only
  `window.scrollX` after an attempted scroll catches this.**
- **Never hide a tooltip on `mouseleave`.** A browser synthesizes compatibility
  mouse events after a tap, in this order:
  `pointerdown → touchstart → touchend → mousemove → click → mouseleave`.
  A `mouseleave → hideTip` therefore fires straight after the `click` that showed
  it, and the tooltip never appears on a phone at all — which silently made every
  citation and caveat unreachable from both charts. Hover is gated on
  `pointerType === "mouse"` via POINTER events, which the synthesized mouse events
  cannot reach; the tap path reads its type from `pointerdown`, not from the
  click, because a click is not a PointerEvent in every browser. All of it lives
  in `wireTipTarget`, used by both the bars and the range dots — it was duplicated
  before, so this bug existed twice.
- **`showTip` clamps to the viewport LAST, on both axes, after the flips.**
  Flipping away from the right edge without clamping walks off the left one: on a
  375px screen a 270px tooltip flipped left for any tap past x=87 — 52% of the
  width — and landed at x=-175, two thirds off-screen with the text sheared
  mid-word. Flipping alone is only safe while the viewport is far wider than the
  tooltip.
- **The theme buttons carry `data-theme-id`, not `data-theme`.** The palette blocks select on `[data-theme="…"]` with no element, so a button with that attribute repaints itself in that theme and its unselected label drops to 2.0:1 contrast.
- **`.srcval` must not be `nowrap`.** A long range plus its badges pushed the Sources tab 45px sideways at 640px. Only the figure (`.srcnum`) is held whole.
- **The theme preference is stored as `"id|scheme|picked"`, not just the id.** That is what
  lets the pre-paint shim in `<head>` set both the palette and the light/dark scheme
  without knowing the `THEMES` registry exists. The storage key string is duplicated
  in the shim on purpose; both sides say so.
- **Only a click on the theme switch saves a theme (`rememberTheme`), never page load.** It
  used to save on every load, so everyone who visited while Ledger was the default had
  Ledger stored unasked, and the October 2026 change to Daylight never reached them. The
  shim ignores an entry for `ledger` or `daylight` without `picked`. Someone who really did
  pick Ledger before the fix has to pick it once more; the two cases look identical in
  storage. If the default changes again, nothing needs adding to that rule.

- **The bar value column is a fixed width (`--val-w`).** Each bar is a percentage of
  its own track, and the track is whatever the row has left after the value beside it.
  With a value column that sized itself to its text, tracks measured 166–211px at 375px
  wide, so the same dollar amount drew up to ~27% longer or shorter depending on the
  row. The Log axis row reads the same `--lab-w` / `--val-w` so its ticks land over the
  tracks. Widen the variable if a value overflows; never let the column size itself. A range with cents (GMUG, Helena) is wider than the phone column, so `barLine` puts a `<wbr>` after the dash, and on desktop the badges drop under the number.
- **The Range view is SVG measured at render time, and the 22 is the card.** `renderRangeView` takes the panel's width minus 22 (the `.rangewrap` card's 10px padding and 1px border, both sides). Change that padding and change the 22. It redraws only when the width really changes (a rotation), not when a phone's address bar resizes its height; the tap targets are invisible 12px circles (half a row, so neighbours never overlap), drawn last inside each row so no label or dot paints over them.
- **Every dot in the Range view shows its unit at all times; only the study NAME is hover-only.** The old Range tab's bare dots broke the rule that every value carries its unit, and hiding the name must not bring that back. The unit is its own `<text>` and the name (`.stripname`, via `fitName`) is a second one beyond it, so truncating the name can never drop the unit. Each row is one `<g class="striprow">` so that pointing at any part of it, not just the dot, reveals the name. There is deliberately no fade: it lags a cursor sweeping down the plot. The *Show study names* switch (`filterShowNames`) sits in the Range chart's own header (`namesToggleHtml()` / `wireNamesToggle()`), not the filter bar, so it exists only where it does anything and is rebuilt with every render. It defaults ON from `WIDE_MIN_PX` (640) up and OFF on a phone, decided once at load. On, it forces every name visible via a `shownames` class on the SVG, left-justified: a column beside the plot when the panel is wide enough (`NAME_COL_MIN_PLOT`), otherwise a name line above each row. Labels are `name · place` (`studyLabel()`, the `place` field on each row).
- **Defaults live in four named places:** `DEFAULT_THEME` (Daylight), `DEFAULT_AXIS`
  (Range), `CONF_META[k].shown` (Low starts unticked) and `filterShowNames` (on from 640px up,
  off on a phone, set once at load). The default view's address
  is the bare URL, so `shareUrl()` returns no hash for it; Linear has its own
  `#linear` alias now. Do not reintroduce "the first entry is the default" — it is why
  reordering the View switch used to change what the tool opened on.
- **A story is background, never data.** It must not restate a dollar figure from the table (an edited row would then contradict its own story), and where public sources disagree (trail mileage, opening years) it says so or leaves the number out. It is always printed with `UI_TEXT.storyNote` so a reader can tell it from a sourced figure. Its links come from search results and were **not opened** when written (the build environment could not reach outside hosts), so click-test them before relying on one.
- **`.srctable tr.storyrow[hidden]{display:none}` is load-bearing,** for the same reason as `.filterbody[hidden]`: `.srctable tr` sets `display:block` (phone) or `table-row` (desktop) and outranks the attribute. The story cell is `display:block` on the phone and `table-cell` (colspan 6) from 640px; it is a whole extra row, not text in the Site cell, because that column is ~150px wide on a desktop.
- **`#range` is the Range view, `#log` is the Log view.** `#range` was briefly pointed at Log during Pass 2, which was wrong: existing links to it meant the two-lane plot.
- **The Log and Range axes start at `LOG_AXIS_TIGHT_MIN` ($15) only while every shown figure is above it, and at `LOG_AXIS_MIN` ($2) otherwise.** `pickLogMin()` decides, once per render, from every figure in the shown rows (low and high bounds, both cohorts, whether or not ranges are displayed). `logPct()` clamps to the edge, so a $15 axis showing the $3 non-MTB rows would draw them at $15 — a silently wrong position. Never hard-code the tight start; the tick sets (`*_TIGHT`) must stay at or above it or their labels stack on the left edge. The chart says when the tight start is in force (`UI_TEXT.axisTight`). Linear is unaffected.
- **The Log axis draws dots, never bars.** A bar's length is its value from a baseline,
  and a log axis has no zero, so a log-scaled bar's length means nothing. Dots claim
  only a position, which is all a log axis can honestly give.
- **Confidence badges use `--tb-ink` / `--tb-ground`,** redefined inside `.tooltip`,
  because the tooltip is dark on the Ledger and a badge drawn from the page's ink
  would be invisible there.
- **The theme-name labels appear at 760px, not 640px.** Four labelled pills plus the
  full "Post Millennium Renaissance" link overflow a 640px screen by 2px and pan the
  page. Below 760px the switch is swatches only, and `aria-label` carries the name.
- **The corner logo is switched by attributes and CSS, not by JavaScript.** The main script runs
  after the header has painted, so a constant in the data block would flash the text link first.
  Keep the old arrow and text inside `.pmr-link`: they are what `data-logo="text"` shows, and it
  must stay identical to the link as it was before the logo (December 2026).
- **The corner logo's phone width is worked out from the buttons beside it.** `100% - 272px` in
  `.pmr-link[data-logo="script"]` is the right-hand group (260px) plus the gap and 2px to spare.
  Add a theme or a button and that number must grow, or the buttons drop to a second row on
  ordinary phones. A new theme also needs its own `--logo-orange`.
- **`.filterbody[hidden]{display:none}` is load-bearing.** `.filterbody` is `display:flex`,
  which outranks the `hidden` attribute; without the explicit rule the folded filter
  controls stay visible.
- **`--head-font` must never be set to `inherit`.** On a custom property that keyword
  means "take the parent's custom property", not "use the body font". Write the stack out.
- **The tabs' ARIA is one piece.** `role=tab` + `aria-selected` + `aria-controls` +
  `role=tabpanel` + roving `tabindex` + the arrow-key handler work together. Removing
  any one leaves a worse widget than having none.

- **Print is its own stylesheet, last in `<style>`, and every rule in it is inside `@media print`.** The traps:
  - Browsers drop backgrounds when printing, and every bar, swatch and badge is one, so `print-color-adjust:exact` on `*` is load-bearing.
  - All four themes print on white. A dark theme printed as designed is a page of ink, and Neon's cyan is under 1.5:1 on white. The side colors are retuned per theme so the two cohorts differ in *lightness* (≥2:1) as well as hue, because on a mono printer they were within 1.05–1.5:1 and indistinguishable.
  - The print rule `.filterbody,.filterbody[hidden]{display:block}` overrides the screen's load-bearing `[hidden]` rule on purpose: the units caveat lives inside the folded filter body and must still print. Do not "fix" it to match the screen.
  - `.srctable` is a **grid on `<tr>`** in print (five cells, note full-width beneath). It needs the real `<thead>`, which is also what makes the header repeat per page. On screen the header being a `<thead>` means `thead` — not `tr:first-child` — is what hides it on a phone.
  - Closed `<details>` print as nothing. `printPrepare()` opens them and `printRestore()` restores the *exact* prior state; the Range SVG is redrawn at `PRINT_RANGE_W` and put back. Safari fires only the `matchMedia("print")` change, so both listeners stay.
  - **Tier switches share one function.** The chips in Filters and the rows in the Sources tab's Confidence-tiers fold both call `toggleTier()`, which flips `filterTiers` and re-syncs every `button[data-tier]`. Do not give either its own handler. Toggling re-renders the whole Sources tab, so `renderSources()` records which top-level folds were open and reopens them; without that the fold shuts under the reader's finger the moment they toggle a tier.
  - **The Print button is a `<button class="share-btn print-btn">`, and `.utilbar` wraps.** At 320px the home link, four swatches and two round buttons are ~33px wider than the bar; wrapping drops the right-hand group to its own row there and nowhere wider. Do not shrink the swatches below 40px to avoid the wrap, and do not remove `flex-wrap`. `window.print()` is wrapped in `try/catch` because a frame whose embedder forbids dialogs (a sandbox without `allow-modals`) does nothing and says nothing.
  - The tap-area `::after` on `.axisbtn` / `.tierbtn` is what lets the buttons be 30px to look at and 40px to touch. `.tierfilter` row-gap is 10px so wrapped rows' tap areas tile rather than overlap. Print hides the `::after`.

## Iframe consequences

- **The PMR home link needs `target="_top"`.** Without it the whole site loads inside
  the embed. This has bitten before.
- **External links:** `target="_blank" rel="noopener noreferrer"`.
- **The Web Share API and the async clipboard are gated on permission policy in a
  cross-origin frame.** The PMR wrapper sets `allow="web-share; clipboard-write"`.
  A Pinkbike embed does not, which is exactly why the share path falls back to
  `navigator.clipboard` and then to `document.execCommand("copy")`. Do not delete the
  old `execCommand` path; it is the only one that survives with no permission policy.
- **A hash on the outer page cannot be read from in here.** Two mechanisms cover it:
  the wrapper appends the hash onto the iframe `src` at load, and posts a `pmr-hash`
  message on later changes. **Always check `e.origin` against `PMR_ORIGINS` before
  acting on any message.** On Pinkbike neither fires and the tool opens on its default
  tab — that is the required behaviour, not a degraded one.
- **The tool tells the wrapper its theme** (`pmr-theme`) so the wrapper can repaint
  its own background and `theme-color`. The wrapper cannot read this origin's
  `localStorage`, so it has to be told.
- **`localStorage` is a preference store only.** The tool must work identically with
  it empty, blocked or full of junk — which it will be in a third-party iframe on
  Safari. Every read and write is wrapped in `try/catch`.

## Before handing anything back

- Opens correctly by double-clicking the local file
- Renders at phone width with **no horizontal page scroll** — check with
  `window.scrollTo(9999,0)` then read `window.scrollX`, on every tab, at 320px and
  360px. `body.scrollWidth` will lie to you. Touch targets ≥ 40px
- Every theme switches cleanly, and the default paints correctly before JS runs
- New palette values clear WCAG AA (4.5:1) against both `--paper` and `--card`
- Home link `target="_top"`; external links `target="_blank" rel="noopener"`
- Favicons stay relative (no leading slash) — this is served from a github.io subpath
- Deep links work directly and through the wrapper
- Data block still ends at `END OF DATA` with no content below it
- File-map header still matches the file's actual sections
- README updated, including any counts quoted in it

## Known open items

**Data** — every row has been checked against a document (December 2026). Not read in full:
Eastern Trail (offline).
Page cites are the numbers printed on the page, not the PDF viewer's count: both Custer Gallatin rows had
the wrong one.

- **Oakridge** is the master's project's own estimate from other studies (Meltzer 2014, Table 4, p.33), tiered `M`.
  It never surveyed riders. $83–$126 is Kaliszewski's Jackson Hole survey, quoted on p.31.
  Checked twice. Table 4 says "per person" without "per night", but Table 3 and p.32 say per night, and at
  the author's three riders a trip the annual totals are too large for a whole-trip rate. $52.24 is the
  mean of five of Table 3's seven rows (Jackson Hole and Whistler left out). A 2012 Linfield College
  survey covered one Oakridge event; only its $1.2 million total was found, no per-person figure.
- **Keene** was read in full from a PDF Jon supplied in chat (December 2026); it is not in the repo and should not
  be. `scholars.unh.edu` answers scripts with a bot challenge; do not try to get round it. $106 and $145 are on
  p.6, the survey on pp.4–5. The cover names two authors (Smith, O'Leary); Bohannon, Levine and Rogers are the
  advisory team (p.3), although the repository record lists all five as authors. There is no visitor-only average.
  The infographic's 89.1% is "Keene residents/day trips" (p.5), so it is not the share of residents; the city's
  November 2023 minutes give 56.8% for residents.
  Moved from Non-local to Local in December 2026, Jon's decision: the report calls "an overwhelming majority" of
  riders local (p.6). Reasoning in the README, "Decisions and why". Do not move it back without a visitor-only figure.
- **Pikes Peak** (March 2015): one row, the $110 day trip, `L`. It links the complete copy on medwheel.org, which Jon supplied. That host
  refuses automated requests, so a script gets a 403; it is not a dead link. The pages were read from the same-named
  file Jon uploaded here and deleted on 17 September 2026, still in the git history:
  `git show a9945c1:Economic-impact-of-bicycling-in-the-Pikes-Peak-Region.pdf` (page images, no text layer; do not
  put it back in the repo). The Trails and Open Space Coalition's copy, linked until December 2026, is a one-sided
  scan with odd pages only. **Before calling a source unavailable, check the history for deleted files.**
  - $250 (overnight) and $3 (resident) moved to `EXCLUSIONS` in December 2026, Jon's decision. Do not add them
    back. $250 is $179 a night in Colorado in 2000 dollars, converted (p.18); the 2000 study (CDOT, "Bicycling and
    Walking in Colorado", technical report, read only through a search engine) says the $179 is overnight visitors
    at one resort town. $3 is $1 a use for a $540 bike kept ten years, plus $2 for a tune-up, accessories and
    clothing over 100 uses a year (p.18).
  - $110 is local bicycle tour companies' prices, $95 a tour plus $15 (p.18). Business prices, all cycling, so `L`.
    Table 5.1 prints $2,646,000 for the line, but 22,400 × $110 is $2,464,000, and only that makes the table's
    own total. A typo in the report; the rate stands.
- **Duluth** day and overnight gear, repair, ticket, retail and gas amounts stand in an exact 1:2 ratio
  (Figure 9, p.16), so both rows are `L`.
- **Bentonville** contradicts itself: $194 "during a two-day stay", but its $25.0 million total over 65,000
  visitors is about $385 each, twice that.
  The row shows $194/visit as printed.
- **Links that refuse scripts** (they may open fine in a browser): WVU, the Duluth repository, medwheel.org
  and Keene. WVU was read from American Trails' copy and Duluth from IMBA's.
- **Eastern Trail is unconfirmed, tiered `L`.** The 2018 Eastern Trail Alliance report the
  Green Paper cites is offline (the Alliance rebuilt its site). $242.35 is $194.00 restated
  from 2018 to 2024 dollars, to the cent, but the Green Paper's annual total multiplies
  $242.35 by visits and by the inflation factor again, so which figure the report printed
  cannot be told without it. The $118/day once noted here comes from a later (2021) Camoin
  study, as reported by Mainebiz in 2022. The Alliance's old page has a Wayback snapshot:
  `web.archive.org/web/20260317002308/https://www.easterntrail.org/the-economic-impact-of-the-eastern-trail/`
  (not opened: the build environment cannot reach web.archive.org).
- **CAMBA is resolved.** The old $245.40/day, read through the TPL Green Paper, is the
  report's $200 restated from 2019 to 2024 dollars, and the Green Paper's $1,017.18 per
  visit is the report's $829 the same way. The row comes from Hadley & Trechter 2020,
  Table 1-3, p.16: $200/day, a **mean** (the column is "Ave/Day"), *expected* spending by
  non-local visitors, which the authors derived as average trip spending ÷ (nights + 1)
  (footnote 11). Tiered `V`. The table's own counts disagree (header n = 152, some lines
  220; the appendix adds to $872, not $829), and the row's note says so.
- **Helena comes from the revised edition** (Report 2018-02), whose Table 12 splits riders
  from walkers. The first edition (2018-01) circulates too and has no such table.
- **GMUG resident figures are category sums** (Tables 6A–6D), marked `calc:"lo"`. In the
  Crested Butte visitor table the Camping line repeats the Fast food line exactly; the
  report's $493.77 total includes it.
- **Nelson–Tasman (BERL 2018)** is in `FOREIGN_SITES`, tiered `L`, held out of the charts. Its NZ$150/day is an
  unsourced analyst assumption, stated three times and never cited; it is per
  *visitor*, where the visitor count adds a non-riding partner for every other rider;
  and the report's "retained expenditure" is that same assumption applied to locals
  travelling *out* of the region, so it is not a resident-spending figure and `lo` is
  null. If more foreign studies are added, this is the row to model them on.
- **No `archiveUrl` is filled.** Every link is a live publisher URL carrying rot
  risk. `archiveUrl` / `origArchiveUrl` are wired and take precedence once populated.
  Wayback already holds many of these documents, but not the CAMBA report: save that one.
- **Every row has a link.** Central Ohio's is a Headwaters Economics copy; MORPC's own was not found.

**Build**

- **Stories hide with their rows.** The Sources table obeys the filters, so with the defaults (MTB studies only, Low off) the stories for every non-MTB row and every Low row — Bentonville, Keene, James River, Eastern Trail, both Duluth rows and Pikes Peak — are not reachable until the filters are widened. Considered and left as is: it matches every other table on the tab, and the "Showing N of 20" line says rows are hidden.
- **No headline stat.** "8 of 15 MTB entries report no resident spending figure" (a ninth, Keene, has only a blend) is the
  strongest finding in the dataset and is currently only visible by scrolling past "not
  reported" eight times. Do not word it "never surveyed locals": several of those studies
  did, and printed no comparable figure.
- **Accessibility.** The tabs are now a proper ARIA tab set (`aria-selected`,
  `role="tabpanel"`, roving `tabindex`, arrow/Home/End keys). What is still missing is
  keyboard access to the chart marks themselves — bars and dots open their tooltip on
  hover or tap only. The Sources tab carries every note, so no content is lost, but the
  chart is mouse- and touch-only.
- **Cross-unit comparison tension.** On By Site, $138.49/day and $146.01/trip render
  as near-identical bars on a shared linear axis (and as near-identical dots on the log
  one). Grouping the rows by unit would remove the invitation; not done. The filter-bar note warns against
  the comparison the geometry invites. Considered and accepted; an open design
  question, not a bug.

## License and notice (do not remove)

This repo is all rights reserved (`LICENSE`; Jon switched from PolyForm Noncommercial in December 2026). The notice, word for word: "© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered." Every edit and rebuild must keep: that line at the top of `LICENSE`; the © comment right after the doctype of each HTML page; and the visible `.pmr-license` footer on each page. Do not remove, reword or hide them, and do not bring PolyForm back: it is named only in the note about earlier copies. New pages get the same footer. Third-party material keeps its own license: never relicense it, and keep its notices. Jon holds the copyright and decides any license change.
