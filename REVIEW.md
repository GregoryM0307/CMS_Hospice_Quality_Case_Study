# Case Study Review & Learning Guide

**Reviewed file:** `CMS_Hospice_Quality_Case_Study.qmd`  
**Scope:** Completeness, domain accuracy, analytical methodology, R/Quarto code quality, and portfolio readiness.  
*(Note: This review documents findings and learning opportunities only—no fixes were implemented. Inline `# REVIEW:` / `<!-- REVIEW: ... -->` comments have been added alongside the relevant lines in `CMS_Hospice_Quality_Case_Study.qmd` so you can work through the fixes yourself.)*

---

## What You Did Well

Before diving into what needs work, there are several strong foundations here worth keeping:

- **Clear analytical structure:** Organizing the case study around the Ask → Prepare → Process → Analyze → Share → Act framework makes the workflow easy for non-technical stakeholders to follow.
- **Responsible analytical framing:** You explicitly call out observational limits, warn against treating a simple unweighted mean as an official CMS composite rating, and avoid causal claims. That instinct is critical in healthcare analytics.
- **Modern R style:** Using the base pipe (`|>`), `janitor::clean_names()`, `str_squish()`, `tibble()`, and `knitr::kable()` shows good familiarity with clean tidyverse patterns.
- **Reproducible mindset:** Designing the report in Quarto (`.qmd`) with `code-fold: true` and a table of contents is a great choice for a data analytics portfolio.

---

## 1. Critical Finding: Dataset vs. Domain Mismatch

### The Issue
- **Where:** Lines 2, 20–22, 60–64, 70–74, 436–437
- **What's wrong:** The report is framed as a **CMS Hospice Quality of Care** case study and cites **CMS Hospice – Provider Data** (`https://data.cms.gov/provider-data/dataset/252m-zfp9`), referencing Hospice providers and CMS Certification Numbers (CCNs). However, the actual dataset loaded in the code (`tidyr::cms_patient_experience`, line 101) is **not Hospice data**.
- **What `tidyr::cms_patient_experience` actually is:** It is a small sample from CMS's **Physician Compare / Doctors & Clinicians – Patient Experience** data (CAHPS for MIPS survey measures for medical group practices).
  - `org_pac_id` is a **PECOS Associate Control (PAC) ID** (used for physician groups and clinicians in PECOS), not a Hospice CCN.
  - `org_nm` contains medical groups and physician practices, not hospice organizations.
  - `measure_cd` contains `CAHPS_GRP_*` codes (group-practice patient experience measures such as timely care, provider communication, and office staff courtesy), not Hospice Quality Reporting Program (HQRP) or CAHPS Hospice Survey measures.

### Why This Matters
In real-world healthcare analytics, **data provenance** is foundational. Presenting physician-group CAHPS survey data as "Hospice quality of care" invalidates the business problem, stakeholder list, official source link, and domain recommendations—even if every line of R code runs cleanly. Always inspect actual rows, distinct values (`unique(df$measure_cd)`, `head(df$org_nm)`), and the dataset's official metadata before writing the narrative.

### How to Approach the Fix (Choose One Path)
1. **Keep the Hospice topic:** Download the real **CMS Hospice – Provider Data** CSV from `data.cms.gov` (dataset `252m-zfp9`) or the **CAHPS Hospice Survey** data, save a documented snapshot (or fetch via URL/API with a recorded retrieval date), and update the column mappings (`CCN`, `Facility Name`, `State`, `Measure Code`, `Score`, `Footnote`, etc.).
2. **Keep `tidyr::cms_patient_experience`:** Reframe the entire case study accurately around **CMS Patient Experience for Medical Group Practices (CAHPS for MIPS / Physician Compare)**, update the official CMS source link, and explain what `org_pac_id` and `CAHPS_GRP_*` represent.

---

## 2. Completeness Gaps (Report & Repository)

Right now, the repository looks like an **unrendered template** rather than a finished portfolio piece.

### 2.1 Unfilled Findings & Leftover Template Instructions
- **Where:** Lines 376–389 (Section 8) and Line 441
- **What's missing:**
  - Section 8 (`Findings: Generate Evidence, Not Assumptions`) contains an **unchecked to-do list** (`- [ ] Report the original and cleaned record counts...`) instead of actual findings.
  - The **Executive Summary** (lines 18–22) describes what the project *intends* to do, rather than summarizing what you actually found.
  - Line 441 still reads *"To render the report, save this file as `CMS_Hospice_Quality_Case_Study.qmd`, open it in RStudio, and select Render."* This reads like instructions written *for* the author rather than text written *by* the author for readers.
  - Line 4 uses a generic placeholder (`author: "Healthcare Data Analytics Portfolio"`) instead of your name.
- **Learning tip (Quarto inline R code):** Instead of leaving placeholders or hand-typing numbers after rendering, Quarto supports inline R expressions like `` `r nrow(cms_raw)` `` or `` `r overall_summary$providers` `` directly inside prose. That way, your written findings are guaranteed to match your calculated tables and charts automatically.

### 2.2 Research Question #3 Is Only Half-Answered in Code
- **Where:** Line 45 vs. Lines 249–263 and 334–360
- **What's missing:** Research Question #3 asks: *"Which providers have the highest **and lowest** average rates across their available measures?"*
  - Line 261 only prints `head(provider_summary, 15)` (the top 15). It never displays the **lowest** providers (`tail()` or `slice_min()`).
  - Chart 4 (lines 334–360) also only plots the 10 *highest* providers for a single measure.
- **Why this matters:** Always audit your final outputs against every research question and success criterion you set in Section 1. Unanswered questions stand out immediately to hiring managers and stakeholders.

### 2.3 Missing Repository & Portfolio Essentials
- **Where:** Repository root (currently only contains `CMS_Hospice_Quality_Case_Study.qmd`)
- **What's missing:**
  - **`README.md`:** Section 11 (lines 425, 430–433) recommends a README and even drafts a summary *inside* the `.qmd`, but there is no `README.md` in the repository. Without one, GitHub visitors see a bare file listing.
  - **Rendered output:** There is no rendered `.html` (or GitHub Pages link) showing that the Quarto document actually compiles and renders cleanly.
  - **`.gitignore`:** Rendering Quarto/R projects locally creates `.Rproj.user/`, `*_files/`, `.quarto/`, etc. Adding a standard R/Quarto `.gitignore` prevents build artifacts from cluttering future commits.
  - **Environment / reproducibility info:** Consider adding a `sessionInfo()` chunk (e.g., inside a collapsed appendix) or using `renv` (`renv.lock`) so others know which R and package versions produced your results.
  - **Line endings:** `CMS_Hospice_Quality_Case_Study.qmd` uses Windows CRLF (`\r\n`) line endings. Standardizing to Unix LF (`\n`) (or adding a `.gitattributes` file) avoids noisy diffs across operating systems.

---

## 3. Code & Technical Flaws in `CMS_Hospice_Quality_Case_Study.qmd`

### 3.1 Double Section Numbering in Quarto Output
- **Where:** Line 11 (`number-sections: true`) + all `# 1. ...` through `# 12. ...` headings
- **The bug:** Because `number-sections: true` tells Quarto to auto-number every heading, your manual numbers get prefixed with Quarto's automatic numbers—and shifted by one because `# Executive Summary` becomes `1`:
  - `# Executive Summary` → renders as **`1 Executive Summary`**
  - `# 1. Ask: Business Task` → renders as **`2 1. Ask: Business Task`**
  - `# 12. Reproducibility and Source` → renders as **`13 12. Reproducibility and Source`**
- **Lesson:** Always render and visually inspect your Quarto HTML before committing. To fix this, either remove `number-sections: true`, or remove the manual `1.`–`12.` prefixes and add `{.unnumbered}` to `# Executive Summary`.

### 3.2 Silent Coercion Hides Non-Numeric / Corrupt Values
- **Where:** Lines 120, 131–140, 153–158
- **The bug:**
  ```r
  prf_rate = suppressWarnings(as.numeric(prf_rate))
  ```
  Because `missing_summary` (line 131) runs *after* `suppressWarnings(as.numeric(prf_rate))`, any non-numeric strings (such as `"Not Available"`, `"N/A"`, `"*"`, or `"--"`, which are very common in raw CMS files) are silently turned into `NA`. You can no longer tell the difference between **originally missing** values and **parse failures**.
- **Lesson:** Before coercing a character/raw column to numeric, check for values that are non-`NA` in the raw data but become `NA` after `as.numeric()`, and inspect their distinct values. In real CMS data, those strings often correspond to important footnote codes (e.g., sample size too small to report).

### 3.3 Inconsistent Handling of Blank Strings (`""`) vs. `NA`
- **Where:** Lines 116–121, 131–140, 178–186
- **The bug:**
  - `str_squish()` turns whitespace-only strings (`"   "`) into `""`, not `NA`.
  - `missing_summary` (lines 131–140) only counts `is.na(x)`, so blank strings are reported as **0 missing**.
  - Yet `cms_analysis` (lines 180–182) filters out `org_pac_id != ""`, `org_nm != ""`, and `measure_cd != ""`—meaning rows could be dropped without ever showing up in `missing_summary`.
  - Also, `org_pac_id` (line 116) is not passed through `str_squish()` like the other character columns, and `measure_title` is never checked for `NA` or `""` even though it's used in `group_by()` and plot labels.
- **Lesson:** Standardize empty/whitespace strings to `NA` upfront (e.g., `mutate(across(where(is.character), ~ na_if(str_squish(.x), "")))`) *before* running data-quality checks so your audit and your filter use the exact same definition of "missing."

### 3.4 Cleaning Summary Doesn't Explain *Why* Rows Were Dropped
- **Where:** Lines 178–195
- **The issue:** `cleaning_summary` only reports total rows before and after cleaning. If rows are removed, the reader cannot tell how many were lost to missing rates vs. missing IDs vs. out-of-range rates vs. exact duplicates.
- **Lesson:** Build a step-by-step **data attrition table** (rows remaining after each rule, or counts per exclusion reason) so every dropped record is traceable.

### 3.5 Unnecessary (and Risky) `left_join()` in Chart 2
- **Where:** Lines 295–301
- **The bug:**
  ```r
  distribution_data <- cms_analysis |>
    left_join(
      measure_summary |> select(measure_cd, measure_title),
      by = "measure_cd",
      suffix = c("", "_summary")
    ) |>
    mutate(measure_label = str_trunc(measure_title, 50))
  ```
  `cms_analysis` **already contains `measure_title`**, and `measure_title_summary` is never even used! Worse, if a `measure_cd` ever had two slightly different `measure_title` strings in `measure_summary`, this join would silently perform a **many-to-many join (row fan-out)**, duplicating observations and distorting the boxplots.
- **Lesson:** Avoid joining a summary table back to detail rows for a column you already have. Whenever you *do* perform a join in `dplyr`, pass `relationship = "many-to-one"` (or `"one-to-one"`) so unexpected key duplicates fail loudly instead of silently multiplying rows.

### 3.6 Label Truncation Can Cause Silent Bar Stacking / Category Collisions
- **Where:** Lines 274, 301, 347
- **The bug:** Truncating `measure_title` (`str_trunc(..., 50)` / `65`) or `org_nm` (`str_trunc(..., 45)`) and then mapping the truncated text directly to `x = reorder(label, ...)` creates a subtle bug: if two distinct providers or measures share the same first 45–65 characters (or two organizations share the same `org_nm` with different `org_pac_id`s), `ggplot2` merges them into the **same axis category**. In `geom_col()`, their bars silently **stack on top of each other** (potentially exceeding 100% and getting clipped by `limits = c(0, 100)`).
- **Lesson:**
  - Prefer `stringr::str_wrap(label, width = 35)` over `str_trunc()` so full titles remain readable without losing distinguishing endings.
  - Pair labels with their unique code/ID (or factor by `org_pac_id` / `measure_cd` and supply display labels via `scale_x_discrete(labels = ...)`).

### 3.7 Tie-Breaking & Duplicate Handling in Chart 4 and Deduplication
- **Where:** Lines 163–169, 186, 337–347
- **The issues:**
  1. **Unchecked post-dedup duplicates:** Lines 163–169 check for duplicate `(org_pac_id, measure_cd)` pairs in `cms_clean`, and line 186 calls `distinct()` (which only removes *exact* duplicates across all 5 columns). If a provider-measure pair had two *different* `prf_rate` values, both rows survive into `cms_analysis`, get double-counted in `measure_summary`, and get silently averaged in Chart 4 (line 344: `summarise(rate = mean(prf_rate))`). You should verify whether `(org_pac_id, measure_cd)` is unique in `cms_analysis`.
  2. **Arbitrary tie-breaking:** Line 339 (`slice_head(n = 1)`) picks one "most common" measure arbitrarily if multiple measures have the same row count, and line 345 (`slice_max(rate, n = 10, with_ties = FALSE)`) arbitrarily drops tied top-performing providers based on row order. If ties exist, either keep ties (`with_ties = TRUE`) or explicitly note how ties were handled.

### 3.8 Minor R / Quarto Code Polish
- **Redundant package loading (lines 84, 90–91):** `library(tidyverse)` already loads `tidyr`. You don't need a separate `library(tidyr)` or `"tidyr"` in `install.packages()`.
- **`DT::datatable()` formatting & target table (lines 367–373):**
  - `DT::datatable()` does not automatically round numeric columns like `knitr::kable(..., digits = 2)` does, so `mean_rate` and `sd_rate` will show unformatted floating-point decimals unless you use `DT::formatRound()` or `round()`.
  - `measure_summary` only has a handful of rows (6 measures in `cms_patient_experience`), so pagination (`pageLength = 10`) and search filters aren't very useful there. Putting `DT::datatable()` on `provider_summary` (which has dozens of rows) would add much more value for the reader!
- **Axis limits in `ggplot2` (lines 281, 308, 353):** Using `limits = c(0, 100)` inside `scale_y_continuous()` removes out-of-range points *before* statistical layers (like `geom_boxplot()`) compute summaries. Using `coord_cartesian(ylim = c(0, 100))` (or `coord_flip(ylim = c(0, 100))`) zooms the viewport without altering underlying statistics.

---

## 4. Analytical & Methodology Suggestions (Leveling Up)

These aren't bugs, but addressing them will make your analysis much stronger for a healthcare analytics portfolio:

1. **Enforce your own "compare like with like" rule in `provider_summary` (lines 249–265):**
   - Line 265 wisely states: *"Only compare providers with similar measure coverage."* Yet the table right above it ranks all providers together regardless of `measures_available`.
   - **Idea:** First check the distribution of `measures_available` across providers (`count(provider_summary, measures_available)`). If coverage varies, either filter comparisons to providers reporting all (or at least $k$) measures, or compute **within-measure z-scores / percentile ranks** before averaging so a provider isn't penalized or boosted just for reporting harder/easier measures.
2. **Add IQR alongside Median/SD (lines 224–236):**
   - Percentage rates near 80%–100% are often left-skewed. Including `iqr_rate = IQR(prf_rate)` (or `q25` and `q75`) in `measure_summary` directly connects the summary table to the boxplots in Chart 2.
3. **Show sample size and individual points on Chart 2 (lines 303–314):**
   - Boxplots alone hide how many observations sit behind each box and whether a distribution is bimodal. Overlaying semi-transparent points (`geom_jitter(alpha = 0.35, width = 0.15)`) or annotating `n` on each measure label makes the chart much more informative.
4. **Facet Chart 3 by measure (lines 321–330):**
   - Pooling all measures into one histogram mixes apples and oranges (as you noted on line 242). Adding `facet_wrap(~ measure_cd)` (or plotting density ridges by measure) turns Chart 3 into a genuinely useful distribution comparison.
5. **Check ID-to-Name integrity (`org_pac_id` ↔ `org_nm`):**
   - In CMS data, checking whether one `org_pac_id` maps to multiple `org_nm` spellings (or multiple `org_pac_id`s share one `org_nm`) is a realistic healthcare data-engineering check worth including in Section 4.

---

## Suggested Action Checklist

Work through these in order—tackling #1 and #2 first will have the biggest impact:

- [ ] **Resolve the dataset/domain mismatch:** Either switch to real CMS Hospice Provider Data (`252m-zfp9`) or reframe the case study around CMS Physician Compare / CAHPS for MIPS patient experience data.
- [ ] **Render the Quarto report locally** and fix the double section numbering (`number-sections: true` vs. manual `# 1.`–`# 12.` prefixes).
- [ ] **Complete Section 8 (Findings) and the Executive Summary** using actual rendered results (ideally with Quarto inline R code), and remove template instructions (lines 376–389, 441) and placeholder author text (line 4).
- [ ] **Answer Research Question #3 completely** by showing both highest *and* lowest providers (with comparable measure coverage).
- [ ] **Harden data-quality checks:** Detect numeric parse failures before `as.numeric()`, standardize blank strings to `NA` before counting missingness, add a per-rule cleaning attrition table, and verify `(org_pac_id, measure_cd)` uniqueness after deduplication.
- [ ] **Fix chart/table edge cases:** Remove the redundant `left_join()` in Chart 2, replace `str_trunc()` with `str_wrap()` + unique keys, address tie handling in Chart 4, and round/target `DT::datatable()` on `provider_summary`.
- [ ] **Polish the repository:** Add a `README.md`, `.gitignore`, rendered HTML (or GitHub Pages), `sessionInfo()` / `renv.lock`, and normalize line endings to LF.
