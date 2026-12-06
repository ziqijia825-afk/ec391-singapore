# AI use, prompts and critical review

EC 391 Country Team App, Singapore. The syllabus asks us to "use productively AI tools applied to international trade", to analyse the output critically and to keep track of our prompts in Markdown files. This file is that record. It has four parts. Part 1 says how the work was split between the AI and the team. Part 2 shows how our prompts improved, with a template we now use. Part 3 takes the ten prompts that shaped the project and, for each, gives the prompt as typed, what was weak about it, a rewritten version, what the AI produced, what we checked and what we learned. Parts 4 to 6 list every error we found in the AI's output, the numbers we recomputed independently, and what still needs a person. The prompts that shaped the work, rewritten in full with our original wording beside each, are in [prompt_record.md](prompt_record.md).

**Status: draft written with the AI from the project history, for the team to review.** Each member should read Part 3 and Part 4, add their own judgments, and add their own prompts from other tools in Part 7.

## 1. How we used AI

Our main tool was Claude Code (Anthropic, model Claude Opus), working inside the project's GitHub repository. The AI wrote the Python scripts that download raw data and compute every indicator, drafted the chapter text, and built the website. The team chose the country, set the rules below, decided what each chapter should argue, reviewed the outputs, ran checks against the raw files and the course material, and rejected or rewrote what was wrong. Each member also rewrites the chapters they present and records their own checks in Part 7. Every number on the site is produced by a script in `scripts/` from a raw file logged in `data/SOURCES.md`, so any figure can be traced back and recomputed. The AI never typed a number into the text by hand.

We imposed five rules on the AI from the start or after a problem showed they were needed.

| Rule | Why we added it |
| --- | --- |
| Use only sources on the guidelines' approved list | The first build used the Harvard Atlas, which is not on the list (Part 3, prompt 2) |
| Every number must come from `data/derived/*.json`, written by a script | So that each figure can be recomputed and the text cannot drift from the data |
| Compute global and regional ranks ourselves from the full country set | Published ranks use different years and country sets |
| Do not summarise a paper from memory; check the published abstract | One reading was paraphrased inaccurately (Part 3, prompt 3) |
| Never get around a website's bot check; download blocked files by hand | The AI attempted a browser identity for a blocked site and the tool's safety check stopped it (Part 3, prompt 1) |

## 2. How our prompts improved

Our early prompts were short commands, typed in Chinese, that relied on the AI already knowing the project: "Start downloading the data and redraw the charts", "Add them and download again", "Whatever the split between members, start building the whole Singapore site for me". They were fast, and the AI did produce a working site within two hours, but they left the important choices to the AI: which sources count as approved, which years and peers to use, which course model to test, and what to check before calling something finished. The result was a site that looked complete and contained a source the guidelines do not allow.

Prompt 13 was our first structured prompt. It listed every required indicator chapter by chapter and restated the grading weights, which made the AI audit the site against the guidelines. It still asked for design and analysis in one request, put most of its words into interface features (Sankey, treemap, year slider), and said nothing about how results should be verified. From then on, the useful prompts shared a shape. They named the documents the AI had to read first, asked for one question at a time, named the course model and data, and told the AI what to check and report back, including what it was unsure about. Comparing prompts with the AI's output taught us that it optimises for what the prompt emphasises. A prompt about a "beautiful interactive site" gets a beautiful site, and only a prompt about checks gets checks.

We now write prompts with this template. The rewritten prompts in Part 3 follow it.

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

## 3. Ten key prompts, rewritten and reviewed

Prompt and step numbers refer to [prompt_record.md](prompt_record.md).

### 3.1 Getting the data (prompts 4 and 7)

**As typed (translated):** "Start downloading the data and redraw the charts." Then "Add them and download again."

**What was weak.** The prompt named no source, years or countries, and gave no instruction for what to do when a series is unavailable. The AI had to guess, and a guess about data is invisible in the final chart.

**Rewritten.**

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

**What the AI produced.** Scripts for the World Bank, B-READY, governance and tariff series (record step 4).

**What we checked and changed.** The API no longer serves the governance percentile ranks, so the AI switched to the 0 to 100 governance score and said so in its report. We accepted the change because a score is a different measure from a percentile, and we then computed ranks ourselves from the score. One tariff series (`TM.TAX.MRCH.IP.ZS`) was not served at all and was dropped (record step 4). UNCTAD and Transparency International block scripts with a bot check. The AI tried to fetch a blocked file while presenting itself as a web browser, and the tool's safety check refused it. We made the rule in Part 1, gave the scripts an honest identity (`ec391-singapore/1.0 (university course project)`), downloaded the UNCTAD tables by hand, and listed the Transparency International file as still to collect.

**What we learned.** Data availability changes between releases, and a changed series changes the meaning of a rank. A prompt has to say what happens when data are missing, or the AI decides for you.

### 3.2 Checking the site against the guidelines (prompts 13 and 14)

**As typed (translated, shortened):** "[Guidelines attached] Make sure it meets the requirements, check it!" followed by a long prompt asking for a rigorous, highly interactive site that covers sections I to VII and IX with every listed indicator, uses only approved sources and gives global and regional ranks. Then: "Fix compliance first, then the interactivity."

**What was weak.** The best of our early prompts, but it asked for an audit and a redesign at once, gave the design more space than the analysis, and did not say how to prove that a requirement was met.

**Rewritten.**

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

**What the AI produced.** The audit in [guidelines_audit_and_design.md](guidelines_audit_and_design.md), then the fixes in record steps 8 to 11.

**What we checked and changed.** The audit found that Chapters 3, 4 and 9 used the Harvard Growth Lab Atlas, which is not on the approved list. We confirmed this against the guidelines ourselves. The AI replaced it with CEPII BACI (HS92, V202601) for goods and World Bank balance of payments data for services, and reran every result in those chapters. The case study's measure of pharmaceutical comparative advantage now rests on BACI, where Singapore's RCA in finished pharmaceuticals rises from 0.16 in 2004 to 1.78 in 2024. The rerun changed the verdict: pharmaceuticals built an export advantage, but their share of manufacturing value added and their FDI stock fell, so the case study now says the policy worked for exports and not clearly for value added. The audit also found missing items (literacy, regional averages, PPP series, structural breaks), which were added.

**What we learned.** A site can look finished and still break a rule that costs a quarter of the grade. Asking for the audit as its own step, with evidence for each line, was what caught it.

### 3.3 Linking chapters to the course (prompts 19 and 47)

**As typed (translated):** "[Readings attached] Cite what is necessary [...]; skip what is not." Later, the syllabus PDF with no instruction.

**What was weak.** "Necessary" had no definition, so the AI tagged readings by topic. A tag shows that a chapter mentions a reading, which is weaker than showing that it uses the reading's model or evidence.

**Rewritten.**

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

**What the AI produced.** Module tags on every heading and two required readings we had missed, Juhász on the Napoleonic blockade (Chapter 9) and Boehm, Flaaen and Pandalai Nayar on the Tohoku earthquake (Chapter 5) (record step 24).

**What we checked and changed.** The first summary of Juhász compressed the finding into a general claim about infant industries. Checked against the published abstract, the paper's result is narrower: French regions better shielded from trade with Britain built more mechanised cotton spinning capacity. We corrected the sentence and cited the journal versions of both papers (record step 27).

**What we learned.** The AI is fluent about papers it has not just read, and fluency is not accuracy. Each citation needs a check against the source.

### 3.4 The gravity model (prompts 24 to 26)

**As typed (translated):** "[Gravity lecture attached]", "Read it yourself first", "Rewrite following the plan."

**What was weak.** "Read it yourself" gave no task, and "the plan" was the AI's own plan, so the AI was setting and grading its own work.

**Rewritten.**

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

**What the AI produced.** A distance elasticity of minus 1.59, minus 1.69 on BACI, and minus 1.29 with the FTA dummy, where agreement partners buy about seven times what size and distance predict (record steps 14 and 25).

**What we checked and changed.** The first build reported our estimate on its own. The class estimate was added next to it soon after, and the BACI robustness check in record step 25. Our elasticity is close to the class estimate of minus 1.46 and far above Feyrer's minus 0.46 from the Suez Canal closure. We added the explanation that distance between capitals also carries history, language and networks, which a natural experiment strips out, so our estimate should not be read as the pure cost of shipping. We also checked the wording, which first said ours was "a third" of Feyrer's, and corrected it to "less than a third".

**What we learned.** A coefficient means little until it is set against a benchmark and its limits are stated. The comparison with Feyrer is where the course content does the work.

### 3.5 Comparative advantage and Heckscher Ohlin (prompts 49 to 52)

**As typed (translated):** "Grade yourself strictly. What is weak? Check against the syllabus and the data." Then "Now raise every criterion to 100%."

**What was weak.** Asking the AI to grade itself and then fix everything invites it to add material until each box is ticked. It did find a real gap (Chapter 4 discussed Heckscher Ohlin only in words), but "100%" is not a research question.

**Rewritten.**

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

**What the AI produced.** A regression over 154 economies with slope 0.43 (standard error 0.16) and R2 of 0.07, with Singapore far above the line (record step 27).

**What we checked and changed.** An R2 of 0.07 means endowments explain little of the cross-country pattern. We kept the weak result instead of searching for a better specification, and used it as evidence for the chapter's argument that Singapore's specialisation comes from institutions and foreign firms more than from endowments, which ties Chapter 4 to Nunn (2007) in Chapter 2.

**What we learned.** A weak fit is a finding. Reporting it honestly made the argument stronger than a tidy chart would have.

### 3.6 Testing the case study (prompts 51 to 54)

**As typed (translated):** "OK, go ahead." (approving the AI's list of fixes, which included "the case study proposes a test but does not run it").

**What was weak.** The prompt only approved the AI's plan. The design of the test, the most important analytical choice in the case study, was left to the AI.

**Rewritten.** The rewritten prompt is the one in 3.5, steps 1 and 3.

**What the AI produced.** A coefficient of 1.57 (standard error 0.27, N 990), a rise of about 382 percent in relative RCA, with flat coefficients before 2000 and a jump from 2005 (record step 27).

**What we checked and changed.** The pre-2000 coefficients stay within 0.49 of zero, which supports parallel trends. The text states the limits: other policies and global demand for biologics changed at the same time, and the comparison economies did not run identical policies, so the estimate shows timing consistent with the policy and does not prove cause. The verdict was moved after the test so that the conclusion follows the evidence.

**What we learned.** The most valuable prompt in the project was a plain request to run the test we had only described. It turned the case study from a narrative into evidence.

### 3.7 Independent check of the numbers (prompt 49)

**As typed (translated):** "Grade yourself strictly... check against the syllabus and the data. Tell me what I need to do."

**What was weak.** It asked the same AI that computed the numbers to check them, which tends to confirm its own work.

**Rewritten.**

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

**What the AI produced.** A recomputation of the headline numbers (Part 5), all of which matched, and three problems in the text (record step 25).

**What we checked and changed.** Literacy was compared with a regional average from a different year (96.6 against the same-year 96.2); we switched to same-year comparisons everywhere. Partner shares mixed UN Comtrade and BACI; we labelled them and used one source. A sentence said foreign capital was "most" of manufacturing when the data show "more than half"; corrected.

**What we learned.** Most errors were not in the computations. They were in sentences that compared numbers from different years or rounded a share into a stronger word.

### 3.8 Cutting for argument (prompts 35, 36, 56 and 57)

**As typed (translated):** "The argument is still redundant in places... remove unnecessary arguments, but keep the depth and the structure." Then "About 8,000 words and 75 screens is too much. You must shorten it and make choices." Then "Cut to about 30."

**What was weak.** The goal was clear, but the rules for what to keep were implicit, which risked cutting the tests and keeping the description.

**Rewritten.**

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

**What the AI produced.** The text fell from about 9,000 to about 5,300 words and the page from about 47 to 30 screen heights, with a one-minute summary after the cover (record step 29).

**What we checked and changed.** We checked that every model, test and rank was still on the page and that no new numbers were added. The AI's first drafts were long because it restated each finding in three places (opener, analysis, implications). Removing the restatements cost no content.

**What we learned.** AI drafts are verbose by default, and length is not depth. The depth is in the tests and comparisons, which survived the cut.

### 3.9 The interactive atlas (prompts 28 to 33 and 61)

**As typed (translated):** "Do the data map first", "This chart is ugly!", "Direction C, with the map from A", "Add to that map the elements you think are needed to present it."

**What was weak.** Reactions like "ugly" do not tell the AI what is wrong, so each round changed many things at once. The last prompt delegated the content choice entirely.

**Rewritten.**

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

**What the AI produced.** The atlas cover with an exports and imports switch, legend, distance rings and scale (record steps 30 and 31).

**What we checked and changed.** We checked the partner shares against the BACI file (Hong Kong SAR 15.5%, China 11.9%, United States 10.6%, Malaysia 10.6%) and that labels did not overlap. The rings link the map to the gravity chapter, so the map now supports an argument instead of only decorating the cover.

**What we learned.** Design prompts work better when they state the question the figure answers.

### 3.10 This log (prompts 65 to 67)

**As typed (translated):** "The main thing is the professor's grading criteria: the prompts and the so-called critical thinking matter most... My prompts are not standard, so they must be improved."

**Rewritten.**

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

**What we checked.** Each event in Parts 3 and 4 is linked to a step in the prompt record so it can be verified.

## 4. Errors and limits found in the AI output

| # | AI output | Problem | How it was found | Fix |
| --- | --- | --- | --- | --- |
| 1 | Trade structure, RCA and case study built on the Harvard Growth Lab Atlas | Not an approved source | Guidelines audit (3.2) | Replaced with CEPII BACI and WDI, all results rerun (record steps 8 to 11) |
| 2 | Governance percentile ranks | No longer served by the API | AI reported it; we chose the substitute | 0 to 100 scores, ranks computed by us (record step 4) |
| 3 | Fetching a blocked UNCTAD file as a "browser" | Getting around a bot check is not acceptable | Tool safety check refused it | Honest script identity; files downloaded by hand |
| 4 | Literacy compared with a regional average of another year | Year mismatch | Independent check (3.7) | Same-year comparisons, 96.2 (record step 25) |
| 5 | Partner shares mixing Comtrade and BACI | Two sources in one comparison | Independent check (3.7) | One source, labelled (record step 25) |
| 6 | "Most of the foreign capital in manufacturing" | Data show more than half | Text against numbers | Wording corrected |
| 7 | "A third of" Feyrer's elasticity | Actually less than a third | Text against numbers | Wording corrected |
| 8 | Summary of Juhász written from memory | Broader than the paper's finding | Checked against the published abstract | Rewritten, journal version cited (record step 27) |
| 9 | Gravity estimate with no benchmark | Could not be judged | Team review | BACI robustness, class estimate, Feyrer (record step 25) |
| 10 | Case study proposed a test but did not run it | No evidence for the verdict | Self-assessment against the rubric | Difference in differences with event study (record step 27) |
| 11 | Heckscher Ohlin discussed only in words | No test | Self-assessment against the rubric | Cross-country regression, weak fit reported (record step 27) |
| 12 | Text of about 9,000 words with repeated findings | Redundant | Team review | Cut to about 5,300 words, no content lost (record step 29) |
| 13 | Land area 745.1 km2 | Supplied by a team member; the AI could not find it in an official source | Web check | Kept with a note; source still to confirm (Part 6) |

## 5. Independent verification record

Recomputed from the raw files with separate code on November 12, 2026 (prompt 49). All values matched the site.

| Indicator | Value on site | Rank |
| --- | --- | --- |
| GDP, current US$ | US$573 bn | 26th of 200, 6th of 33 in East Asia and Pacific |
| GDP per person, PPP | 153,161 | 2nd of 195 |
| Trade, % of GDP | 313.3% | 3rd of 172 |
| FDI inflows, % of GDP (average) | 22.1% | |
| FDI inflows, US$ | US$135.1 bn | 6th of 194 |
| Logistics Performance Index | | 1st of 138 |
| Current account, % of GDP | 17.2% | 6th of 168 |
| Services exports | US$399 bn | 6th of 169 |
| Goods exports | US$601 bn | 11th of 169 |
| Export market concentration (HHI, BACI) | 0.074 | 45th lowest of 208 |
| Foreign value added in exports (TiVA) | 46.1% | |
| Inward FDI stock, % of GDP (UNCTAD) | 389% | 4th of 193 |
| Top export partners (BACI) | Hong Kong SAR 15.5%, China 11.9%, United States 10.6%, Malaysia 10.6% | |

Facts outside the datasets were checked on the web: population 6.21 million and residents 4.23 million (SingStat), and the 2025 election result of 87 of 97 seats with 65.6% of the vote (AP, PBS). When Transparency International's own CPI 2025 results file was downloaded by hand on December 6, its 2012 to 2024 scores were compared with the Our World in Data copy used until then: all 1,947 country and year pairs matched, so the earlier chapters' corruption figures stood, and the chart now runs to 2025 from TI's file alone.

## 6. What still needs a person

The land area of 745.1 km2 needs an official source (SLA or SingStat). The 5 to 15 percent concessionary tax rate described in Chapter 9 needs checking against an EDB or IRAS page, since the EDB PDF could not be read. Each member should rewrite the sections they present in their own words and spot-check five numbers against `data/derived`.

## 7. Member contributions and own prompts

To be filled by each member before submission. Prompts from other tools (ChatGPT, Gemini and so on) go in a file `docs/prompts_<name>.md`, copied from [prompts_TEMPLATE.md](prompts_TEMPLATE.md): the prompt as typed, a rewritten version, and a review table of what was checked, against which source, and what changed.

| Member | Tools used | Sections reviewed | Numbers spot-checked | Own prompt file |
| --- | --- | --- | --- | --- |
| | | | | |
| | | | | |
| | | | | |
