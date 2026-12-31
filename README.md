# FileSure — Tarangini Packaging Filing Story

A single-page app that turns a fictional Indian private limited company's raw filing history into a story a business owner understands in one minute.

**Live page:** https://marvel26-cool.github.io/filesure-company-story/  
**Built for:** CAs, lawyers and business owners evaluating a company's record  
**Stack:** Plain HTML + CSS + JavaScript, Chart.js via CDN, no build step

---

## What it does

- **Year-by-year timeline** — every filing: accounts, annual returns, director changes, loans, share allotments. Each year has its own block with revenue, profit, filing date, and events.
- **Revenue and profit chart** — dual-axis line chart, all values normalized to ₹ lakh. Missing years leave gaps in the line (no interpolation).
- **Data problem detection** — 9 problems found in the source filings, each explained in an accordion: *what we found*, *how we handled it*, *what you should know*.
- **One-click JSON download** — the original filings file, exactly as filed.
- **Works on phone and laptop** — tested at 375px and 1440px, mobile-first CSS, no horizontal overflow.
- **Handles bad input** — missing file, malformed JSON, empty array, and unknown fields all render a friendly empty state instead of a crash.

---

## The company

**Tarangini Packaging Private Limited** — incorporated July 2016, ₹1 lakh initial capital, two directors, nine years of filings. Every figure is made up.

The dataset deliberately contains the kind of problems real MCA filings have: mixed currency units, duplicate rows, missing years, revised accounts, late submissions, and an impossible loan chronology.

---

## The 9 problems found (and handled)

| # | Problem | How it's handled |
|---|---|---|
| 1 | **Duplicate filing ID S1081** — same figures, two date formats (`29/10/2019` vs `2019-10-29`) | Deduplicated by ID; one copy retained |
| 2 | **Mixed date formats** — `DD/MM/YYYY` and `YYYY-MM-DD` | Parsed to ISO for sorting, displayed as `DD MMM YYYY` |
| 3 | **Mixed currency units** — rupees, lakhs, crores | Normalized to ₹ lakh for the chart; original unit shown on each card |
| 4 | **Missing FY 2020-21 accounts** | Shown as a gap in the chart, "No accounts filed" card in timeline |
| 5 | **Late filing FY 2019-20** — filed 12 Jan 2021, ~73 days past the 31 Oct deadline | "Late filing" badge in timeline |
| 6 | **Revised accounts FY 2021-22** — S1166 original (rev 402.9 / profit 31.5), S1171 revised (rev 412.9 / profit 29.8) | Revised figures used; original preserved in problems section |
| 7 | **Loan repaid before registered** — S1190 (30 Jun 2019) dated before S1102 (20 Jan 2020), same lender, same ₹1.2 Cr | Both events shown at filed dates; inconsistency flagged |
| 8 | **Suspicious FY 2023-24 revenue** — ₹8.91 L vs ₹638 L the year before (98.6% drop, likely a unit error — should be ₹891 L) | Shown as filed, marked red in chart and timeline; verify against original |
| 9 | **Missing annual returns** — present for only 3 of 8 filed years | Noted in problems section; not flagged per-year to avoid noise |

---

## Architecture decisions

**Plain HTML + CSS + JavaScript — no build step.**
One file (`index.html`) contains everything. No bundler, no framework, no node_modules. Anyone can read the source. Works on GitHub Pages with zero config. Trade-off: less reusable code, but the entire page is auditable in one file.

**Chart.js via CDN.**
Handles dual-axis, `spanGaps: false` for missing years, tooltips, responsive sizing. A CDN dependency is a deployment risk — a fallback message renders if the library fails to load.

**Editorial financial report style, not a dashboard.**
Warm paper `#faf8f5`, ink `#1a1a1a`, serif display (Newsreader), system sans for body. Reasoning: CAs and lawyers read financial reports all day. A dashboard look feels generic. A report look — thin rules, generous whitespace, no drop shadows — signals "serious document."

**Dual-axis chart (revenue left, profit right).**
Revenue spans ₹18.4 L → ₹1,124.6 L; profit spans −₹22.6 L → ₹102.3 L. Profit is 5–10% of revenue. On one shared axis, the profit line sits flat at zero and the losses in FY 2016-17 and 2019-20 become invisible. The interesting story is profit's direction, not its magnitude. The trade-off: vertical distance between the two lines isn't a meaningful comparison of absolute values — axis labels and tooltips make that clear.

**Single data pipeline.**
`filings.json` → parse & normalize (dates to ISO, currency to lakhs) → detect problems → render three views (chart, timeline, problems). If the fetch or parse fails, an empty-state panel replaces the page instead of showing broken data.

---

## AI usage

This project was built with AI, as the brief expected. Five conversations were exported as Markdown into [`ai-chats/`](ai-chats/). Each one shows a real steering moment — the AI's first answer was wrong or incomplete, and the follow-up corrected it.

| Chat | Topic | The steering moment |
|---|---|---|
| [`01-data-analysis.md`](ai-chats/01-data-analysis.md) | Find problems in the JSON | AI flagged FY 2024-25 as suspicious (it's recovery from FY 2023-24's unit error). Corrected to un-flag recovery years. |
| [`02-ui-design.md`](ai-chats/02-ui-design.md) | Design the page | AI inserted 6 unrelated image links (a forex article, a grill bar franchise) and conflicted on "accordion vs. no hidden story." Removed images, resolved the conflict. |
| [`03-build-code.md`](ai-chats/03-build-code.md) | Write the processing code | AI's `getValue()` fallbacks didn't include `form`, `financial_year`, `filed`, `note` — silently returning empty results for all accounts problems. Also flagged 6 of 8 years as suspicious while missing the actual anomaly. Fixed both. |
| [`04-edge-cases.md`](ai-chats/04-edge-cases.md) | Handle empty / wrong / long input | AI used Canvas API instead of Chart.js (my project uses Chart.js), got the `thousands` multiplier off by 10×, and used `date` / `director` field names that don't exist in my JSON. Fixed all three. |
| [`05-final-review.md`](ai-chats/05-final-review.md) | Honest code review | AI found 7 bugs. Accepted 5, pushed back on 2 wrong critiques (dual-axis is misleading — wrong for this data shape; fixed year range is a bug — it's a design choice). AI conceded both. Then shipped as-is because the 5 patches don't affect the deployed data. |

Share links for each chat are in the submission form (one per line, max 10).

---

## Files
