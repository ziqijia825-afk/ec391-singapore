# Prompt record

The prompts that shaped the work in this repository, given to Claude Code from November 12 to November 30, 2026, rewritten in full. Our original prompts were short commands typed in Chinese that relied on the AI already knowing the project. After reviewing what those short prompts produced (see [prompt_log.md](prompt_log.md), Parts 2 to 4), we rewrote each one in the ten-part structure below, so that it states the role, the context to read, the objective, the steps, the data, the constraints, the checks, the critical review it must give, the deliverables and the test for being done. The rewritten prompt is what a member should paste to rerun a step. Under each heading, the line "Typed" gives our original wording, translated, for comparison. Steps follow the order of the session.

```text
ROLE                 Who the AI is and what it is good at
CONTEXT (read first) The files, lectures and readings it must read before acting
OBJECTIVE            What the step is for, and which grading criterion it serves
STEPS                Numbered actions, in order
DATA AND SOURCES     Approved sources, years, peers, where every number comes from
CONSTRAINTS          What it must and must not do
VERIFICATION         The checks it must run and report
CRITICAL REVIEW      Limits, alternative readings, uncertainty it must state
DELIVERABLES         Files and format
DONE WHEN            The test that the step is finished
```

Most steps ended with the same commit prompt, given once here.

```text
ROLE
  You are the team's release manager.

OBJECTIVE
  Save and publish a reviewed change so it is traceable in the history.

STEPS
  1. Rebuild the site with site/build.py.
  2. List the changed files and show the diff summary.
  3. Write a commit message that says what changed and why.
  4. Commit and push to main, then wait for the Pages workflow.

CONSTRAINTS
  - Must not: commit raw files over 50 MB, local paths or personal data.
  - Must not: commit before a team member says so.

VERIFICATION (report each result)
  - Workflow result and the live page showing the change.

DONE WHEN
  - The live site shows the change and the workflow passed.
```

## 1. Set up the repository and publish the site

*2026-11-12, prompts 1 to 3.* Typed: "[Attached the project folder `ec391-singapore.zip`.]" / "Put it in place and push it." / "Turn on GitHub Pages and publish."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The attached ec391-singapore.zip: README, CLAUDE.md, a World Bank fetch script,
    site/build.py, a Chapter 2 draft
  - GitHub repository ziqijia825-afk/ec391-singapore

OBJECTIVE
  Put the project under version control on GitHub and publish a first live version, so every
  later change is tracked and visible.

STEPS
  1. Unpack the zip to ~/ec391-singapore and list its contents.
  2. Compare its history with the remote and report which commits the remote lacks.
  3. Push those commits to main.
  4. Turn on GitHub Pages with GitHub Actions as the source and run the publish workflow.
  5. Open the live address and check the home page and the Chapter 2 chart.

CONSTRAINTS
  - Must: Keep the existing history.
  - Must not: Force-push or overwrite remote work.
  - Must not: Commit local paths or personal data.

VERIFICATION (report each result)
  - Workflow status of the build and deploy steps.
  - HTTP status of the home page and of the Chapter 2 page.

CRITICAL REVIEW
  - Say which parts of the site are still placeholders.

DELIVERABLES
  - Live address, list of pushed commits, short status.

DONE WHEN
  - The live address loads the home page and the Chapter 2 chart without errors.
```

## 2. Download the data and redraw Chapter 2

*2026-11-12, prompt 4.* Typed: "Start downloading the data and redraw the charts."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - CLAUDE.md (project rules, peers, years, chart style, writing rules)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)
  - scripts/fetch_worldbank.py

OBJECTIVE
  Replace the hand-made Chapter 2 chart with one drawn by our own script from official raw data,
  as the guidelines require.

STEPS
  1. Run scripts/fetch_worldbank.py for all economies, 2004 to 2024, and save the responses
     unchanged in data/raw/.
  2. Write scripts/ch02_macro.py that reads only data/raw and redraws Figure 2.1 (GDP, current
     US$) for Singapore, Malaysia, Hong Kong SAR and Vietnam.
  3. Compute Singapore's global rank and its rank in East Asia and Pacific for the latest year.
  4. Log every downloaded file in data/SOURCES.md (database, indicator code, date, URL).

DATA AND SOURCES
  - World Bank WDI only (on the approved list).
  - Keep every economy in the raw files so ranks can be computed.

CONSTRAINTS
  - Must: Follow the CLAUDE.md chart style: takeaway title with the number, units, direct
    labels, source line with indicator code and date.
  - Must not: Type any number by hand.
  - Must not: Use a series that is not on the approved list.

VERIFICATION (report each result)
  - Singapore's 2024 GDP and both ranks, recomputed from the raw file.
  - Number of economies with data in the latest year.

CRITICAL REVIEW
  - If a series or year is missing, stop and report it instead of filling the gap.

DELIVERABLES
  - figures/ch02_gdp_current_usd.png, scripts/ch02_macro.py, data/SOURCES.md entry, commit
    "Fetch World Bank data (date)".

DONE WHEN
  - The figure is produced by the script alone and its numbers match the raw file.
```

## 3. Look for reusable methods on GitHub

*2026-11-12, prompt 6.* Typed: "I think you should find references to work from, it would be faster. Are there similar projects on GitHub?"

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - CLAUDE.md (project rules, peers, years, chart style, writing rules)
  - The list of statistics each chapter needs (Balassa RCA, gravity, TiVA participation, FDI by
    source and sector)

OBJECTIVE
  Save time by finding public code or data routes we can learn from, without copying anyone's
  work.

STEPS
  1. Search GitHub for projects that compute the statistics above or build country profile sites
     from open data.
  2. For each candidate read the README and the main script.
  3. Rank the candidates by how much they would help our chapters.

DATA AND SOURCES
  - Note for each candidate which data source it uses and whether that source is on the approved
    list in the guidelines.

CONSTRAINTS
  - Must: Credit any method or data route we adopt.
  - Must not: Copy text, charts or numbers from any project.
  - Must not: Download or run code from a candidate.

VERIFICATION (report each result)
  - Link, last update and licence for each candidate.

CRITICAL REVIEW
  - Say where a candidate's method differs from the one taught in EC 391.

DELIVERABLES
  - A ranked table in the chat: link, what we could reuse, source approved yes or no, chapter it
    helps. No code changes.

DONE WHEN
  - Every row names a concrete reusable method or data route, or says there is none.
```

## 4. Add governance, business climate and tariff data

*2026-11-12, prompt 7.* Typed: "Add them and download again."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - CLAUDE.md (project rules, peers, years, chart style, writing rules)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)
  - scripts/fetch_worldbank.py
  - data/SOURCES.md

OBJECTIVE
  Complete the data for Chapters 2 and 7: governance, business climate and tariffs, with enough
  coverage to rank Singapore.

STEPS
  1. Add the Worldwide Governance Indicators (six dimensions), every B-READY indicator in WDI,
     and applied and MFN tariff rates (simple and weighted) to the fetch script.
  2. Download them for all economies, 2004 to 2025, and save the raw responses unchanged.
  3. Log each file in data/SOURCES.md with date and URL.

DATA AND SOURCES
  - World Bank API only.
  - If the API no longer serves a series, propose an approved replacement and explain how it
    differs.

CONSTRAINTS
  - Must: Send an honest script identity: ec391-singapore/1.0 (university course project).
  - Must not: Substitute a series silently.
  - Must not: Pretend to be a browser or get around a bot check. If a site blocks scripts, name
    the file to download by hand.

VERIFICATION (report each result)
  - For each series: years covered, number of economies, Singapore's latest value.

CRITICAL REVIEW
  - Explain whether a replacement measure (for example a score instead of a percentile) changes
    how ranks should be read.

DELIVERABLES
  - Updated script, raw files, a coverage table in the chat, commit "Fetch B-READY, WGI
    governance scores and tariff rates".

DONE WHEN
  - Every series in the list is downloaded or reported as unavailable with a reason.
```

## 5. Run the site locally

*2026-11-12, prompt 9.* Typed: "OK, also run the front end for me."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - site/build.py
  - _site/ (build output)

OBJECTIVE
  See the site as a reader would before changing anything.

STEPS
  1. Build the site with site/build.py.
  2. Serve _site locally and open it in the browser pane.
  3. Click through every chapter.

CONSTRAINTS
  - Must not: Fix anything yet.

VERIFICATION (report each result)
  - Console errors.
  - Missing images or data files and broken links.
  - A screenshot of the home page at 1440 x 900.

CRITICAL REVIEW
  - Rank the problems by how much they would hurt a grader's first impression.

DELIVERABLES
  - Local address, screenshot, ranked list of problems.

DONE WHEN
  - Every chapter has been opened and every problem listed.
```

## 6. Build a first complete draft of every chapter

*2026-11-12, prompt 11.* Typed: "Whatever the split between members, start building the whole Singapore site for me. All of it."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - CLAUDE.md (project rules, peers, years, chart style, writing rules)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)
  - data/raw/ (downloaded files)
  - Syllabus modules relevant to each chapter

OBJECTIVE
  Produce a first complete, data-driven draft of every chapter that answers each guideline
  question with numbers and ranks, so the team has something concrete to review and divide.

STEPS
  1. Write one analysis script per chapter (scripts/ch01_profile.py to scripts/ch09_case.py)
     that reads only data/raw and writes figures/, data/derived/chNN.json and tables.
  2. Write text/chNN.md for each chapter: key finding with numbers and ranks, figures with
     sources, analysis answering each guideline question, a bridge sentence to the next chapter.
  3. Add run_all.py to rerun everything and build the site.

DATA AND SOURCES
  - Approved sources only.
  - Global rank and East Asia and Pacific rank for every indicator.
  - Peers: Malaysia, Hong Kong SAR, Vietnam; years 2004 to 2024.

CONSTRAINTS
  - Must: Writing rules: connected paragraphs, no bullet lists in chapter text, no dashes in
    ranges (write 2004 to 2024), every number taken from data/derived.
  - Must not: Type a number into the text by hand.
  - Must not: Invent an indicator the data do not support.

VERIFICATION (report each result)
  - A coverage table: every guideline item, chapter, covered or missing, and why.
  - A list of any sentence whose number is not in data/derived.

CRITICAL REVIEW
  - Name the three weakest parts of the draft and what would strengthen them.

DELIVERABLES
  - Scripts, figures, data/derived, text drafts, coverage table.

DONE WHEN
  - Every chapter builds from run_all.py and every guideline item is either covered or listed as
    missing.
```

## 7. Audit the site against the guidelines

*2026-11-12, prompt 13.* Typed: "[Attached the guidelines PDF.] Make sure it meets the requirements, check it! Then a long structured prompt (Chinese, about 1,200 characters): act as a front-end developer and data visualisation designer; build a rigorous, interactive Singapore site that follows the guidelines section by section (I to VII and IX, with every required indicator listed); own charts from raw data, approved sources only, global and regional ranks, sources under each chart; an opening map, sticky navigation, a shared year slider, a Sankey for partners, an RCA treemap, a GVC network, a WGI radar, an FDI view switch and a scrolling case study; first restate the grading weights (data quality 25%, depth of trade and FDI analysis 35%, case study 20%), then give the structure, components, file layout and how charts, sources and ranks will be ensured."

```text
ROLE
  You are a strict teaching assistant grading the app against the EC 391 guidelines and
  syllabus. You give credit only for what is on the site and back every judgment with evidence.

CONTEXT (read first)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights),
    read in full
  - Every file in text/ and data/SOURCES.md

OBJECTIVE
  Find every gap between the site and the guidelines before any design work, ordered by how much
  it costs in the grade.

STEPS
  1. List every requirement in sections I to VII and IX, quoting the guideline wording.
  2. For each, find where the site answers it and which data source it uses.
  3. Check each source against the approved list.
  4. Check that global and regional ranks are shown.
  5. Order the gaps by grading weight (depth of trade and FDI analysis 35%, data quality 25%,
     case study and country generalities 20%).

CONSTRAINTS
  - Must: Quote the guideline line for each requirement.
  - Must not: Change any code or text in this step.
  - Must not: Mark an item as met without pointing to where.

VERIFICATION (report each result)
  - Status for each item: met, partly met, missing.

CRITICAL REVIEW
  - Write "unsure" when you cannot tell instead of guessing, and say what evidence would settle
    it.

DELIVERABLES
  - A table in docs/guidelines_audit_and_design.md and an ordered list of gaps.

DONE WHEN
  - Every requirement has a status and, if not met, a concrete fix.
```

## 8. Fix compliance before interactivity

*2026-11-12, prompt 14.* Typed: "Fix compliance first, then the interactivity."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - docs/guidelines_audit_and_design.md (the audit)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)

OBJECTIVE
  Close the compliance gaps first, because a rule broken in data quality costs more than any
  interface feature can earn.

STEPS
  1. Replace every source that is not on the approved list with an approved one, and rerun every
     result that used it.
  2. Add each missing indicator, chart or rank from the audit, in order of grading weight.
  3. Update the status column of the audit table after each fix.

DATA AND SOURCES
  - Use the approved replacement that best matches the original measure, and state the
    difference.

CONSTRAINTS
  - Must: One commit per chapter, with the changed numbers in the message.
  - Must not: Start interactive features before the audit is clear.

VERIFICATION (report each result)
  - For every result rerun: old value, new value, and the cause of any change.

CRITICAL REVIEW
  - Say whether any finding or verdict in the text changes because of the new data, and rewrite
    it if so.

DELIVERABLES
  - Fixed scripts and text, updated audit table, commits.

DONE WHEN
  - No item in the audit is still marked missing for a reason we can fix.
```

## 9. Check the landing page

*2026-11-12, prompt 15.* Typed: "Run it and show me the landing page."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The built site

OBJECTIVE
  Check the reader's first screen at both common widths before restyling.

STEPS
  1. Build and serve the site.
  2. Open the landing page at 1440 x 900 and at phone width (375 px).

CONSTRAINTS
  - Must not: Fix anything yet.

VERIFICATION (report each result)
  - Screenshots at both widths.
  - Console errors, overflowing or overlapping elements, any text under 12 px.

CRITICAL REVIEW
  - Say what a grader sees in the first five seconds and whether it tells them what the app
    argues.

DELIVERABLES
  - Two screenshots and a list of problems.

DONE WHEN
  - Both widths checked and every problem listed.
```

## 10. Shorten chapters with expandable details

*2026-11-12, prompt 16.* Typed: "Make it shorter: each chapter keeps the key finding and the core analysis, details go into expandable parts."

```text
ROLE
  You are an economics editor. You care about one main line per chapter, claims backed by
  numbers, and links to the course models, in plain connected prose.

CONTEXT (read first)
  - text/*.md
  - data/derived/

OBJECTIVE
  Make each chapter quicker to read without losing any evidence.

STEPS
  1. For each chapter keep in view: the answer to each guideline question, its number and rank,
     and the course model it tests.
  2. Move supporting tables, secondary charts and method notes into expandable sections.
  3. Rebuild the site and check the expandable sections open and render their charts.

CONSTRAINTS
  - Must: Writing rules: connected paragraphs, no bullet lists in chapter text, no dashes in
    ranges (write 2004 to 2024), every number taken from data/derived.
  - Must not: Rewrite findings or add claims.
  - Must not: Delete a number or rank (move it instead).

VERIFICATION (report each result)
  - Word count per chapter before and after.
  - A list confirming every number and rank is still on the page.

CRITICAL REVIEW
  - Name anything that became harder to understand once moved out of view.

DELIVERABLES
  - Shortened chapters, rebuilt site.

DONE WHEN
  - Each chapter's visible text holds its findings, numbers, ranks and model tests.
```

## 11. Restyle the interface

*2026-11-12, prompt 17.* Typed: "OK, now the UI in this style [image attached], keep the Singapore theme."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The attached reference image
  - site/app/ (styles and scripts)
  - CLAUDE.md (project rules, peers, years, chart style, writing rules)

OBJECTIVE
  Give the site a distinctive, coherent look that keeps the data easy to read.

STEPS
  1. Describe the reference style in five features: palette, type, layout, illustration, chart
     frame.
  2. Propose how each feature applies to our site, keeping Singapore elements.
  3. Apply the style.
  4. Screenshot three screens before and after.

CONSTRAINTS
  - Must: One colour per economy in every chart (Singapore red, Malaysia blue, Hong Kong SAR
    gold, Vietnam green), checked for contrast.
  - Must: Body text 16 px or larger.
  - Must not: Remove axis labels, units or source lines from any chart.
  - Must not: Let decoration cover data.

VERIFICATION (report each result)
  - Contrast check of the palette.
  - Every chart still shows labels, units and source.

CRITICAL REVIEW
  - Say where the style could make the site look less rigorous to an economics grader.

DELIVERABLES
  - Restyled site and the before and after screenshots.

DONE WHEN
  - The style is applied everywhere and no chart lost information.
```

## 12. Tie chapters to the course readings

*2026-11-12, prompt 19.* Typed: "[Attached the course readings folder.] Cite what is necessary [...]; skip what is not."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - The attached course readings
  - The syllabus (modules and required readings)
  - text/ch02 to ch09

OBJECTIVE
  Show the grader that each chapter applies the course, by tying it to the model or evidence it
  actually uses.

STEPS
  1. For each chapter, name the syllabus module and the one reading whose model or evidence the
     chapter uses.
  2. Say which of our numbers tests or illustrates that reading.
  3. Add the reading as a tag on the relevant heading.
  4. List required readings we do not use and where our data could test them.

DATA AND SOURCES
  - Journal versions of each paper, with year and pages.

CONSTRAINTS
  - Must: Check every summary of a paper against its published abstract.
  - Must not: Summarise a paper from memory.
  - Must not: Tag a reading the chapter does not use.

VERIFICATION (report each result)
  - A table: chapter, module, reading, the number that tests it.

CRITICAL REVIEW
  - Flag any sentence about a paper that you could not check against the source.

DELIVERABLES
  - Tags on headings, a module map in text/appendix.md.

DONE WHEN
  - Every tag points to a reading the chapter actually uses, checked against its abstract.
```

## 13. Turn the scroll into pages

*2026-11-12, prompt 21.* Typed: "Make it feel like turning pages, like an open picture book. The page should not be this long."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - site/build.py
  - site/app/

OBJECTIVE
  Shorten the experience of the site by turning the long scroll into pages.

STEPS
  1. Split the content into spreads: one question per spread, text on the left page, chart on
     the right.
  2. Add page-turn navigation by arrows, keyboard and swipe.
  3. On phones show single pages.

CONSTRAINTS
  - Must: Keyboard and screen-reader users can move between pages.
  - Must not: Cut off any chart or text at 1440 x 900 or at phone width.

VERIFICATION (report each result)
  - Spreads per chapter and in total.
  - Screenshots of three spreads at both widths.

CRITICAL REVIEW
  - Say what the page format makes harder (for example linking to a section or reading a long
    table).

DELIVERABLES
  - Paged site and page counts before and after.

DONE WHEN
  - Every question fits its spread at both widths.
```

## 14. Estimate the gravity model as in the lecture

*2026-11-12, prompts 24 to 26.* Typed: "[Attached the gravity model lecture PDF.]" / "Read it yourself first." / "Rewrite following the plan."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - 51 CAS_EC_391_gravity.pdf (lecture)
  - scripts/ch03_trade.py
  - Feyrer (2009) on the Suez Canal closure

OBJECTIVE
  Answer the guideline question "does Singapore's trade follow the gravity model?" with the
  lecture's own specification and benchmark.

STEPS
  1. Read the lecture and write down its specification and its class estimate of the distance
     elasticity.
  2. Estimate ln exports = a + b1 ln GDP_partner + b2 ln distance for Singapore's partners in
     the latest year, OLS with robust (HC1) standard errors.
  3. Add an FTA dummy as the lecture suggests.
  4. Re-estimate on CEPII BACI as a robustness check.
  5. Plot size-adjusted exports against distance.

DATA AND SOURCES
  - Partner GDP from WDI, distance between capitals from CEPII, exports from our trade file and
    from BACI.

CONSTRAINTS
  - Must: Report coefficients with standard errors, R2 and N.
  - Must not: Report one estimate without a benchmark.

VERIFICATION (report each result)
  - Comparison with the class estimate and with Feyrer's elasticity, with the gap explained in
    economic terms.

CRITICAL REVIEW
  - Say what the regression cannot show (cause, re-exports, distance as more than shipping
    cost).

DELIVERABLES
  - Coefficient table in data/derived/ch03.json, figure, and a text section of at most 150
    words.

DONE WHEN
  - The section answers the question in its first sentence and sets our estimate against both
    benchmarks.
```

## 15. Build the data map first

*2026-11-12, prompt 28.* Typed: "Do the data map first."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - data/derived (partner shares)
  - Natural Earth and geoBoundaries
  - site/app/js/components.js

OBJECTIVE
  Build the app's signature figure first: a map that shows Singapore as a place of trade.

STEPS
  1. Draw Singapore's land boundary.
  2. Mark its main places of trade (port terminals, Jurong Island, Changi, Tuas, one-north),
     each with a short sourced card.
  3. Draw lines to the twelve largest trading partners with width set by export share.

DATA AND SOURCES
  - Partner shares from CEPII BACI, latest year.
  - Coordinates and facts for each place from a cited source.

CONSTRAINTS
  - Must: Each card cites its source.
  - Must not: Add places or numbers without a source.

VERIFICATION (report each result)
  - Shares match the BACI totals.
  - Coordinates match their source.
  - Legible at phone width.

CRITICAL REVIEW
  - Say what the map could mislead a reader about (for example re-exports through Hong Kong
    SAR).

DELIVERABLES
  - Figure 1.1 as an interactive map.

DONE WHEN
  - A reader can see where Singapore trades and with whom, and every element is sourced.
```

## 16. Redesign the site

*2026-11-12, prompts 29 to 32.* Typed: "This chart is ugly!" / "It does not look good, look at what others did. The picture book format is too limiting. Search GitHub for references." / "Direction C, with the map from A." / "It needs more changes."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The current site
  - Public country profiles and data stories (Harvard Growth Lab, OEC, Kontinentalist, The
    Pudding)

OBJECTIVE
  Fix a design that looks amateurish, so the presentation supports the rigour of the analysis.

STEPS
  1. Diagnose the current design in specific terms: palette, type, density, decoration, chart
     framing.
  2. Study four to six respected profiles and list the patterns they share.
  3. Propose three directions (A, B, C), each with one mock screen and the grading criteria it
     helps.
  4. Build the chosen direction: C, an editorial profile with one question per screen, with A's
     dark sea-chart map as the cover.
  5. Screenshot the cover, a chapter opener and a chart screen at 1440 x 900.

CONSTRAINTS
  - Must not: Copy any site's code, text or charts.

VERIFICATION (report each result)
  - Remaining issues ranked by how much they hurt reading.

CRITICAL REVIEW
  - Say what the new design trades away compared with the old one.

DELIVERABLES
  - Three proposals, the built design, screenshots.

DONE WHEN
  - The design is applied to every screen and the ranked issue list is empty or accepted.
```

## 17. Add small interface elements

*2026-11-12, prompts 33 to 34.* Typed: "Embed the small UI elements as much as possible." / "Keep editing."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - site/app/js/
  - text/*.md

OBJECTIVE
  Add small interface elements that help reading without adding text.

STEPS
  1. Highlight amounts and ranks in the text.
  2. Add colour dots before peer economies, matching the chart colours.
  3. Add glossary tooltips for RCA, FDI, GVC, HHI and value added, defined in our own words.
  4. Add chart counts to "More" toggles and next-chapter cards.

CONSTRAINTS
  - Must: Tooltips work by keyboard and touch.
  - Must not: Change any number.
  - Must not: Copy definitions from a source without credit.

VERIFICATION (report each result)
  - Checked at desktop and phone width; console free of errors.

CRITICAL REVIEW
  - Say whether any element adds clutter, and remove it if so.

DELIVERABLES
  - Updated scripts and styles.

DONE WHEN
  - Every element works by mouse, keyboard and touch.
```

## 18. Edit for one main line

*2026-11-12, prompts 35 to 36.* Typed: "The argument is still redundant in places. [...] Remove unnecessary arguments, but keep the depth and the structure." / "It is still too long. Depth and a main line are the two things that matter most."

```text
ROLE
  You are an economics editor. You care about one main line per chapter, claims backed by
  numbers, and links to the course models, in plain connected prose.

CONTEXT (read first)
  - text/*.md
  - data/derived/

OBJECTIVE
  Make each chapter argue one main line, with depth kept and repetition removed.

STEPS
  1. For every paragraph, write down the claim it supports.
  2. Delete paragraphs whose claim is already made elsewhere and merge restatements.
  3. Make sure each chapter states its main line in its first paragraph.
  4. Rebuild and reread each chapter from start to end.

CONSTRAINTS
  - Must: Writing rules: connected paragraphs, no bullet lists in chapter text, no dashes in
    ranges (write 2004 to 2024), every number taken from data/derived.
  - Must not: Remove a model, test, rank or comparison with the class estimate.
  - Must not: Add numbers or claims.

VERIFICATION (report each result)
  - Outline per chapter before and after (claims in order).
  - Word count before and after.
  - Anything removed that held a number.

CRITICAL REVIEW
  - Say where cutting weakened an argument, and restore it if so.

DELIVERABLES
  - Edited chapters and the outlines.

DONE WHEN
  - Each chapter has one main line and every test survives.
```

## 19. Update the land area

*2026-11-12, prompt 37.* Typed: "Singapore's land area is about 745.1 km2 (June 2026). It keeps growing through land reclamation (by more than 20% since independence)."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - text/ch01_profile.md
  - site/data/atlas.json
  - data/SOURCES.md

OBJECTIVE
  Use the current land area, which changes with reclamation.

STEPS
  1. Update the land area to 745.1 km2 (June 2026) in Chapter 1 and in the atlas.
  2. Add that reclamation has enlarged Singapore by more than 20 percent since independence.
  3. Search for an official source (Singapore Land Authority or SingStat) for both figures.

DATA AND SOURCES
  - Official Singapore sources only.

CONSTRAINTS
  - Must: Cite the source next to the figure.
  - Must not: Present an unverified figure as sourced.

VERIFICATION (report each result)
  - The source found, or a note that none was found.

CRITICAL REVIEW
  - If no source is found, mark the figure in data/SOURCES.md as supplied by the team and
    unverified, and list it as an open item.

DELIVERABLES
  - Updated text and atlas, SOURCES entry.

DONE WHEN
  - The figure is either cited or clearly marked unverified.
```

## 20. Fix scrolling performance

*2026-11-12, prompt 39.* Typed: "Scrolling is not smooth enough."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - site/app/js/story.js, chart.js, app.css

OBJECTIVE
  Make scrolling smooth.

STEPS
  1. Profile the page while scrolling.
  2. Find what runs on scroll: scroll snapping, listeners, chart animation, large images.
  3. Remove or throttle each cause.

CONSTRAINTS
  - Must: Charts off screen pause their animation.
  - Must not: Remove content or charts to gain speed.

VERIFICATION (report each result)
  - Before and after: distance moved by a fixed wheel input, long tasks over 50 ms, with the
    page visible.

CRITICAL REVIEW
  - Say which fixes are certain and which only help on fast machines.

DELIVERABLES
  - Fixed scripts and styles, measurements.

DONE WHEN
  - Scrolling reaches the end of the page without stalls.
```

## 21. Remove small print

*2026-11-12, prompt 41.* Typed: "Remove unnecessary small print [...]."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The built site
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)

OBJECTIVE
  Remove small print that neither a reader nor the grader needs.

STEPS
  1. List every piece of small print: running heads, page numbers, badges, chips, repeated
     labels.
  2. For each, say whether a reader or the grader needs it.
  3. Remove what neither needs.

CONSTRAINTS
  - Must: Keep a source line under every figure, as the guidelines require.
  - Must not: Remove units, sources or ranks.

VERIFICATION (report each result)
  - Screenshots of three screens before and after.

CRITICAL REVIEW
  - Say if any removal makes a figure harder to cite.

DELIVERABLES
  - Cleaned site.

DONE WHEN
  - Only information a reader or grader uses remains.
```

## 22. Show the country in Figure 1.1

*2026-11-12, prompt 43.* Typed: "Figure 1.1: add whatever is needed to show the country itself."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - site/data/atlas.json
  - scripts/export_site_data.py
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)
    (section I)

OBJECTIVE
  Make Figure 1.1 show the country itself, as section I asks, and not only its trade.

STEPS
  1. Add a "The country" view to the atlas.
  2. Add map points with sourced cards for the capital, the land area and reclamation, where
     people live, and the land link to Malaysia.
  3. Make it the default view.

DATA AND SOURCES
  - Numbers from data/derived; other facts from official sources.

CONSTRAINTS
  - Must: Each card cites its source.
  - Must not: State a fact without a source.

VERIFICATION (report each result)
  - All cards render and link correctly.

CRITICAL REVIEW
  - Flag facts that do not come from our datasets (population split, election, languages) for
    the team to verify.

DELIVERABLES
  - Updated atlas and export script.

DONE WHEN
  - The first view answers section I's questions about the country.
```

## 23. Make the highest-value improvements

*2026-11-12, prompt 45.* Typed: "Keep improving."

```text
ROLE
  You are a strict teaching assistant grading the app against the EC 391 guidelines and
  syllabus. You give credit only for what is on the site and back every judgment with evidence.

CONTEXT (read first)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)
  - The live site

OBJECTIVE
  Spend the next hour of work where it gains the most marks.

STEPS
  1. Review the whole site once against the grading weights.
  2. Pick the five changes with the highest gain per hour.
  3. Make them.

CONSTRAINTS
  - Must: Justify each choice in one line, naming the criterion it helps.
  - Must not: Add length without adding evidence.

VERIFICATION (report each result)
  - What changed, with before and after for each.

CRITICAL REVIEW
  - Say what you chose not to do and why.

DELIVERABLES
  - Five changes and a short report.

DONE WHEN
  - All five are done and reported.
```

## 24. Map every chapter to the syllabus

*2026-11-12, prompt 47.* Typed: "[Attached the course syllabus PDF.]"

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - The attached syllabus (modules, readings)
  - text/*.md
  - text/appendix.md

OBJECTIVE
  Make the link between each chapter and the course explicit.

STEPS
  1. Map each chapter to its syllabus module and required readings.
  2. Show the module next to the reading on each heading.
  3. Add a chapter-to-module table to the appendix.
  4. List required readings we do not use and where our data could test them.

CONSTRAINTS
  - Must: Check every summary of a reading against its published abstract.
  - Must not: Tag a module the chapter does not apply.

VERIFICATION (report each result)
  - Every module tag points to analysis in that chapter.

CRITICAL REVIEW
  - Name the module the site covers most weakly.

DELIVERABLES
  - Tags, appendix table, list of unused readings.

DONE WHEN
  - Every analytical chapter is mapped to a module.
```

## 25. Grade the site strictly and recheck every number

*2026-11-12, prompt 49.* Typed: "Grade yourself strictly. What is weak? Check against the syllabus and the data. Tell me what I need to do."

```text
ROLE
  You are a strict teaching assistant grading the app against the EC 391 guidelines and
  syllabus. You give credit only for what is on the site and back every judgment with evidence.

CONTEXT (read first)
  - GUIDELINES_country_app_F26_v2.pdf (required sections, approved sources, grading weights)
  - The syllabus
  - The live site
  - data/raw/ and data/derived/

OBJECTIVE
  Find every weakness before the grader does, and prove that the numbers are right.

STEPS
  1. Score each grading criterion out of its weight, citing evidence from the site for every
     point lost.
  2. Recompute every headline number and rank directly from data/raw with fresh code that does
     not import our chapter scripts.
  3. Check every comparison in the text: same year and same source on both sides.
  4. Check every word like "most", "half" or "a third" against its number.

CONSTRAINTS
  - Must not: Edit anything in this step.
  - Must not: Reuse our scripts for the recomputation.

VERIFICATION (report each result)
  - A table: value on site, recomputed value, raw file, year, match or mismatch, cause of
    mismatch.

CRITICAL REVIEW
  - Say which weaknesses only the team can fix (approvals, rewriting in own words, manual
    downloads).

DELIVERABLES
  - Scores, verification table, list of text errors, list for the team.

DONE WHEN
  - Every headline number is recomputed and every criterion scored.
```

## 26. Fix what the grading found

*2026-11-12, prompt 51.* Typed: "Yes, do it."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - The grading report from the previous step

OBJECTIVE
  Fix what the grading found, in order of risk.

STEPS
  1. Fix errors in the text: year mismatches, mixed sources, overstated words.
  2. Add missing regional ranks.
  3. Add missing robustness checks.
  4. Rebuild the site.

CONSTRAINTS
  - Must: Leave the items that only the team can do.
  - Must not: Change a number without rerunning its script.

VERIFICATION (report each result)
  - Each fix with the old and new wording or number.

CRITICAL REVIEW
  - Say whether any fix changes a conclusion.

DELIVERABLES
  - Fixed text and scripts, commit.

DONE WHEN
  - Every fixable item in the report is done.
```

## 27. Close the analytical gaps with real tests

*2026-11-12, prompts 52 to 54.* Typed: "Now, based on your grading, raise every criterion to 100%." / "I'll review it first." / "OK, go ahead [...]."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - The grading report
  - Module 4 notes (Heckscher Ohlin)
  - Module 9 notes (infant industry), Juhász (2018)
  - scripts/ch04_rca.py, scripts/ch09_case.py

OBJECTIVE
  Close the largest analytical gaps with real tests instead of description, since depth of
  analysis carries 35% of the grade.

STEPS
  1. For each criterion below full marks, name the one analysis that would close the gap. I
     review this plan before you run anything.
  2. Run a cross-country Heckscher Ohlin test: capital or skill intensity of exports on the
     endowment, all economies with data, latest year.
  3. Run the Chapter 9 test the text only proposes: a difference in differences of ln RCA in
     pharmaceuticals (HS 30) against other chemicals and against Malaysia and Hong Kong SAR,
     before and after 2000, with an event study by year.
  4. Write one paragraph for each result and place the Chapter 9 test before the verdict.

DATA AND SOURCES
  - CEPII BACI, Penn World Table, WDI.

CONSTRAINTS
  - Must: HC1 standard errors.
  - Must: Choose specifications before seeing results.
  - Must not: Search for a specification that gives a better fit.

VERIFICATION (report each result)
  - Coefficients, standard errors, R2 and N.
  - Pre-2000 event-study coefficients for parallel trends.

CRITICAL REVIEW
  - If a fit is weak, say so plainly and say what it implies for the argument. List the reasons
    each result is not proof of cause.

DELIVERABLES
  - Two figures, numbers in data/derived, two paragraphs.

DONE WHEN
  - Both tests run, reported with their limits, and tied to the chapter's argument.
```

## 28. Add a one-minute summary

*2026-11-12, prompt 55.* Typed: "Yes, add it."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - data/derived/*.json
  - scripts/export_site_data.py

OBJECTIVE
  Let a grader see the whole argument in one minute.

STEPS
  1. Add a summary screen right after the cover.
  2. Give one headline number per chapter with its rank and a one-sentence finding.
  3. End with the overall verdict.
  4. Generate it from data/derived in export_site_data.py.

CONSTRAINTS
  - Must: Fit one screen at 1440 x 900.
  - Must not: Type numbers by hand.

VERIFICATION (report each result)
  - Every number matches the chapter it summarises.

CRITICAL REVIEW
  - Say which chapter is hardest to summarise in one number and why.

DELIVERABLES
  - data/derived/summary.md and the summary screen.

DONE WHEN
  - The summary fits one screen and matches the chapters.
```

## 29. Cut the site to about 30 screens

*2026-11-12, prompts 56 to 57.* Typed: "About 8,000 words and 75 screens is too much. You must shorten it and make choices." / "Cut to about 30."

```text
ROLE
  You are an economics editor. You care about one main line per chapter, claims backed by
  numbers, and links to the course models, in plain connected prose.

CONTEXT (read first)
  - text/*.md
  - site/build.py

OBJECTIVE
  Cut the site to about 30 screen heights while keeping every piece of evidence.

STEPS
  1. Measure words and screen heights at 1440 x 900.
  2. Keep two to four core questions per chapter, each answered in its first sentence with a
     number.
  3. Cut restated findings, separate "implications" sections and description no question needs.
  4. Move secondary charts and tables into "More" toggles.
  5. Measure again.

CONSTRAINTS
  - Must: Writing rules: connected paragraphs, no bullet lists in chapter text, no dashes in
    ranges (write 2004 to 2024), every number taken from data/derived.
  - Must not: Remove a model, test or rank.
  - Must not: Add numbers or claims while cutting.

VERIFICATION (report each result)
  - Words and screen heights before and after.
  - Every number that left the page.

CRITICAL REVIEW
  - Say whether the cut lost any step of an argument.

DELIVERABLES
  - Shortened site and the measurements.

DONE WHEN
  - About 30 screen heights with every model, test and rank still on the page.
```

## 30. Make the cover the interactive atlas

*2026-11-12, prompt 59.* Typed: "Yes, merge them."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The cover
  - The Figure 1.1 atlas (site/app/js/components.js)

OBJECTIVE
  Make the first screen something a reader can explore.

STEPS
  1. Merge the cover and the atlas: title and six ranked key numbers on the left, the atlas on
     the right.
  2. Open the atlas on the trading-partner view.
  3. Remove the separate atlas screen from Chapter 1.

CONSTRAINTS
  - Must: Works with mouse, keyboard and touch.
  - Must not: Lose anything from the old cover.

VERIFICATION (report each result)
  - Load without layout shift; screenshots at both widths.

CRITICAL REVIEW
  - Say whether the busier first screen still states the app's main point.

DELIVERABLES
  - New cover.

DONE WHEN
  - The first screen is interactive and nothing is lost.
```

## 31. Finish the atlas

*2026-11-13, prompt 61.* Typed: "Add to that map the elements you think are needed to present it."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - The cover atlas
  - CEPII BACI partner shares (latest year)
  - Chapter 3 gravity results

OBJECTIVE
  Make the cover map answer one question: who does Singapore trade with, and how far away?

STEPS
  1. Show partner shares of exports and imports with a switch, the year in the title.
  2. Add distance rings at 1,000, 2,000 and 3,000 km, a legend, a scale bar and a caption.
  3. Link the rings to the gravity result in Chapter 3.

DATA AND SOURCES
  - BACI latest year.

CONSTRAINTS
  - Must: Distances correct on the map projection.
  - Must not: Add decoration that carries no data.

VERIFICATION (report each result)
  - Shares sum to the BACI total.
  - Labels do not overlap at 1440 x 900 and at phone width.

CRITICAL REVIEW
  - Say what the map hides (for example re-exports through hubs).

DELIVERABLES
  - Updated atlas.

DONE WHEN
  - Every element on the map carries data and is legible.
```

## 32. Redesign the one-minute summary

*2026-11-13, prompt 63.* Typed: "Make the page "A location turned into an economy by institutions and foreign capital" more beautiful."

```text
ROLE
  You are a front-end developer and data-visualisation designer for the same team's website
  (static site built by site/build.py, ECharts 5.5.0, published on GitHub Pages).

CONTEXT (read first)
  - data/derived/summary.md
  - scripts/export_site_data.py
  - site/app/app.css

OBJECTIVE
  Make the one-minute summary page ("A location turned into an economy by institutions and
  foreign capital") readable at a glance.

STEPS
  1. Give each chapter a card in its chapter colour with the headline number large.
  2. Add a mini chart from the same data: sparkline, bar or meter.
  3. Make the verdict card distinct.

CONSTRAINTS
  - Must: Mini charts of levels start at zero so small changes are not exaggerated.
  - Must: Text passes contrast checks.
  - Must not: Change any number.

VERIFICATION (report each result)
  - Screenshots at both widths.

CRITICAL REVIEW
  - Say whether any mini chart could mislead and fix it.

DELIVERABLES
  - Redesigned summary.

DONE WHEN
  - Each card reads in a few seconds and no number changed.
```

## 33. Write this prompt log

*2026-11-13, prompts 65 to 67.* Typed: "The main thing is the professor's grading criteria: the prompts and the so-called critical thinking matter most." / "(Repeated) ... My prompts are not standard, so they must be improved." / "(Repeated) ... You can look at how prompt logs are usually written."

```text
ROLE
  You are a research assistant for a three-person EC 391 team (International Trade, Boston
  University, Fall 2026) building a country app on Singapore. You write reproducible Python, use
  the course's methods, and report uncertainty instead of hiding it.

CONTEXT (read first)
  - The syllabus sentence on AI use
  - The full prompt history
  - git log
  - data/derived/

OBJECTIVE
  Document how we used AI and how we checked it, as the syllabus requires, so the grader can see
  our critical thinking.

STEPS
  1. Describe how the work was split between the AI and the team, and the rules we set.
  2. Show how our prompts improved and give the template.
  3. For ten key prompts give the prompt as typed, its weakness, a rewritten version, the
     output, what we checked and what we learned.
  4. List every error found in the AI's output, how it was found and how it was fixed.
  5. Add the independent verification table and the open items.
  6. Rewrite the prompts in full in docs/prompt_record.md.

CONSTRAINTS
  - Must: Use only events that appear in the history or commits.
  - Must: Every number from data/derived.
  - Must not: Mention other teams or their sites.

VERIFICATION (report each result)
  - Every event links to a step in the prompt record.

CRITICAL REVIEW
  - Say where our own checking was weakest.

DELIVERABLES
  - docs/prompt_log.md and docs/prompt_record.md.

DONE WHEN
  - A reader can trace every claim about our AI use to the repository.
```

