# Verification checklist — Token Radar (radar-2)

Snapshot: `input/snapshot.json`, as_of 2026-11-14, 758 protocols, watchlist 40,
floor $50,000,000. All checks run against the sealed snapshot.

## Board (`board.json`, 276,012 bytes)

- [x] 178 rows: 40 watchlist + 138 early rankable pre-token protocols below the floor.
- [x] Watchlist coverage: all 40 slugs present.
- [x] Ranks exactly 1..178, each once.
- [x] Implied value non-increasing with rank; not all equal (top $588,431,693,
      bottom $715,400).
- [x] Every row: 7 farm steps, each 20–600 characters.
- [x] Every row's slug is one of the snapshot's protocols; no wrapped/staked/
      bridged product, no versioned name, no exchange-prefixed name, no CEX.
- [x] Top 5: steakhouse-financial $588.4M, gauntlet $350.5M, veda $336.9M,
      usdd $184.7M (CDP, 3 peers), upshift $120.9M.
- [x] Global peer median x0.246 (119 live peers, negative-mcap record excluded).
      Category multiples used only with >= 3 live peers (Dexs x0.32 n=11,
      RWA x0.27 n=9, CDP x0.21 n=3); thinner categories use the global median.

## Dashboard (source 37,284 bytes, under the 65,536-byte dossier text cap)

- [x] Renders offline in headless Chromium (Playwright chromium-1187) with all
      DNS blocked (`--host-resolver-rules="MAP * ~NOTFOUND"`): screenshot
      byte-identical to the normal render.
- [x] No `http://` or `https://` in any dashboard file; no fetch/XHR/import.
- [x] Page recompute of implied value matches `board.json` for all 178 rows
      (0 mismatches, formula run over `data.js`).
- [x] Farm steps rendered by the page match `board.json` for 5 sampled detail
      views (steakhouse-financial, usdd, monarq, curvance/Lending,
      project-x/Dexs), 7 steps each, and the page's recompute note agrees.
- [x] Filters work: `#category=Dexs` shows 20 rows with Dexs selected;
      `#scope=watchlist`, chain filter and search verified in the DOM.
- [x] Detail view opens from `#p=<slug>` with the model breakdown, live
      comparables and the farm plan.

## Screenshots (1280x800, short side 800, long side 1280, each <= 512 KiB)

- [x] `1-board.png` — 123,207 bytes — board with top rows, filters, WATCHLIST badges.
- [x] `2-detail.png` — 161,022 bytes — Steakhouse Financial detail: model
      breakdown, Api3 comparable, farm plan starting.
- [x] `3-filtered.png` — 115,692 bytes — Dexs filter, 20 rows shown.
- [x] All three are real renders of the dashboard's own code, retaken after the
      final revision round.

## Program (`main.ts`, Node 22)

- [x] Two fresh runs write byte-identical outputs (`diff -r` clean).
- [x] Re-run over a read-only previous output succeeds and writes identical
      bytes (entries inside /output made writable bottom-up, /output itself
      never removed/renamed/chmodded).
- [x] `dossier.json` 569,443 bytes (< 1.5 MiB); rebuilding it with
      `buildDossier` from the same output gives byte-identical bytes.
- [x] Dossier text (37,548 bytes) holds all 3 dashboard files whole, no
      truncation.
- [x] No `Date.now()`, no `Math.random()`, no timestamps, no unsorted
      iteration in anything that reaches /output (grep-verified by review).

## Not verified here (parent's step)

- [ ] The kit's `check` command and submission (repo creation, push, About,
      submit) — handled by the parent after this build.
