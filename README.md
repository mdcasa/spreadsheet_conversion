# YCL Library Stats Conversion Project

## Overview

This project standardizes historical York County Library (YCL) annual statistics files — going back to 2016 — into a single, consistent format for analysis and reporting.

The **target format** is defined by `statsonly423.xlsx`, which uses one row per branch per month with standardized column names. All legacy files are converted to match this layout exactly.

---

## The Problem

Historical annual stats were stored as **comparison reports** in `.xls` files (e.g., `2324_Annual_Stats.xls`). These files used a wide, human-readable layout:

- Each sheet covered a different category (Door Count, Circulation, WiFi, etc.)
- Data was organized with **branches as rows** and **months as columns**
- Multiple years were stacked vertically on the same sheet for year-over-year comparison
- WiFi data was split into separate per-branch sheets

This format is great for a printed report but impossible to query, chart, or analyze consistently across years.

---

## The Solution

**`convert_annual_stats.py`** reads any legacy Annual Stats `.xls` file and outputs a clean `.xlsx` that matches the `statsonly423.xlsx` format — same columns, same order, same branch names, same Month Num convention.

### Output Format (matches `statsonly423.xlsx`)

Each output file has one sheet called `Branch Stats` with **one row per branch per month**:

| Column | Description |
|---|---|
| `Month Num` | Calendar month number (January = 1, July = 7) |
| `Month` | Month name |
| `BRANCH` | Canonical branch name (see Branch Names below) |
| `Year` | Calendar year for that month |
| `New Library Card Registrations, Adult (includes YA)` | New adult/YA cards issued |
| `Gate Count` | Door/visitor count |
| `PC Reservations` | Public computer reservations |
| `WiFi - Unique Sessions` | WiFi unique sessions |
| `External Party Library Room Use` | Outside group meeting room use |
| `Total Branch Circulation` | Total items circulated |
| `Hotspots Circulation` | Hotspot device checkouts |
| `ILL - Sent (Main ONLY)` | Interlibrary loans sent (Main branch) |
| `ILL - Received (Main ONLY)` | Interlibrary loans received (Main branch) |
| `ICLs - Sent (MAIN ONLY)` | ICL items sent |
| `ICLs - Received (MAIN ONLY)` | ICL items received |
| `Locker Circulation` | Locker checkout count |
| `Total Prints per Month` | Total print jobs |
| *(+ programming, training, outreach columns)* | Added in later years |

### Canonical Branch Names

The script normalizes all legacy branch name variations to these standard names:

| Canonical Name | Legacy Variations |
|---|---|
| `ROCK HILL` | Rock Hill |
| `CLOVER` | Clover |
| `FORT MILL` | Fort Mill |
| `LAKE WYLIE` | Lake Wylie |
| `YORK` | York |
| `OUTREACH/BOOKMOBILE` | Bookmobile, Bookmobile/Outreach, Outreach |
| `YCL (System Wide)` | Total, System |

---

## How the Script Works

The script reads each sheet of the old `.xls` file and extracts data section by section. It handles two layouts that appear in the legacy files:

**Layout A** — Year label is in the section header row (e.g., `"23-24 Door Count"`). The script scans for this header, reads the month columns, then reads each branch row below it.

**Layout B** — Section header has no year label (e.g., `"ICL Received"`), and the year label (`"23-24"`) appears in the first data row. The script detects this pattern and reads accordingly.

WiFi data is handled separately — the script reads the individual per-branch WiFi sheets (`RH WIFI`, `FM WIFI`, etc.) and sums daily sessions into monthly totals.

### Source Mapping

| Output Column | Source Sheet | Section Header |
|---|---|---|
| Gate Count | p.1 | `23-24 Door Count (including curbside)` |
| New Library Card Registrations, Adult | p.1 | `23-24 New Library Cards` |
| PC Reservations | p.1 | `23-24 PC Reservations` |
| WiFi - Unique Sessions | RH/FM/YK/CL/LW WIFI sheets | Daily session rows, summed by month |
| Hotspots Circulation | p.1 | `23-24 Hotspot Circulations` |
| External Party Room Use | p.1 | `23-24 Outside usage of meeting rooms` |
| Total Branch Circulation | p.2 | `ALL Circs` block |
| ICLs - Received | p.2 | `ICL Received` |
| ICLs - Sent | p.2 | `ICL Sent` |
| ILL - Received | p.1 | `23-24 Interlibrary Loans` → Borrowed row |
| ILL - Sent | p.1 | `23-24 Interlibrary Loans` → Loaned row |
| Locker Circulation | p.2 | `LOCKER Check outs` |

### Columns That Will Be Zero for Older Files

Some columns in the `statsonly` format reflect metrics that were not tracked (or tracked differently) in earlier years. These will be present but zero in converted files from earlier fiscal years:

- Programming breakdowns (ONSITE / OFFSITE / VIRTUAL sessions and attendance by age group)
- Training hours and staff count
- Passive programming participants
- Curbside
- Juvenile card registrations
- Prints per month

This is expected and correct — the columns are still present so all files have identical structure.

---

## Usage

### Requirements

```bash
pip install pandas xlrd openpyxl
```

### Convert a single file

```bash
python convert_annual_stats.py --input "2324_Annual_Stats.xls" --year 2024
```

The `--year` flag is the **calendar year the fiscal year ends in**. YCL's fiscal year runs July–June, so:

| File | `--year` value |
|---|---|
| `1617_Annual_Stats.xls` | `2017` |
| `1718_Annual_Stats.xls` | `2018` |
| `1819_Annual_Stats.xls` | `2019` |
| `1920_Annual_Stats.xls` | `2020` |
| `2021_Annual_Stats.xls` | `2021` |
| `2122_Annual_Stats.xls` | `2022` |
| `2223_Annual_Stats.xls` | `2023` |
| `2324_Annual_Stats.xls` | `2024` |

### Validate against the reference format

```bash
python convert_annual_stats.py --input "2324_Annual_Stats.xls" --year 2024 --validate statsonly423.xlsx
```

This prints a validation summary showing: row/column counts, branches found, months found, any columns that are all zeros, and whether the column structure exactly matches the reference file.

### Convert all files in batch (bash)

```bash
for year in 2017 2018 2019 2020 2021 2022 2023 2024; do
  python convert_annual_stats.py \
    --input "raw/${year}_Annual_Stats.xls" \
    --year $year \
    --output "converted/converted_${year}.xlsx" \
    --validate reference/statsonly423.xlsx
done
```

---

## Repository Structure

```
ycl-library-stats/
├── README.md                        ← this file
├── convert_annual_stats.py          ← the conversion script
├── raw/                             ← original .xls files (do not edit)
│   ├── 2324_Annual_Stats.xls
│   ├── 2223_Annual_Stats.xls
│   └── ...
├── converted/                       ← output files (generated by script)
│   ├── converted_2024.xlsx
│   ├── converted_2023.xlsx
│   └── ...
└── reference/
    └── statsonly423.xlsx            ← the format template / target layout
```

---

## Notes on Older File Formats

Files from earlier years (2016–2020) may have slightly different sheet names or section headers. The script is built to handle common variations, but if a file fails or produces unexpected zeros, check the following:

1. **Sheet names** — open the `.xls` file and compare sheet names to what the script expects (listed in `build_section_lookup()`). Update the sheet name matching logic if needed.
2. **Section header wording** — if the year label format changed (e.g., `"2016-17"` instead of `"16-17"`), update the `year_label` format string in `convert_annual_stats()`.
3. **New branch locations** — if a branch opened or closed, add it to the `BRANCH_ALIAS` dictionary at the top of the script.

When you make changes for a specific year, add a comment in the script noting which year required the change. This makes it easy to understand the history.

---

## What Goes in Git vs. What Doesn't

| File type | Include in repo? | Notes |
|---|---|---|
| `convert_annual_stats.py` | ✅ Yes | Most important — track every change |
| `README.md` | ✅ Yes | Keep updated as the project evolves |
| `raw/*.xls` | ✅ Yes | Archive of original source files |
| `converted/*.xlsx` | ✅ Yes | The canonical outputs |
| `reference/statsonly423.xlsx` | ✅ Yes | The format template |
| Patron data / PII | ❌ No | Never commit personally identifiable information |

> **Make the repository Private** if any files contain staff emails, patron records, or other sensitive data.

---

*Project built April 2026. Script developed to support YCL statistics standardization initiative.*
