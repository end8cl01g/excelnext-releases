# ExcelNext

> Offline-first spreadsheet for Android — fast, private, explainable, and built to go one step beyond basic mobile Excel.

![ExcelNext workspace](screenshots/workspace.png)

## Highlights

- **Offline & zero sign-in** — no account, no cloud, no `INTERNET` permission; all files stay in private app storage.
- **Core spreadsheet** — virtual grid (1,048,576 × 16,384), selection/edit, formula bar with autocomplete, **178 core functions** across 9 categories (All, Math, Stats, Lookup, Text, Logical, Date, Info, Financial), cross-sheet references, date functions, errors and circular-reference detection.
- **Formatting** — bold / italic / underline / alignment / number formats incl. Date (`yyyy-MM-dd`) and **Time (`h:mm`, e.g. `16:20`)** / font size / text color / fill / borders.
- **Data tools** — multi-column priority sort, filter (no 10k cap), find & replace, freeze panes, undo/redo (100 levels), copy/cut/paste.
- **Files** — open/import and save/export `.xlsx` and CSV via Android SAF; multi-sheet workbooks; local recent and snapshots.
- **Beyond the basics** — step-by-step formula explain + lint (incl. volatile-function warnings and localized unsupported-function names), local version history with side-by-side diff and restore, dark theme, function finder.
- **Validation-ready formulas** — `ISNUMBER`, `MOD`, `ROUND`, `INT`, `AND`, `NOT`, `IFS`, `IFERROR`, `ROW`, `COLUMN` and more work in real workbooks.
- **Visual identity** — *Emerald Ledger* design system with custom icons, illustrations and adaptive app icon.
- **14 languages (FIGS + CJK + extended)** — switch in-app from More → Language: English, Español, Français, Italiano, Deutsch, 繁體中文, 简体中文, 日本語, 한국어, Português, Русский, العربية, हिन्दी, Tiếng Việt (saved across restarts). Function descriptions and function search are localized too.

## Screenshots

| Home (empty state) | Formula explain |
| --- | --- |
| ![Home](screenshots/home-empty.png) | ![Explain](screenshots/explain.png) |

| Validation formula | Step-by-step explain |
| --- | --- |
| ![Validation formula](screenshots/validation-formula.png) | ![Explain steps](screenshots/explain-steps.png) |

| Validation message | Unknown-function lint |
| --- | --- |
| ![Validation message](screenshots/validation-message.png) | ![Unknown-function lint](screenshots/unknown-function-lint.png) |

| Unknown-function lint (zh-TW) | Version history |
| --- | --- |
| ![Unknown-function lint zh-TW](screenshots/unknown-function-lint-zh-tw.png) | ![Versions](screenshots/versions.png) |

| Dark theme | Format sheet |
| --- | --- |
| ![Dark theme](screenshots/dark-theme.png) | ![Format](screenshots/format-sheet.png) |

| Sort & Filter | Function finder |
| --- | --- |
| ![Sort & Filter](screenshots/sort-filter.png) | ![Functions](screenshots/function-finder.png) |

| Time format — before | Time format — applied |
| --- | --- |
| ![Time format before](screenshots/time-format-before.png) | ![Time format applied](screenshots/time-format-applied.png) |

| Time format after XLSX re-import | Function descriptions (zh-TW) |
| --- | --- |
| ![Time format reimported](screenshots/time-format-reimported.png) | ![Functions zh-TW](screenshots/functions-zh-tw.png) |

| Language settings | Functions (zh-TW) |
| --- | --- |
| ![Language settings](screenshots/language.png) | ![Functions zh-TW](screenshots/functions-zh-tw.png) |

| Design concept | Design components |
| --- | --- |
| ![Design concept](screenshots/design-concept.jpg) | ![Design components](screenshots/design-components.jpg) |

## Download & install

- GitHub Releases: <https://github.com/end8cl01g/excelnext-releases/releases/latest>
- APK: `ExcelNext-0.3.3-r8.apk` (3.0 MB, R8-minified release build, Android 13+ / API 33+)
- Package: `app.excelnext`
- Checksum: see `SHA256SUMS.txt`

**Sideload from a phone**: download the APK, allow installation from unknown sources for your browser/file manager, then open the file.

**ADB**:
```bash
adb install -r ExcelNext-0.3.3-r8.apk
```

> The APK is a release R8 build signed with an Android debug certificate for easy sideload/testing. A future production build will use a dedicated release certificate.

## Privacy

- No login, no telemetry, no network permission.
- Workbooks and version snapshots are stored only in the app's private storage.
- Import/export uses the system file picker (SAF) on files you choose.

See `PRIVACY.md`.

## Notes

- Supported formats: `.xlsx` (formulas, cached values, styles, frozen panes, multiple sheets) and CSV.
- Time format uses Excel's built-in `h:mm` style (`numFmtId 20`), rounds to the nearest minute and displays 24-hour time-of-day (`0.6805555556` → `16:20`).
- Formula library: 178 core functions across Math (46), Stats (33), Text (30), Date (23), Info (16), Lookup (12), Logical (11) and Financial (7).
- Not included in this build: dynamic arrays, `LAMBDA` / `LET`, `OFFSET` / `INDIRECT`, `.xls` / `.xlsb` / ODS, charts, pivot tables, comments, Copilot/AI, cloud sync.
- Tested on an Android 14 x86_64 device with real device screenshots above.
- UI languages: English, Español, Français, Italiano, Deutsch, 繁體中文, 简体中文, 日本語, 한국어, Português, Русский, العربية, हिन्दी, Tiếng Việt (More → Language).

## Changelog

See `CHANGELOG.md`.

## License

Proprietary — see `LICENSE`. Source code is private and not included in this repository.
