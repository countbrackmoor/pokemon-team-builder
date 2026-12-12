# Changelog

All notable changes to this project are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.5.2] - 2026-12-12

### Added
- **Custom icon** for the browser tab and the iPhone Home Screen: six-slot hex team ring circled by the 18 type colours (it had no icon before). Files: `icons/icon.svg` (source), `icons/apple-touch-icon.png` (180), `icons/icon-192.png`, `icons/icon-512.png`. `index.html` links `icons/icon.svg` and `icons/apple-touch-icon.png`.

### Notes
- iOS takes the Home Screen icon only when the shortcut is added. If one already exists, remove it and add it again.

## [1.5.1] - 2026-08-04

### Fixed
- **Blank white page on load, again.** Babel Standalone was loaded from an unpinned CDN URL (`unpkg.com/@babel/standalone/babel.min.js`), which resolves to whatever the latest published version is. That URL started resolving to Babel 8, which changed `@babel/preset-react`'s default JSX runtime to "automatic" — the transpiled output now contains an `import` statement, but Babel Standalone injects it as a classic (non-module) `<script>`, so the browser throws `SyntaxError: Cannot use import statement outside a module` before React mounts. Pinned the script tag to `@babel/standalone@7` (the last major before the runtime default changed) to stop the CDN from silently upgrading the page onto a breaking Babel major.

## [1.5.0] - 2026-08-04

### Added
- **Clear button** — resets all 6 team slots and the selected opponent in one click. Disabled when the team is already empty.
- **Import CSV** — loads a team back in from a file previously produced by Export CSV. Reads the `TEAM` block, matches each name against the current roster (case-insensitive), restores slot order from the `Slot` column, and switches to whichever game the export was made for. Any name that isn't found in the current roster (e.g. an export from a different dataset version) is skipped and reported in an inline warning rather than silently dropped or crashing the import.

### Notes
- Import is tolerant of the CSV's quoting/escaping and of `\r\n` or `\n` line endings.
- Import only reads the `TEAM` block — the Defensive/Offensive Coverage and Summary sections of an export are informational and are not re-imported (they're recomputed live from the restored team).

## [1.4.1] - 2026-08-01

### Fixed
- **Blank white page on load.** `handleExportCSV` (a `useCallback`) listed `coverageSummaryData` in its dependency array, but `coverageSummaryData` (a `useMemo`) was declared later in the component — a temporal dead zone `ReferenceError` on every render of `App`, silently crashing the whole page to blank white. Moved the `coverageSummaryData` declaration above `setSlot`/`handleExportCSV`/`handleAutoBuild` so it's initialized before anything references it. Same bug class as the one previously found in theSystem — all `useMemo` computations must be declared before any `useCallback`/`useMemo` that lists them as dependencies.

## [1.4.0] - 2026-08-01

### Added
- **Auto-Build Team button** (visible on all tabs, next to the team slots). Fills empty slots with the best type-coverage additions given whoever's already on the team — e.g. seed it with just Cinderace and it builds the rest of the team around that pick. If the team is completely empty, it seeds itself with the strongest solo defensive typing available in the current game, then greedily adds from there. Reuses the same scoring logic as the Suggestions tab, so results stay consistent with what that tab recommends. Never reorders or removes Pokémon already placed.
- **Export CSV** — downloads the full team roster, defensive coverage (all 18 types), offensive/STAB coverage, and the plain-English Coverage summary as a single CSV file.
- **Export Image** — downloads a PNG snapshot of the team + coverage summary (same data as the CSV), rendered via an off-screen card and captured with html2canvas. Available regardless of which tab is currently open.

### Notes
- Both export buttons are disabled until at least one Pokémon is on the team.
- Auto-Build is disabled once all 6 slots are filled.
- New dependency: html2canvas (via CDN, `unpkg.com/html2canvas@1.4.1`), used only for the image export.

## [1.3.0] - 2026-07-31

### Changed
- Renamed the tool from "Team Builder" to "PokéTeamer" (page title and in-app header). Repo name and live URL (`/pokemon-team-builder/`) unchanged for link stability.
- Moved the hub listing from the Productivity Apps section (small-card) to the Game Apps section (full project-card), matching the treatment given to the NMS Codex and Horrified toolkit.

## [1.2.1] - 2026-07-31

### Fixed
- **Scarlet mode was showing the Shield roster.** Availability was derived with `game[0]`, but "Shield" and "Scarlet" both start with "S", so Scarlet resolved to the Shield code. In Scarlet the search box, the suggestion pool, and the availability flag all used Shield data — Scarlet-only Pokémon (e.g. Gholdengo) were wrongly flagged "not available in Scarlet", and Shield-only ones (e.g. Suicune, Arctozolt) were wrongly offered. Replaced with an explicit `GAME_CODE` lookup (`Shield: "S"`, `Scarlet: "R"`) used by all three call sites. The opponent dropdown was unaffected, as it keys off the full game name.

## [1.2.0] - 2026-07-31

### Added
- Plain-English summary card at the top of the Coverage, Matchup, and Suggestions tabs.
- Each card is split into two labelled blocks: **What the numbers say** (factual, derived directly from the type math) and **What I'd do** (explicitly marked as opinion, not fact).
- Fixed severity vocabulary shown as a coloured badge on each card: `CRITICAL` / `NOTABLE` / `MINOR` / `CLEAN`.

### Changed
- Pokémon roster extracted into `pokedex.js` using a compact encoding. Regenerating the dex from the source spreadsheet no longer requires touching app code.

### Notes
- Summaries are rule-based and deterministic — no LLM call, no network request, no API key. Consistent with the tool's no-backend design.
- Coverage severity weighs both defensive holes and offensive gaps, so a team with no weaknesses but several uncovered types is no longer mislabelled as `CLEAN`.

## [1.1.0] - 2026-07-31

### Added
- Light/dark mode toggle (top right of header).
- "Not available in {game}" flag for team slots when switching between Shield and Scarlet, instead of clearing the team.

### Changed
- Switching between Shield and Scarlet no longer clears the selected team. Only the selected opponent resets (rosters are game-specific).
- Pokémon invalid for the currently selected game are excluded from coverage/matchup/suggestion analysis until removed or the game is switched back.
- Full roster (949 entries) sourced from spreadsheet data instead of a hand-picked subset, including previously-missing Dynamax Adventure–exclusive legendaries (Suicune, Raikou, Entei, Mewtwo, Lugia, Ho-Oh, Kyogre, Groudon, Rayquaza, the lake trio, Dialga, Palkia, Giratina, Heatran, Cresselia, Regigigas, the Forces of Nature, Reshiram, Zekrom, Kyurem, Xerneas, Yveltal, Zygarde, the Tapus, Solgaleo, Lunala, Necrozma, and the Ultra Beasts).

## [1.0.0] - 2026-07-31

### Added
- Initial release: type coverage analyzer, gym/E4/Champion matchup checker, and gap-based team suggestion engine for Pokémon Shield and Scarlet.
- Deployed as a standalone single-file HTML page (React + Babel Standalone via CDN, no build step).
