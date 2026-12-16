# Plan 008: Fixes from the 2026-12-16 review

> **Record, not a brief.** The operator asked for the review findings to be fixed, so the work below
> is already done and verified in the working tree. Nothing is committed, tagged, or released. Use
> this document to check the fixes, not to re-execute them.

## Status

- **Priority**: P1
- **Effort**: M
- **Risk**: LOW
- **Depends on**: none
- **Category**: bug, robustness, contract
- **Reviewed at**: commit `3b0935f`, 2026-12-16
- **State**: DONE on branch `fix/review-2026-12-16` (`README.md`, `ansi.ts`, `data.ts`, `index.ts`,
  `render.ts`, `replay.ts`, `test/data.test.ts`, `test/render.test.ts` and this plan committed after
  `origin/main`'s Windows prune fix was merged in)

## Why this matters

A whole-repository review at `3b0935f` found one confirmed defect, two likely ones, and three cache
or path hazards. The gate was green before the review (`npm run check`: typecheck clean, 63 tests),
so none of these were visible from the suite. Every item below has a reproduction in the review or a
regression test added here.

## Findings and fixes

### 1. `format: "both"` returned no image when only the SVG survived (confirmed)

The cache branch in `renderChart` treated "the SVG is on disk" as "this render is done", so a PNG
deleted by `/charts prune` or by hand was never drawn again: the result carried `svgPath` and no
`png`, no `pngPath`, no image block. The `page`/`htmlPath` read in that branch was dead code, since
`format` is one value and `svg` and `html` never occur together.

- `render.ts:245` now reuses an SVG only when the render is SVG-only (`pngPath === undefined`).
  Anything else falls through and renders.
- Test: `format "both" draws the png again when only the svg survived` in `test/render.test.ts`
  deletes the PNG, re-renders, and compares bytes with the first render.

### 2. No ceiling on raster area or grid size (likely, reproduced)

`assertWithinBudget` counted calls and data points only. A 60x40in figure at `scale` 4 is
24000x16000 px, about 1.5 GB of RGBA8 in one call; measured RSS went to 1.85 GB. A 30x30 grid took
333 ms to build and draw 900 Axes.

- `MPL_LIMITS` (`replay.ts:141`) gains `axes: 256` and `pixels: 40_000_000`.
- `assertRasterWithinBudget` (`replay.ts:171`) checks `figsize x dpi x scale`; `renderChart` calls it
  at `render.ts:252`, after `buildFigure` and before `tight_layout` or `toPNGSync`.
- `buildFigure` refuses a grid past the Axes ceiling at `replay.ts:188`.
- Tests: `a raster past the pixel budget is refused before it allocates` (60x40in at scale 4 is
  refused, 9x4in at scale 4 still renders) and `a grid past the Axes budget is refused` (40x40 is
  refused, 2x2 renders), both in `test/render.test.ts`.

### 3. The output schema did not describe `format: "ansi"` (likely)

The tool returns `{ text, cols, rows }` for terminal charts, but `mplRenderOutput` declared none of
them, so a codemode script reading `api()` had no documented `r.text`.

- `index.ts:93` declares `text`, `cols`, `rows`.
- The instructions bullet for `format` (`index.ts:28`) says the chart comes back as `r.text` with
  its `r.cols` and `r.rows`.

### 4. A saved spec re-rendered data paths relative to the wrong directory

`from` reloads a spec, but `$csv` and `$json` paths were saved as written and resolve against
`process.cwd()` at render time, so a re-render from another directory read the wrong file or failed.

- `absolutizeDataRefs` (`data.ts:304`) rewrites every `$csv`/`$json` path to an absolute one; `~` is
  expanded. `renderChart` saves the absolutized spec (`render.ts:267`).
- Test: `the saved spec carries absolute data paths, so a re-render finds the file` in
  `test/data.test.ts`.

### 5. The file fingerprint under-described the pixels

The digest keyed on the call list, theme name, scale, format, rc, and a few flags. It ignored the
style text (so editing a `.mplstyle` reused the old image), the mpl version, and wrote `NaN` as
`null` (so an empty CSV cell and a literal `null` shared one file).

- `specDigest` (`render.ts:117`) now includes `resolveThemeStyle(theme)` (the text for local themes,
  the name for bundled ones) and mpl's own version (`MPL_VERSION`, `render.ts:97`).
- `canonicalJson` (`render.ts:107`) writes non-finite numbers and `-0` as `{"$number": ...}` tokens,
  so they no longer collide with `null`.

### 6. Nits taken along the way

- `renderAnsiChart`'s `style` was cast to `string` although `"default"` resolves to `[]`;
  `AnsiRenderInput.style` is `unknown` now (`ansi.ts:15`), matching `buildFigure`.
- `pngBase64`'s cache evicted in insertion order; a hit re-inserts, so eviction is least-recently-used
  like `tableCache` in `data.ts`.

## Verification

- `npm run check` (typecheck + tests): 67 pass, 0 fail, up from 63.
- Reproductions re-run against the fixed tree (temporary directory, no repository writes):
  - a deleted PNG under `format: "both"` comes back byte-identical;
  - the output schema lists `text`, `cols`, `rows`;
  - a CSV gap and a literal `null` now get different files;
  - a 30x30 grid is refused in 0 ms (was 333 ms of drawing);
  - 60x40in at scale 4 is refused in 1 ms with RSS at 170 MB (was 1.85 GB);
  - a saved spec stores the `$csv` path absolute.
- `MPL_VERSION` resolves: the same expression in a scratch script printed `"0.1.0"`.
- Style sensitivity: appending a line to `styles/catppuccin-macchiato.mplstyle` changed the stem from
  `s-9b656cb335.png` to `s-035d9d51a0.png`; the file was restored and `git status` stayed clean for it.
- Panel injection, cache poisoning, prune escapes, and the method allow-list were re-checked in the
  review and needed no change.

## Left alone on purpose

- ANSI mode still does not call `tight_layout`. Whether that clips a label was not measured; render a
  chart with a long title in a narrow terminal before changing it.
- `plans/003`'s "re-read the file" contract, the mpl git pin, and arbitrary local data paths are
  unchanged; the review found them intentional or acceptable for a local agent tool.
- `/charts` still labels entries by file stem, and `prune` still counts chart stems while the new
  confirmation counts day folders through `staleDays()`.

## Maintenance notes

- The fingerprint changed, so the first render of a previously drawn spec writes a new file name. Old
  files stay on disk until `/charts prune`; `from` re-renders still work on them.
- New limits are exported with the rest: `MPL_LIMITS.axes` and `MPL_LIMITS.pixels`. A renderer that
  allocates a raster must call `assertRasterWithinBudget` with the figure it is about to draw.
- `absolutizeDataRefs` walks the whole spec, so a new data-reference key must be added next to the
  `$csv` and `$json` rewrites in `data.ts`.
- Reviewers should keep `specDigest` honest: anything that changes pixels belongs in its payload
  (fonts and colormaps come in through the mpl version).
