---
name: import-csv
description: 'Bulk-import data into Guava from a CSV/TSV in the web app: medication doses (Med Usage) and 20 other types (blood pressure, temperature, weight, sleep, symptoms, mood, labs, allergies, providers…), or a quick import from a Medisafe, Bearable or Visible export. Can build the CSV from another app''s export first. Use on "import my Medisafe history into Guava", "import these temperature readings", "backfill doses from this spreadsheet".'
license: MIT
compatibility: Claude Code with a browser tool (Claude in Chrome or similar) and the user signed in to guavahealth.com.
---

# Import CSV (web)

Prefer the API for a handful of entries (`log-medication`, `log-health-entry`). Use this for bulk
history. Read `docs/web-app.md` first. **One import has been run by an agent: Lab Results, V 2026-12-06.** Imports write
many records with no API undo: show the user the preview and get a yes.

## Map, V 2026-11-14 (read, not imported)

- `https://guavahealth.com/sources/import` ("Bulk Data Import"): type buttons Activity, Alcohol, Allergy, Blood
  Pressure, Body Temp., Bowel Movement, Energy, Food, Glucose, Journal, Lab Results, Med Usage,
  Mood, Provider, Sexual Activity, Sleep, Symptoms, Water, Weight, Custom Types; quick imports
  **Medisafe**, **Bearable**, **Visible**.
- A type → **Choose File**. .csv / .tsv / .dsv, max 100 MB, header row required. Then a preview where
  you pick columns and units (U).
- **Med Usage** columns: *Date/time Taken*, *Medication Name*, *Quantity* (optional),
  *Timezone* (optional), *Notes* (optional). Guava's example:

  ```csv
  Med Name,Quantity,Taken At
  Tylenol,1,2026-06-28 12:43 AM
  ```

  Use the medication's exact existing name (`guava meds`), or the import creates a new one.
- **Lab Results columns, V 2026-12-06 (a 20-row single-date lab CSV imported and checked):**
  *Date*, *Test Name*, *Value*, *Unit* (optional), *Reference Range* (optional), *LOINC Code*
  (optional), *Timezone* (optional). No flag / abnormal column: Guava works out in/out of range itself
  from the range. Guava's example, long format (one row per result):

  ```csv
  Date,Test Name,Value,Unit,Reference Range
  2026-01-15,LDL Cholesterol,110,mg/dL,<100
  ```

  Wide format also accepted: `Test Name,Reference Range,<date>,<date>…`, one row per test. The unit can
  sit in its own column, in the range (`5-10 mg/dL`), with the value (`110 mg/dL`) or with the test name
  (`HDL Cholesterol (mg/dL)`). Ranges `low-high`, `<x`, `>x`.
  - Preview: every "From your file" select starts **empty**, even with matching header names; set each
    one (they are native `<select>`s). A **Date Format** select offers `yyyy-mm-dd`, `mm/dd/yyyy`,
    `dd/mm/yyyy`; with no Timezone column the browser's timezone is used. **Preview** then shows "Detected
    Labs" (test names, dates, total results; per test: sample value, unit, range); then **Import**.
  - No unit-mapping step appeared. Write units in US style: `10^3/uL` (shown as 10³/uL), `10^6/uL`,
    `g/dL`, `fL`, `pg`, `%`. Convert lab-specific spellings (e.g. `10*3/micl`, `pg/cell`) first.
  - Plain English test names (`Hemoglobin`, `Platelets`, `White Blood Cells (WBC)`, `Neutrophils (absolute)`,
    `RDW`) were matched to Guava's canonical biomarkers ("Platelet Count", "Neutrophil Count", "RDW (CV)").
  - Result page: "Import successful! Total entries imported: 1": results with the same date/time combine
    into one **Lab Result** entry. Guava says an import can be deleted to remove all its entries.
  - Check: `https://guavahealth.com/records` lists "<date> · Lab Result · <test>, <test> and N more";
    `https://guavahealth.com/biomarkers` shows each value with unit, month and In range / out of range.
- Imports are listed under **Data Imports** on `https://guavahealth.com/sources`.

## Steps

1. Get the source file and the profile. If converting another app's export, write the CSV to a
   temp dir with the columns above, and show the user the row count, date range and medication names.
2. Open the profile; check the name at top right.
3. `https://guavahealth.com/sources/import` → type → **Choose File** (file-upload to the hidden input via `find`).
4. In the preview, map columns and units; screenshot it for the user; wait for a yes; import.
5. Check **Data Imports** and a few entries in the app. Report counts.
