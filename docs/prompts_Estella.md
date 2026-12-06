# Prompts: Estella (member A)

My own prompts for the sections I am responsible for (Chapter 2, Chapter 5, parts of Chapter 9 and the conclusion), recorded from December 6, 2026. Earlier prompts that built the repository are in [prompt_record.md](prompt_record.md). I wrote my prompts in Chinese; the "as typed" text below is my English translation of them, kept as close to the original wording as I could.

How the reviews were done: I rewrote my sections in my own words, then asked Claude Code to compare my text with the numbers in `data/derived/ch02.json` and the published source files. In each review table, the second column says what was compared and with what. Where Claude Code made the comparison, I read it and decided what to change. Checks that I still have to repeat myself, by opening the source, are marked "still to confirm".

## 1. Replacing the corruption index with Transparency International's own file

**Tool and date:** Claude Code (Claude Opus 5.5), December 6, 2026

**Prompt (as typed, translated):**

```text
Data quality, the corruption perceptions index part: what do you need, and how should I search for it? I am A.
```

Then, after downloading the file by hand from transparency.org in a browser:

```text
This one. [CPI2025_Results.xlsx attached]
```

**Prompt (rewritten, if you would write it differently now):**

```text
ROLE                 Data assistant for a course project on Singapore's economy
CONTEXT (read first) scripts/ch02_macro.py (section 2.6), data/SOURCES.md, text/ch02_macro.md, text/appendix.md
OBJECTIVE            Replace the republished 2012 to 2024 CPI series with Transparency International's own 2025
                     results file (data quality criterion, 25%)
STEPS                1. Read CPI2025_Results.xlsx from data/raw/manual/
                     2. Compare its 2012 to 2024 scores with the series used so far and report any difference
                     3. Recompute Singapore's 2025 global and East Asia and Pacific ranks
                     4. Redraw the chart and update the text, appendix and source log
DATA AND SOURCES     Transparency International, CPI 2025, downloaded by hand on December 6, 2026
CONSTRAINTS          Every number in the text must come from data/derived; no other source for the CPI
VERIFICATION         Report how many country-year scores were compared and how many differ
CRITICAL REVIEW      Say how precise the rank is, using the confidence intervals in the file
DELIVERABLES         Updated script, chart, ch02.json, text, appendix row and SOURCES.md row
DONE WHEN            The site shows 2025 CPI data with TI's file as the only source
```

**Review:**

| What the AI said or produced | What was checked, and against which source | Result | What changed in the site |
| --- | --- | --- | --- |
| Singapore scores 84 in 2025, 3rd of 180, 1st of 23 in East Asia and the Pacific | Claude Code read the "CPI2025" sheet of TI's file; still to confirm by opening the file myself | Correct | Chart, rank table and text updated to 2025 |
| The 2012 to 2024 scores used before matched TI's file | Claude Code compared all 1,947 country and year pairs in both files | Correct, no differences | Old copy removed; TI's file is now the only source |
| The 3rd place is not statistically firm | TI's confidence intervals in the same sheet: Singapore 81.5 to 86.5, Finland 85.0 to 91.0, New Zealand 77.7 to 84.3 | Correct (overlapping intervals) | One sentence added in the Chapter 2 "More" section |

**What I learned:** A rank is only as precise as the score behind it. TI publishes an interval for each score, and Singapore's overlaps both neighbours', so "3rd" should be read as "among the top few".

## 2. Rewriting "How big and how rich is it?" (Chapter 2)

**Tool and date:** Claude Code (Claude Opus 5.5), December 6, 2026

**Prompt (as typed):** I pasted my rewritten section with the line "Chapter 2 rewrite:" and asked for it to be checked. After the review I wrote "OK, write it in".

**Prompt (rewritten, if you would write it differently now):**

```text
ROLE                 Reviewer of an economics text written by a student
CONTEXT (read first) text/ch02_macro.md (current version), data/derived/ch02.json, figures/ch02_gini.png data
OBJECTIVE            Check my rewrite of "How big and how rich is it?" before it replaces the current text
STEPS                1. Check every number against ch02.json
                     2. Flag any claim that no number in the section supports
                     3. Flag words that misname a measure
                     4. Keep the bold answer sentence, figure line and "More" block unchanged
CONSTRAINTS          Writing rules in CLAUDE.md (no dashes, connected paragraphs); no longer than now
VERIFICATION         List each number with its value in ch02.json
CRITICAL REVIEW      Say which claims are causal and whether the data support them
DELIVERABLES         A list of problems and a corrected version that keeps my wording where possible
DONE WHEN            Every number matches and every claim has data behind it
```

**Review:**

| What the AI said or produced | What was checked, and against which source | Result | What changed in the site |
| --- | --- | --- | --- |
| "Inequality is high for a rich country" (sentence in the earlier AI draft, kept in my first rewrite) | Whether the section or ch02.json gives any Gini figure for other rich countries | No supporting number; the claim was dropped | Replaced by the size of redistribution: taxes and transfers lowered the Gini by 0.041 in 2004 and 0.067 in 2025 |
| My wording "steadily narrowing" | The yearly series from SingStat table 17892 (after taxes and transfers): 0.419 in 2004, 0.439 in 2007, 0.432 in 2012, 0.359 in 2025 | Not supported: the series rose before 2012 | Now says most of the fall came after 2012 |
| My wording "wealth gap" | The Gini here is computed on employment income | Wrong measure named | Now "income inequality" |
| My wording "purchasing power per person" and "second richest" without a measure | ch02.json: GDP per person at PPP is 2nd of 195; in current US dollars it is 8th of 200 | Imprecise | Now "GDP per person at purchasing power parity" |
| GDP $115bn to $573bn, 43rd to 26th, 9th to 6th of 33, growth 5.0% (41st of 193), $153,161, nearly four times Malaysia | ch02.json; Malaysia's value is $38,836 (ratio 3.94) | Correct | Kept |

**What I learned:** My first rewrite read well but kept an unsupported claim from the draft and added a new one ("steadily"). Checking the yearly series, and the before and after transfer gap, turned a vague statement into a measured one.

## 3. Rewriting "How good are its institutions?" (Chapter 2)

**Tool and date:** Claude Code (Claude Opus 5.5), December 6, 2026

**Prompt (as typed):** I pasted my rewritten section and asked for the same check as in entry 2. After the review I wrote "Write it in".

**Prompt (rewritten):** As in entry 2, with `data/derived/ch02_rank_table.md` and `text/ch04_rca.md` added to the context, so that ranks and chapter cross references can be checked.

**Review:**

| What the AI said or produced | What was checked, and against which source | Result | What changed in the site |
| --- | --- | --- | --- |
| "a connection Chapter 3 explores" (from the earlier AI draft, kept in my rewrite) | The chapter texts: the Nunn (2007) test is in Chapter 4, "The Nunn test" in ch04_rca.md | Wrong chapter | Now says Chapter 4 tests the pattern |
| My wording: good contract enforcement "naturally attracts higher-value global trade" | Nunn (2007), the Module 9 reading: countries with better contract enforcement specialise in industries that rely on relationship-specific inputs. Claude Code gave this summary; still to confirm against the paper myself | Imprecise, and "naturally" was not supported | Now describes specialisation in contract intensive industries |
| "4th for controlling corruption" in a sentence that said "out of 205 economies" | ch02_rank_table.md: control of corruption is 4th of 207 | Wrong denominator | Now "4th of 207" |
| My wording "remarkably frictionless" | ch02.json, B-READY topics: Singapore is 65th of 100 on labour regulation | Overstated | Sentence removed; the bold lead "almost nowhere is easier" stays |
| 1st of 205 (government effectiveness, regulatory quality), 111th of 203 (voice and accountability), 1st of 138 (logistics), 2nd of 190 (Doing Business 2020), 1st of 100 (B-READY operational efficiency) | ch02_rank_table.md | Correct | Kept; the logistics year (2022) was added |

**What I learned:** Two of the problems came from the AI draft and survived my rewrite because the sentences sounded right. Cross references and denominators need checking as carefully as the numbers themselves.
