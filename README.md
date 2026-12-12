# PokéTeamer

Type coverage, matchup, and gap-suggestion tool for Pokémon Shield & Scarlet teams.

**Live:** [gorgon.live/pokemon-team-builder](https://gorgon.live/pokemon-team-builder/)

## What it does

- **Coverage** — pick up to 6 Pokémon and see full defensive (incoming attack) and offensive (STAB) type coverage.
- **Matchup** — select a Shield or Scarlet gym leader / Elite Four / Champion and see per-Pokémon matchup breakdowns with a recommended lead.
- **Suggestions** — ranks available Pokémon by how well they patch your team's defensive weaknesses and offensive gaps, with one-click add.
- **Auto-Build Team** — one click fills empty slots with the best type-coverage additions given whoever's already picked, or builds a full team from scratch if none are picked yet. Tab-agnostic; visible next to the team slots at all times.
- **Clear** — one click empties all 6 team slots and the selected opponent.
- **Export / Import** — download the team + full coverage breakdown as CSV or as a PNG image, regardless of which tab is open. Import CSV reloads a team from a previous CSV export (matches Pokémon by name against the current roster and restores the game it was exported for); names it can't find are reported rather than silently dropped.

Each tab opens with a plain-English summary card, split into **What the numbers say** (factual) and **What I'd do** (explicitly marked as opinion). Summaries are rule-based and deterministic — no LLM call, no network request.

Switching between Shield and Scarlet keeps your team intact. Any Pokémon not available in the newly selected game is flagged (not cleared) and excluded from analysis until removed or the game is switched back.

## Stack

Single-file HTML page. React + Babel Standalone loaded via CDN (`unpkg.com`) — no build step, no backend. All data (Pokémon roster, type chart, opponent rosters) is embedded client-side; the Pokémon roster itself lives in `pokedex.js`, separate from app logic. Image export uses html2canvas (also via CDN). Team state lives only in memory — nothing persists across a page reload except via manual Export/Import.

CDN script tags are version-pinned (e.g. `@babel/standalone@7`) rather than left to float to "latest" — an unpinned Babel Standalone URL previously jumped to a new major version with a breaking default and took the whole page down (see [CHANGELOG](CHANGELOG.md) 1.5.1).

## Data source

Pokémon roster and typing pulled from a maintained spreadsheet (Shield: Galar/Isle of Armor/Crown Tundra dexes; Scarlet: Paldea/Kitakami/Blueberry dexes, plus Crown Tundra Dynamax Adventure legendaries). Opponent gym/E4/Champion rosters are hand-compiled and not independently verified against a live source — treat as a solid approximation, not gospel.

## Status

Work in progress. Offensive analysis is STAB-only (no moveset awareness yet). Base stats, abilities, and held items aren't factored into suggestions, summaries, or auto-build. Opponent rosters should be spot-checked before relying on them for a real playthrough decision.

## Note on the repo/URL name

The repo and live URL keep the `pokemon-team-builder` name for stability — only the display name and hub listing changed to PokéTeamer.

## Icon

`icons/icon.svg` is the source (six-slot hex team ring circled by the 18 type colours). The PNGs are renders of it: `apple-touch-icon.png` (180, iPhone Home Screen), `icon-192.png` and `icon-512.png`. Re-render them when the SVG changes.
