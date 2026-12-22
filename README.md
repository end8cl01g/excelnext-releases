# ExcelNext

> Offline-first spreadsheet for Android — fast, private, explainable, and built to go one step beyond basic mobile Excel.

![ExcelNext workspace](screenshots/workspace.png)

## Highlights

- **Offline & zero sign-in** — no account, no cloud, no `INTERNET` permission; all files stay in private app storage.
- **Core spreadsheet** — virtual grid (1,048,576 × 16,384), selection/edit, formula bar with autocomplete, 49 core functions, cross-sheet references, date functions, errors and circular-reference detection.
- **Formatting** — bold / italic / underline / alignment / number formats incl. Date / font size / text color / fill / borders.
- **Data tools** — multi-column priority sort, filter (no 10k cap), find & replace, freeze panes, undo/redo (100 levels), copy/cut/paste.
- **Files** — open/import and save/export `.xlsx` and CSV via Android SAF; multi-sheet workbooks; local recent and snapshots.
- **Beyond the basics** — step-by-step formula explain + lint (incl. volatile-function warning), local version history with side-by-side diff and restore, dark theme, function finder.
- **Visual identity** — *Emerald Ledger* design system with custom icons, illustrations and adaptive app icon.
- **14 languages (FIGS + CJK + extended)** — switch in-app from More → Language: English, Español, Français, Italiano, Deutsch, 繁體中文, 简体中文, 日本語, 한국어, Português, Русский, العربية, हिन्दी, Tiếng Việt (saved across restarts). Function descriptions and function search are localized too.

## Screenshots

| Home (empty state) | Formula explain |
| --- | --- |
| ![Home](screenshots/home-empty.png) | ![Explain](screenshots/explain.png) |

| Version history | Dark theme |
| --- | --- |
| ![Versions](screenshots/versions.png) | ![Dark theme](screenshots/dark-theme.png) |

| Format sheet | Sort & Filter |
| --- | --- |
| ![Format](screenshots/format-sheet.png) | ![Sort & Filter](screenshots/sort-filter.png) |

| Function finder | Language settings |
| --- | --- |
| ![Functions](screenshots/function-finder.png) | ![Language settings](screenshots/language.png) |
| **Design concept** | **Design components** |
| ![Design concept](screenshots/design-concept.jpg) | ![Design components](screenshots/design-components.jpg) |



## Download & install

- GitHub Releases: <https://github.com/end8cl01g/excelnext-releases/releases/latest>
- APK: `ExcelNext-0.3.1-r8.apk` (2.7 MB, R8-minified release build, Android 13+ / API 33+)
- Package: `app.excelnext`
- Checksum: see `SHA256SUMS.txt`

**Sideload from a phone**: download the APK, allow installation from unknown sources for your browser/file manager, then open the file.

**ADB**:
```bash
adb install -r ExcelNext-0.3.1-r8.apk
```

> The APK is a release R8 build signed with an Android debug certificate for easy sideload/testing. A future production build will use a dedicated release certificate.

## Privacy

- No login, no telemetry, no network permission.
- Workbooks and version snapshots are stored only in the app's private storage.
- Import/export uses the system file picker (SAF) on files you choose.

See `PRIVACY.md`.

## Notes

- Supported formats: `.xlsx` (formulas, cached values, styles, frozen panes, multiple sheets) and CSV.
- Formula library: 49 core functions across math, stats, lookup, text, logical and date categories.
- Not included in this build: `.xls` / `.xlsb` / ODS, charts, pivot tables, comments, Copilot/AI, cloud sync.
- Tested on an Android 14 x86_64 device with real device screenshots above.
- UI languages: English, Español, Français, Italiano, Deutsch, 繁體中文, 简体中文, 日本語, 한국어, Português, Русский, العربية, हिन्दी, Tiếng Việt (More → Language).

## Changelog

See `CHANGELOG.md`.

## License

Proprietary — see `LICENSE`. Source code is private and not included in this repository.
