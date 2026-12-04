# Week 7 - Remote Work Intelligence (Track A)
Author: Sipho Madlanga | Programme: AnalystLab Africa Experience Lab
Generated 4 December 2026. Any date cells added in Excel should use =TODAY(), not typed dates.

## What this project contains
- data-raw/ ... 2020_rws.csv, 2021_rws.csv (unmodified raw survey files - read-only)
- week7_remote_work_analysis.ipynb ... the analysis + dashboard notebook (run top-to-bottom)
- data-clean/ ... 8 tidy/cleaned tables exported by the notebook:
    responses_union.csv (3,019 rows, comparable questions, composite response_key)
    responses_2020_clean.csv, responses_2021_clean.csv (full cleaned tables)
    column_map_2020.csv, column_map_2021.csv (original question -> short name)
    remote_time_summary.csv, barriers_2021_tidy.csv, time_allocation_tidy.csv
- outputs/ ... dashboard.html (five pages, 18 figures, live dropdown filters)
- docs/ ... deliverables 2, 3, 4, 6, 7 (Word) and screenshots (deliverable 5)

## How to reproduce
1. Open week7_remote_work_analysis.ipynb (Anaconda; Python 3.14, pandas 3.0.3, numpy 2.4.6, Plotly).
2. Set PATH_2020 / PATH_2021 to your local copies of the raw CSVs (first code cell).
3. Restart & Run All. The pre-flight cell (third code cell) validates the raw files
   (1,507 x 73 and 1,512 x 109) and stops with instructions if they are damaged.
4. data-clean/*.csv and outputs/dashboard.html are regenerated. Open dashboard.html
   in any browser - the dropdown filters are live.

## Key decisions & assumptions
- Dashboard built in Python/Plotly; the programme confirmed this is acceptable in
  place of the brief's Power BI .pbix deliverable (1 December 2026).
- All exports go to data-clean/ or outputs/ (auto-created); raw files are never written to.
- Percentage bands standardised to a numeric scale (0 / 5-midpoint / 10-100);
  response_key = year + "-" + Response ID because raw IDs collide across years;
  skip-logic missingness kept as-is (missing = question did not apply);
  "Not a barrier for me" excluded from barrier-trend denominators;
  pay-cut amount converted from proportion to percent.
- Cross-year comparisons use only identically-worded questions (chiefly the
  forward-looking "imagine COVID-19 is cured" preference and the productivity question).

## Validation
- See docs/06_Validation_Evidence.docx: productivity share verified 3 ways (63.9%);
  denominator check (48.6% of answered, not 40.5% of all); year filters (1,507/1,512/3,019);
  hybrid want-more 292 of 921; barrier shares of 15,070 selections; raw-file checksums
  unchanged across the run.

## Known limitations
- Self-reported perceptions; two separate samples (not a panel); different reference
  periods across waves (every chart states its period); NSW Metro/Regional sample of
  remote-capable workers, not nationally representative.

## Data source
NSW Remote Working Survey (2020 & 2021 waves), NSW Treasury, via Data.NSW:
https://data.nsw.gov.au/data/dataset/nsw-remote-working-survey
