# Trail Visitor Spending Ledger

What non-local and local mountain bikers actually spend at trail systems — compiled
from published economic-impact studies, shown exactly as each source reported it.

**On PMR (canonical):** https://www.postmillenniumrenaissance.com/studies/
**Served from:** https://postmillennium-mtb.github.io/studies/

The PMR address is the one to share. github.io is the origin this file is served
from; the PMR page is what `<link rel="canonical">`, `og:url` and the tool's own
Share button all point at.

## What this tool does

Puts 20 site-level spending figures from 17 published studies side by side, without
smoothing over the three things that make them hard to compare:

1. **They measure different units.** Some report per day, some per night, some per
   trip, some per whole visit. Nothing here is converted to a common unit.
2. **They vary enormously in rigor.** Some are direct rider surveys. Some are
   benchmarks borrowed wholesale from unrelated studies. Every row carries a
   confidence tier.
3. **Most report no resident figure.** 8 of the 15 MTB-specific entries have no
   resident spending figure, and a ninth (Keene) has only a blend of mostly locals and
   some visitors. That is not the same as never asking: some of those
   studies surveyed locals and printed no comparable number for them (Chattanooga
   reports spending for visitors only; Duluth and Manti-La Sal give residents'
   spending as yearly totals).

## Interface

| Control | Effect |
|---|---|
| **Filters** (button) | Folds the controls below away. Shut by default on a phone, open from 640px up. The line under it always states what is filtered: *Showing 12 of 20 · MTB only · tiers V, M* |
| **MTB studies only** | Hides the 5 general-cycling / paved-trail comparison entries |
| **Show ranges** | Draws the high bound where a source gave a range instead of one number |
| **Show study names** (Range view only) | A switch at the top of the Range chart (not in Filters). On by default from 640px wide up, off on a phone; off, a Range row shows only its unit until you point at it. On, every study is labelled at once, left-justified, as name · place (e.g. *Coldwater Bike Trail · Anniston, Alabama*): in a column beside the plot on a wide screen, on its own line above the dots on a phone |
| **Confidence** chips | Show or hide each tier. **Low starts unticked**, so the tool opens showing Verified and Medium only; tick it to bring the Low rows back |
| **View: Linear / Log / Range** (By Site) | **The tool opens on Range.**  **Linear** draws bars from $0 to $500. **Log** draws the same rows as dots on a log axis with gridlines (up to $800; it starts at **$15** while every figure shown is above that, and drops to $2 as soon as a lower one is shown, so a $3 dot is never drawn at $20 — the line above the chart says which); it is never drawn as bars, because a log axis has no zero. **Range** is the original Range plot: every figure from every study on one log axis, non-local above local, each reported range drawn as a dot, a line and a dot. Every dot always shows its unit; point at a row to see the study name (on a phone, tap a dot for the tooltip), or tick **Show study names** |
| **By Site** tab | Paired non-local / local marks, one row per site, one shared dollar axis |
| **Sources** tab | Why units aren't normalized (folded shut by default; it prints open), tier definitions (also folded; each of the three tiers is a switch that shows or hides its studies, the same switch as the chips in Filters), the citation table (each note folds behind *Show note*; *Show all notes* opens them), then two folded sections: studies held out for currency, and deliberate exclusions. Every study also has **The story** chevron: a short piece of background on the *place* (Anniston gets three paragraphs, so does Bentonville). It is background written from public sources, not a sourced figure, and is labeled as such |
| **Theme switch** (top right) | Four palettes: **Daylight** (cool white, orange/blue — the most colorblind-safe; the default), **Ledger** (cream), **Neon** (1990s blacklight) and **Dusk** (warm dark, low glare). Swatches only on a phone, names from 760px up. A theme you click is remembered per browser; until you click one, the tool opens on Daylight. It works fine if that storage is blocked |
| **Share** (top right) | Copies or hands off the **PMR** URL, with the tab you are on appended |
| **Print** (top right, printer icon) | Opens the browser's print dialog, which is also *Save as PDF*. Separate from Share. Notes are opened and the Range chart is resized for the page automatically; see *Printing and PDF* below. On a 320px phone the top bar wraps to two rows to fit it |
| **PMR logo** (top left) | Back to the site. `target="_top"`, so it escapes the embed. It can be switched back to the old text link; see *Switching the corner logo* below |

Hover or tap any bar or dot for the full citation and caveat.

The source table carries both cohorts as their own columns — **Out-of-town
visitors** and **Local residents** — with the same swatch, unit badge and
"not reported" wording the charts use, so nothing about which figure is whose
depends on having read the chart first. On a phone each study stacks into a
labelled card instead of a six-column table, which reads better and is also the
only layout that doesn't pan the page sideways (see `CLAUDE.md`).

### Switching the corner logo

In `index.html`, search for **CORNER LOGO SETTING**. The line just below that note has two
words you can change:

| Word | Choices |
|---|---|
| `data-logo` | `"script"` shows the script PMR logo. `"text"` brings back the old text link (*← Post Millennium Renaissance*, or *← PMR* on a phone), exactly as it was |
| `data-logo-color` | `"orange"`, or `"slate"` for each theme's quiet grey. It has no effect on the text link |

Change the word between the quotes and commit. Nothing else has to change.

The orange is close to the color used for out-of-town visitors in Daylight and Ledger.
Slate avoids that, and is quieter.

### Printing and PDF

File → Print (or *Save as PDF*) from the open tab. The print layout is its own stylesheet and changes nothing on screen.

- **What prints:** the tab you are on. The filter line (*Showing 12 of 20 · MTB only · tiers V, M*), the legend and the units caveat all print, so a page says what it is filtered to. The buttons, tabs, theme switch and Share do not.
- **Sources tab:** every note is opened for the print and closed again afterwards. Each source's web address is printed under its citation, since a link does nothing on paper. The table header repeats on each page, and each note runs full-width under its row.
- **Colors:** all four themes print on white paper and keep their own title face and hue family, with colors re-tuned for ink. The two cohorts also differ in *lightness* (2.1:1 or more in every theme), so Local and Non-local stay distinct on a black-and-white printer. Every print color is at least 4.5:1 on white.
- **Range view:** redrawn at page width while printing so its labels print at about 8.5pt rather than 7pt.
  - The zebra rows have a thin, slightly darker grey line on their top and bottom edges.
  - **Show study names** on: on paper the labels print in their own left-justified column, with the plot to its right (there is no hover on paper). Off, a row prints only its unit, as before. On screen it is the same left-justified labels (column when wide, line above each row when narrow).
- **Boxes and trimming:** the filter line (*Showing 12 of 20 · …*) and the legend are each outlined. On paper the View switch is left off, the units caveat is a two-line version, and the Range view drops its "point at a row…" explanation (it keeps the sentence saying where the scale starts). The Range plot carries a heading, *Reported visitor spending, by study*, with the lanes *Out-of-town visitors* and *Local residents*.
- **One page:** the Range view tightens its row height when many studies are shown (MTB-only off, Low on), down to a floor of 17px, so even the fullest chart prints on one Letter page. The constants are `PRINT_RANGE_MAX_H` and `PRINT_ROW_H_MIN`.
- **Footer:** prints the full address, `www.postmillenniumrenaissance.com/studies/`. The address in the bottom-left corner of some prints (for example `postmillennium-mtb.github.io/studies/`) is the *browser's* own footer, not the page's; turn **Headers and footers** off in the print dialog to remove it.
- **In the print dialog:** turn **Headers and footers** off (the page prints its own page numbers in Chrome and Edge 131+) and leave **Background graphics** on or off as you like — the tool forces its own bars and badges to print either way. Portrait works for every view; landscape also works, it just leaves more white.

### Deep links

Every tab has its own address, and the Share button builds it for you:

| Link | Opens on |
|---|---|
| `…/studies/` | By Site, Range view (the default) |
| `…/studies/#range` | The same Range view (this was its own tab; old links still land on the same plot) |
| `…/studies/#log` | By Site, Log view |
| `…/studies/#linear` | By Site, Linear view (the bars) |
| `…/studies/#sources` | Sources |

These work through the PMR wrapper page, which forwards the hash into the frame
on load and posts later changes across. In a Pinkbike embed there is no such
bridge and the tool simply opens on its default tab.

## Reading the bars

A solid bar is a single reported figure. Where a source gave a **range**, the bar is
solid out to the low bound and hatched from there to the high bound — so GMUG's
$263.41–$493.77 reads as a range, not as "$493.77".

Bar length is comparable **within** a unit, not across units. Coldwater's $138.49/day
and Custer Gallatin's $146.01/trip render as near-identical bars and are not the same
claim. The unit badge on every value is load-bearing; read it.

## Data source and confidence

Every row carries a `conf` tier. This is an honesty mechanism, not cosmetic metadata.
The badge is a letter, a word and a fill — **V** solid, **M** tinted, **L** a dashed
outline — and deliberately **no color**: the tiers used to be green, amber and red, and
the green was the Local bar's green.

| Tier | Meaning | Count |
|---|---|---|
| **V** — Verified | A primary study's own direct rider survey | 10 |
| **M** — Medium | A blended/synthesis figure across trails, or reached only through a secondary compilation whose original study wasn't independently reviewed | 3 |
| **L** — Low | Borrowed from an unrelated benchmark, a heavy generalizing assumption, a proxy not specific to mountain biking, or a figure that could not be traced back to the source cited beside it | 7 |

**Verified** describes how the number was obtained (the study asked riders itself). It
does not mean the row has been re-read against its source; *Known open items* lists
the rows not fully checked.

### Why each study sits in its tier

The tier answers one question: how did the study get its number? A weak survey is still
a survey, so some **Verified** rows have real limits, listed beside them.

**Verified — the study asked riders itself (10 rows)**

| Row | Why it is Verified | What to know before using it |
|---|---|---|
| Coldwater Mountain, AL | Boozer & Self 2012 asked riders directly, in an online survey (pp.34–35) | Respondents chose to take part. The authors thought the result too high and used lower figures in their own projection |
| Custer Gallatin – Bozeman/Big Sky, MT | Maples & Bradley 2018, a 2018 online survey of riders, visitors and residents averaged separately (pp.6–7, 13) | Excludes new-bike purchases |
| Custer Gallatin – Other Areas, MT/SD | Same survey (pp.7, 14) | One average stands in for four areas. Visitor lines rest on 11 to 25 responses, and one area had none |
| Chattanooga, TN | Bailey & Chandler 2022 surveyed riders at five trailheads and online (p.7) | A whole-trip total, not a daily rate. Visitors only |
| Kingdom Trails, VT | Camoin Associates 2016, 1,036 survey responses from this network's users (p.9) | Mostly online, through the trail association's mailing list. Day and multi-day visits, not a low and a high |
| Chequamegon / CAMBA, WI | Hadley & Trechter 2020 stopped riders at twelve trailheads (Table 1-3, p.16) | Spending riders *expected*, not receipts. The report's own counts disagree |
| Helena, MT | Sage & Nickerson 2018 stopped trail users and reported riders separately from walkers (Table 12, p.16) | Two visitor groups, in-state and out-of-state, not a low and a high |
| GMUG National Forests, CO | Maples & Bradley 2018, a 2018 online survey of riders (pp.5–7, 12–14) | The range runs across four areas. Resident figures are category averages added up here, because the report prints no total |
| Manti-La Sal, UT | Maples, Rehm & Bradley 2022, a 2021 online survey of riders (Table 3, p.9) | Extreme values removed and retail capped by the authors. Visitors only |
| Central Ohio, OH | Lindsey et al. 2015 asked trail users directly (p.14) | **Not mountain biking**: paved trails, all users. Verified describes the method only |

**Medium — a blend, or not a clean survey of that trail's riders (3 rows)**

| Row | Why it is not Verified | Why it is not Low |
|---|---|---|
| Oakridge, OR | Meltzer 2014 never surveyed riders there. The range is the author's estimate from other studies (pp.32–33) | It combines published studies with the working shown, and three of the five it averages are mountain bike figures. The high end is the weak part: a national-forest average for every activity |
| West Virginia synthesis | Eades & Arbogast 2019 give a rounded rule of thumb, drawn from other places' studies and their own event surveys (pp.9–10) | The inputs are mostly mountain bike studies, and the authors list them |
| Tucker County, WV | The same paper's surveys were taken at races and festivals, in more than one county, and it does not say how Tucker's were separated (Tables 9–10, p.10) | The authors did ask riders themselves |

**Low — borrowed, assumed, or not traceable (7 rows)**

| Row | Why it is Low | What would move it up |
|---|---|---|
| Duluth day visit, MN | Savolt 2017, an undergraduate capstone. Several spending lines are in an exact one-to-two ratio between day and overnight visitors, which looks like one average split in two (Figure 9, p.16). The per-trip rate is calculated here | The survey's raw responses |
| Duluth overnight, MN | Same study and same split. The nightly rate is calculated here from a yearly total | The survey's raw responses |
| Keene, NH | It did survey riders, but the figure averages residents and visitors together (p.6), from 97 people who chose to respond. It sits under Local because most riders are local. The higher figure includes mountain bike equipment | Separate averages for residents and visitors. The report prints neither, so it would take the raw survey responses |
| Eastern Trail, ME | The original 2018 report is offline. The figure was read in a later compilation and is probably restated in 2024 dollars. Paved trail, all users | The 2018 report itself |
| Pikes Peak day trip, CO | Tour companies' prices, not riders' spending: a typical guided tour plus extras (p.18). All cycling, not mountain biking | A survey of day visitors |
| James River, VA | Shivy & Suen 2017 borrowed a Virginia State Parks average (p.4). Not this park's visitors, and not mountain bikers | A survey of the park's own riders |
| Bentonville, AR | The report applies the average spending of *all* Arkansas tourists to an estimated count of cyclists (pp.14–15), and its total does not match its own rate | A survey of visiting cyclists |

Nelson–Tasman, NZ (Sources tab only, not in the counts) is also **Low**: its daily rate is
an analyst's assumption with no source given.

Rows marked `calc` carry arithmetic performed on a figure the source printed (for
example, dividing an annual total by trips per year). The row's note writes out the
arithmetic and says why it was done: to put the figure on the same footing as the rows
beside it, because the source printed no figure in that unit. Where a source printed no rate and none could be derived from its own
numbers, the field is left empty rather than estimated. The flag can sit on one column
only: GMUG's visitor figures are printed by the report and its resident figures are
category sums.

## Known open items

- **Compilations restate dollars.** The TPL Green Paper converts every value to 2024
  dollars. Kingdom Trails, Helena, GMUG and Manti-La Sal had been read through it and
  were re-read from the original reports in December 2026. Kingdom Trails' old
  $176–$190 matched the report's figures for a ski trail. Anything quoted from this
  tool before then for those four rows needs updating.
- **Eastern Trail is unconfirmed.** Its source report is no longer online. $242.35
  converts back to exactly $194.00 in 2018 dollars, so it is probably stated in 2024
  dollars. Tiered **Low**. A later study of the same trail was reported at $118/day.
- **Oakridge was wrong until December 2026.** The row showed $83–$126 a night as a
  survey of Oakridge visitors. It is a Jackson Hole, Wyoming survey of all trail users
  that the university project behind the row summarizes. The row now carries that
  project's own estimate,
  $47.84–$63.07, tiered **Medium**. Anything quoted from this tool for Oakridge needs
  updating.
- **Other rows changed in the same check.** Tucker County gained its $20 local figure.
  Central Ohio's $3–$22 is now $3 (the $22 was a meals-only average among buyers).
  Both Duluth rows are **Low**: parts of the day and overnight totals look split between
  the groups, not measured. Both Pikes Peak rows are **Low** (a desk estimate) and dated
  2015. Bentonville shows $194 a visit instead of $97 a day, because the report's own
  total does not fit its "two-day stay". Keene's $145 includes mountain bike
  equipment and its $106 does not; they are not a low and a high.
- **Second check, December 2026.** Oakridge holds: every figure matches the source page,
  and the author's annual totals only work if the rate is per person per *night*, as shown.
  No later survey of Oakridge riders' spending turned up. Both Custer Gallatin rows cited
  the wrong page for the visitor figure (now pp.6–7 and p.7; no dollar amount changed).
  Keene moved from 2023 to 2024, its publication date.
- **Keene's report has now been read in full.** Both amounts and the unit are right. The page
  cite was wrong (p.6, not pp.6–7), and so were the authors: Smith and O'Leary wrote it, and
  the other three people credited before were advisers. It also moved from Non-local to
  Local; see *Decisions and why*.
- **Not fully checked:** Eastern Trail (above). The West Virginia and Duluth reports were
  read from copies hosted by American Trails and IMBA.
- **Chequamegon / CAMBA.** The row comes from Hadley & Trechter 2020 (Table 1-3, p.16):
  **$200/day**, a mean, *expected* spending by non-local visitors, which the report's
  authors derived by dividing average trip spending by days in the area (nights plus
  one). The $245.40/day once read through the TPL Green Paper was that $200 in 2024
  dollars. The report's own counts disagree (n = 152 in the table header, up to 220 in
  some lines; its appendix adds to $872 a trip, not $829).
- **`yr` is publication year.** Four rows previously carried a different year than the
  citation beside them and were corrected to the cited year (WVU ×2 → 2019,
  Manti-La Sal → 2022, Bentonville → 2023). If any of those were deliberately recording
  a *survey* year, the fix is a separate `surveyYr` field, not a change to `yr`. Both
  Pikes Peak rows later moved from 2014 to 2015, the date on the report, and Keene from
  2023 to 2024.

## Decisions and why

Judgment calls that changed what the table shows: the question, the evidence, what was
chosen and what it costs. Both were made in December 2026.

### Keene: Local, not Non-local

- **Question.** The report prints one average for everyone who rides at Keene. The table
  has a Local column and a Non-local column. Which one?
- **Evidence.** The report says "an overwhelming majority of Keene riders are local to the
  area" (p.6). Its survey counts 89.1% as "Keene residents/day trips" and 83.3% as spending
  nothing on lodging (p.5). It prints no average for residents alone or visitors alone.
- **Options.** Leave it under Non-local with a warning; move it to Local; or drop the row.
- **Decision.** Move it to Local. A mostly local average under Non-local reads as visitor
  spending, and a warning in a note does not undo that. Dropping it would lose a real rider
  survey. Central Ohio, also a mix, was already under Local for the same reason.
- **The rule from here on.** A figure that averages locals and visitors goes in the column the
  source says most of its users belong to, and its note says it is a blend.
- **What it costs.** Keene has no visitor figure now. The Local figure still contains some
  visitors, so residents alone probably spend less. The tier stays **Low**.
- **Known exception.** Eastern Trail also averages all trail users and stays under Non-local.
  The compilation it was read from does not say how many are local, and the original report
  is offline, so there is no evidence to move it on.

**Keene's $145 includes mountain bike equipment. Its $106 does not.** The $106 is lodging,
travel and food; the $145 adds spending on equipment (p.6). They are two definitions of
spending, not a low and a high estimate, even though the chart draws them as a range. Both
are kept because the report prints both. For what a typical visit brings in, use $106: the
report does not say what counts as equipment, and gear can last many visits.

### Pikes Peak: two of three figures left out

- **Question.** The report gives $250 for an overnight visitor, $110 for a day visitor and $3
  for a resident. Does each one measure spending on a visit there?
- **Evidence.** The copy linked before held only the odd-numbered pages. A complete one, hosted
  by Medicine Wheel Trail Advocates, has the basis for all three on p.18. The $250 is a Colorado
  figure from 2000 ($179 a night) converted to 2014 dollars. The $3 is the cost of owning a bike
  spread over the days it is ridden. The $110 is what local tour companies charge, plus extras.
- **Options.** Keep all three at Low; or keep only what was measured locally.
- **Decision.** Keep the $110, tiered **Low**. Move the $250 and the $3 to *Excluded*, with the
  reason. Even at Low, a figure on the chart gets read off and used.
- **What it costs.** There is no overnight figure for Colorado Springs, the closest regional
  comparison market. The table went from 21 rows to 20.

Anything quoted from this tool for Keene as visitor spending, or for the Pikes Peak $250 or $3,
needs updating.

## Held out of the charts — other currencies

Studies reported in a currency other than USD are read, tiered and listed in the
Sources tab, but **not plotted**. The chart shares one dollar axis, and a figure
in another currency drawn on it reads as directly comparable when it isn't.

Currently one: **Nelson–Tasman, NZ** (BERL 2018 for Nelson City Council).
NZ$150/day non-local, no resident figure, tiered **Low**. That tier is the whole
story — the NZ$150 is an analyst assumption stated three times in the report and
never sourced, it is per *visitor* where the visitor count adds a non-riding
partner for every other rider, and the "retained expenditure" that looks like a
local figure is the same assumption applied to residents travelling *out* of the
region. It is a good worked example of what a headline "$17.1 million economic
impact" is actually built on.

A normalized-currency view is the plan once there are a few more. It needs an
exchange-rate table, and a rate is only honest if the screen says which one and
as of when — year-of-study and present-day rates answer different questions.

## Excluded on purpose

Named in the Sources tab, with reasons: Marquette MI (qualitative, no spending survey),
Iowa 2025 (commuting focus, no isolated out-of-state MTB figure), Tasmania (relative
figure only, in AUD), the TPL Green Paper's own Coldwater appendix entry (could not
be traced into the underlying Boozer et al. 2012 text), and two Pikes Peak figures ($250
overnight, borrowed from a 2000 Colorado study; $3 resident, a cost of bike ownership). A gap beats a guess.

## What this tool does not do

- **It does not tell you what a rider will spend at your trail.** These are 20 figures
  from other places, in other years, measured different ways.
- **It does not adjust for inflation.** Each figure is in its own study's dollars,
  2012–2023. Eastern Trail is the one row that could not be confirmed as such.
- **It does not normalize units**, and resists doing so. Forcing everything to "per day"
  would require inventing an average trip length for studies that never reported one.
- **It is not a substitute for a local survey.** Its best use is bounding a projection
  and showing a council how wide the published range actually is.

## Relationship to the Trail Investment ROI Calculator

The [ROI Calculator](https://postmillenniumrenaissance.com/roi/) takes a per-visitor
spending assumption as an input. This tool is the evidence base behind that number.
For reference, the median of the MTB-specific *per-day* non-local figures here is
**$140.88** (n=6, range $72.28–$200, taking the low end where a study gives a range).
Two of the six are weak inputs: the West Virginia synthesis is built partly from
studies already in this table, and the Tucker County figure is race-day spending.
Without them the median is about **$127** (n=4).

## Files in this repository

```
index.html              the tool — single file, zero dependencies, opens by double-click
README.md               this file
CLAUDE.md               conventions and traps for anyone (or anything) editing index.html
LICENSE                 All rights reserved; keep its first line
favicon.ico             \
favicon-32x32.png        }  referenced relatively; served from a github.io subpath
apple-touch-icon.png    /
```

## Working with Claude on this file

Read `CLAUDE.md` first — it has the conventions, the one-line edit paths, and the
list of comments in `index.html` that are recorded traps rather than decoration.

To add sites: paste the current `index.html` into a new chat along with your candidate
studies, and ask for entries following the same sourcing discipline as the existing
rows — one line per site in the `SITES` array, a page number in `src`, an honest `conf`
tier, and a `note` naming the caveat. A gap is better than a guess; if a figure can't
be traced to a page, it doesn't go in, or it goes in tiered **L** and flagged.

The file's own header comment is a file map. Read it before editing.

## License and attribution

Compiled by Jon Lontai for Post Millennium Renaissance.
Underlying figures belong to their cited authors and publishers.

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Earlier copies: versions of this repository published before this notice were offered under the PolyForm Noncommercial License 1.0.0. Copies already obtained under that license keep the rights it gave them. See [LICENSE](LICENSE).

Facts, figures and quotations taken from third-party studies and sources remain the property of their authors. This notice covers only this project's own code, selection and arrangement of material, and original text. Third-party components keep their own licenses.

## Contact and corrections

Corrections are welcome and wanted. Open an issue on this repository.
