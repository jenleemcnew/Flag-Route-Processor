# Changelog

All notable changes to Flag Route Processor are recorded here, newest first.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/). The project is a single-file
browser app and has no version numbers yet, so entries are grouped by date and commit.

## 2026-12-10

### Added
- **Auto-Renew opt-in**: new optional Auto-Renew column mapping. Opted-in subscribers get a 🔁 AUTO badge,
  an Auto-Renew filter and a count on both the Active and Non-Renewed tabs. The Non-Renewed tab now
  points out opted-in people as the first ones to invoice. Tracking only; no payment changes.

## 2026-06-28

### Added
- **Column mapping screen** (`0591efe`): the processor no longer hardcodes spreadsheet column names.
  After upload, users match their columns to the required fields so different troops' layouts work.
  - Auto-matches common column names.
  - Saves each mapping to localStorage so it only has to be done once per spreadsheet format.
  - "Edit Mapping" button on the dashboard.
  - Added `.claude/launch.json` (local dev launch config).
- **README** (`5fbbb84`): usage instructions and holiday schedule logic.

### Changed
- **README** (`dddd510`): documented route planning, column mapping, and privacy (all processing
  stays local in the browser).
- `flag_route_processor.html` (`0591efe`): reworked data parsing to read from the mapped columns
  instead of fixed headers.

### Initial release (`46000a0`)
- Excel/CSV upload (.xlsm, .xlsx, .csv) parsed entirely in the browser.
- Holiday subscription calculator: 5 consecutive holidays starting with the first holiday after the
  payment date (paying on a holiday starts the next one).
- Dashboard of active subscribers by scout/route with payment status and mismatch warnings when the
  spreadsheet's holidays differ from the calculated dates.
- Non-renewed (expired) subscriber tab for win-back outreach.
- Google Maps route planning per scout, with per-address "posted" checkboxes, progress bar, batching
  at the 10-waypoint limit, and auto-reset after each holiday passes.
- `test_data.xlsx` with 12 dummy subscribers covering edge cases; `.gitignore` for `.DS_Store` and `*.xlsm`.

## How to keep this up to date

Add an entry under a new date heading for every fix, feature or behavior change, including what broke
and how it was fixed, before committing.
