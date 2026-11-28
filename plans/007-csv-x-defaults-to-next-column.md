# Plan 007: Default a CSV y to the column after x

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat 11a8745..HEAD -- data.ts test/data.test.ts`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: bug
- **Planned at**: commit `11a8745`, 2026-11-28

## Why this matters

When a `$csv` ref names `x` but not `y`, the spec should plot x against the
series that follows it — that is what the README promises ("a wider file is
the first column against the second"). Instead, `csvArgs` falls back to the
**last** column (`data.ts:238`), so on a file with three or more columns the
chart silently shows the wrong series. Every other path in `csvArgs` already
follows the documented contract; this one line is the only outlier, and it
only needs a two-line change plus a regression test.

## Current state

The relevant file, with its role:

- `data.ts` — `$csv` / `$json` resolution; `csvArgs` expands a data ref into
  positional plot arguments (lines 218–240).

Excerpt as it exists today (`data.ts:228-240`):

```ts
	if (ref.x === undefined && y === undefined) {
		return table.columns.length === 1 ? [table.columns[0]] : [table.columns[0], table.columns[1]];
	}
	const x = ref.x === undefined ? table.columns[0] : columnOf(ref, table, ref.x, "$csv x");
	if (y === undefined) return [x, table.columns[table.columns.length - 1]];
	return [x, columnOf(ref, table, y[0] as string | number, "$csv y")];
}
```

The defect is line 238: `y === undefined` pairs x with
`table.columns[table.columns.length - 1]` — the last column — while the no-x
path directly above pairs the first column with the second. Repo convention:
tests are `node:test` with `node:assert/strict`, tab-indented, one `write()`
fixture helper per file — see `test/data.test.ts:1-20` as the structural
pattern, and the wide-file test at `test/data.test.ts:41-49` for how a
multi-column fixture is built.

## Commands you will need

| Purpose   | Command          | Expected on success                    |
|-----------|------------------|----------------------------------------|
| Install   | `npm install`    | exit 0                                 |
| Typecheck | `npx tsc --noEmit` | exit 0, no errors                    |
| Tests     | `npm test`       | all pass, including 2 new tests        |
| Full gate | `npm run check`  | exit 0 (typecheck + tests)             |

## Scope

**In scope** (the only files you should modify):

- `data.ts` — the fallback in `csvArgs`
- `test/data.test.ts` — two new tests

**Out of scope** (do NOT touch, even though they look related):

- `columnOf`'s error messages — they are correct and covered by existing tests
  (`test/data.test.ts:63-65`); changing the wording breaks the contract test.
- `README.md` — its data-reference section already documents the intended
  behavior; the code is what is wrong.
- Any file under `render.ts`, `replay.ts`, `ansi.ts`, `gallery.ts`, `index.ts`
  — they do not read CSV columns.

## Git workflow

- Branch: `fix/csv-x-next-column` (matches the `fix/*` convention in
  `git log --oneline -20`, e.g. `fix/csv-column-selection`)
- Commit per step; message style: imperative, sentence case, no prefix —
  example from history: `Reject ambiguous and fractional CSV column specs`.
  Suggested message for this plan: `Default a CSV y to the column after x`.
- Do NOT push or open a PR unless the operator instructed it.

## Steps

### Step 1: Add a `columnIndexOf` helper

Directly above `columnOf` (`data.ts`), add a helper that returns the numeric
index of a named or numbered column, throwing the same errors `columnOf`
throws today:

```ts
function columnIndexOf(ref: CsvRef, table: CsvTable, spec: string | number, role: string): number {
	if (typeof spec === "number") {
		if (!Number.isInteger(spec)) {
			throw new MplSpecError(`${role} ${JSON.stringify(spec)} is not a whole column index`);
		}
		return spec;
	}
	const index = table.names.indexOf(spec);
	if (index < 0) {
		const available = table.names.length > 0 ? table.names.join(", ") : `${table.columns.length} unnamed column(s)`;
		throw new MplSpecError(`${role} ${JSON.stringify(spec)} is not in ${ref.$csv} (columns: ${available})`);
	}
	return index;
}
```

Then make `columnOf` delegate, so the validation lives in one place:

```ts
function columnOf(ref: CsvRef, table: CsvTable, spec: string | number, role: string): unknown {
	return table.columns[columnIndexOf(ref, table, spec, role)];
}
```

The error wording is identical to today's, so `test/data.test.ts:63-65`
passes unchanged.

**Verify**: `npx tsc --noEmit` → exit 0, no errors.

### Step 2: Default y to the column after x

Replace `data.ts:237-238` with:

```ts
	const xIndex = ref.x === undefined ? 0 : columnIndexOf(ref, table, ref.x, "$csv x");
	const x = table.columns[xIndex];
	if (y === undefined) {
		const yColumn = table.columns[xIndex + 1];
		if (yColumn === undefined) {
			throw new MplSpecError(
				`{$csv} x is the last column of ${ref.$csv}, so there is nothing to plot it against; pass y (a column name or index)`,
			);
		}
		return [x, yColumn];
	}
	return [x, columnOf(ref, table, y[0] as string | number, "$csv y")];
```

This keeps every existing behavior except the x-only case on files with
three or more columns, which now pairs x with the column after it — as the
README documents — instead of with the last column.

**Verify**: `npm run check` → exit 0.

## Test plan

Two new tests in `test/data.test.ts`, modeled on the wide-file test at
`test/data.test.ts:41-49`:

```ts
test("csvArgs defaults y to the column after x, not the last column", () => {
	const wide = write("wide.csv", "a,b,c\n1,2,3\n4,5,6\n");
	const spec = expandDataRefs({ calls: [["plot", [{ $csv: wide, x: "a" }]]] });
	const [fn, args] = spec.calls[0] as [string, unknown[]];
	assert.equal(fn, "plot");
	const [xs, ys] = args as [unknown, unknown];
	assert.deepEqual(xs, [1, 4]); // column a
	assert.deepEqual(ys, [2, 5]); // column b — the one after x, not the last (c)
});

test("csvArgs throws when x is the last column and y is not named", () => {
	const two = write("two.csv", "a,b\n1,2\n");
	assert.throws(
		() => expandDataRefs({ calls: [["plot", [{ $csv: two, x: "b" }]]] }),
		/nothing to plot it against/,
	);
});
```

- Happy path: a three-column file with an explicit `x` plots the first column
  against the **second**, not the last (the regression this plan fixes).
- Error path: `x` naming the final column with no `y` throws with the new
  message instead of silently plotting x against itself.
- All 61 existing tests keep passing.

**Verification**: `npm test` → 63 pass, 0 fail.

## Done criteria

Machine-checkable. ALL must hold:

- [ ] `npx tsc --noEmit` exits 0
- [ ] `npm test` exits 0; 2 new tests exist and pass (63 total)
- [ ] `grep -n "table.columns.length - 1" data.ts` returns no matches
- [ ] No files outside the in-scope list are modified (`git status`)
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- The code at `data.ts:234-240` doesn't match the "Current state" excerpt
  (the file has drifted since this plan was written).
- Making y default to "the column after x" breaks any of the 61 existing
  tests for a reason other than the two new cases above.
- `columnOf`'s callers outside `csvArgs` (search for `columnOf(`) depend on
  the last-column fallback — changing it is then a contract change, not a
  bug fix, and needs a decision from the maintainer.
- You discover the README's data-reference section does **not** promise
  "first against second" — the premise of this plan is false.

## Maintenance notes

For the human/agent who owns this code after the change lands:

- If multi-column `y` is ever supported (it is deliberately rejected today —
  `csvArgs` throws on it), the "column after x" default must be revisited so
  the two features don't fight over the same fallback.
- A reviewer should scrutinize that `columnIndexOf` and `columnOf` now agree
  on every error path; a divergence shows up as a wording mismatch in
  `test/data.test.ts:63-65`.
- The two new tests are the contract for this behavior; if a future change
  alters which column pairs with x, update them first and let the diff
  explain the intent.
