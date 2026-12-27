# Changelog — ExcelNext

## v0.3.2 (2026-12-27)

### Added
- **178 core functions** across Math (46), Stats (33), Text (30), Date (23), Info (16), Lookup (12), Logical (11) and Financial (7); function finder categories now include Info and Financial.
- **Validation-ready formulas** — `ISNUMBER`, `MOD`, `ROUND`, `INT`, `AND`, `NOT`, `IFS`, `IFERROR`, `ROW`, `COLUMN` and more now evaluate correctly in real workbooks (fixes `#NAME?` on common calendar/validation formulas).
- **Unknown-function lint** — unsupported functions are named in Explain/lint (`Unsupported function(s): FOO, BAR`), with localized messaging across all 14 languages.
- Function descriptions localized for all 178 functions across 14 languages.

### Fixed
- Percentile/quartile calculations no longer include the percentile argument as a data point.
- Formula text/date pattern formatting refinements.

### Notes
- Still not included: dynamic arrays, `LAMBDA` / `LET`, `OFFSET` / `INDIRECT`, charts, pivot tables, comments, cloud sync or AI features.
- Translations are machine-assisted and not sentence-by-sentence proofread; landscape layout and TalkBack are not yet fully verified.

## v0.3.1 (2026-12-22)

### Fixed
- Function finder: all 49 function descriptions are now localized across all 14 languages (previously English-only), and function search matches localized descriptions as well as English names/descriptions.
- Added localized function finder screenshot.

## v0.3.0 (2026-12-22)

### Added
- **Expanded languages (14 total: FIGS + CJK + extended)** — English, Español, Français, Italiano, Deutsch, 繁體中文, 简体中文, 日本語, 한국어, Português, Русский, العربية, हिन्दी, Tiếng Việt.
- More → Language picker now uses a 4-column grid; selection applies immediately and persists across restarts.
- Full UI localization for all 14 languages (workspace, Home, sheets, Explain/lint, Versions, Functions, status messages, explain diagnostics).
- XLOOKUP: lookup_array / return_array dimension mismatch now returns #VALUE! even when the lookup value is missing (no skip to if_not_found), plus a static Explain lint warning showing both ranges/dimensions.

## v0.2.0 (2026-12-22)

### Added
- **Multilingual UI** — in-app language picker in More → Language with 6 languages: English, 繁體中文, 简体中文, 日本語, 한국어, Español. Selection applies immediately and persists across restarts.
- Localized workspace, Home, Format / Sort & Filter / Find / More / Sheets sheets, Explain + lint steps, Version history, Functions screen and status messages.
- New emerald language settings preview screenshot.

## v0.1.0 (Release 2026-12-22)

### Core spreadsheet
- Virtualized 1,048,576 × 16,384 grid with selection, edit, formula bar, autocomplete and Cancel/Enter actions.
- Formula engine with 49 core functions (math, stats, lookup, text, logical, date), cross-sheet references/ranges, errors and circular-reference detection.
- Multi-sheet tabs (add / switch / rename / delete).
- Formatting: bold, italic, underline, alignment, number formats (General, fixed 2dp, percent, currency, Date `yyyy-MM-dd`), font sizes, text color, fill, borders.
- Sort & Filter: multi-column priority sort, text/numeric filter with sparse scan across all used rows.
- Find & Replace, freeze panes, undo/redo (100 levels), copy/cut/paste.
- `.xlsx` and CSV import/export through Android SAF, with multi-sheet, formulas + cached values, styles and frozen panes.
- Local persistence, recent file and local version snapshots.

### Beyond basic spreadsheet
- Step-by-step formula explain and lint, including volatile-function warnings.
- Local version history with snapshot timeline, side-by-side diff (Cell / Snapshot / Current) and safe restore.
- Offline zero-sign-in design with no `INTERNET` permission.
- Light / dark theme with high-contrast dark selected cell.
- Function finder with search, categories, syntax hints and formula insertion.

### Visuals & platform
- Emerald Ledger visual direction, adaptive app icon, custom illustrations and feature icons.
- Vector toolbar/top-bar icons.
- Edge-to-edge safe insets for modern Android status/navigation bars.
- R8 minified and resource-shrunk release build (~2.5 MB).

### Known limitations
- Only `.xlsx` and CSV files are supported (no `.xls`, `.xlsb` or ODS).
- No charts, pivot tables, comments, cloud sync or AI features in this version.
- Landscape layout and accessibility (TalkBack) are not yet fully verified.
