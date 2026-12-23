---
name: spec
description: 'Adopt and maintain a spec-driven workflow: a repo-root spec/ dir with a feature-status table, per-topic docs with stable append-only IDs, and a document-first discipline (plan before build). Use for "set up a spec", "document this feature before building", "what spec work is left", "mark a feature done", or "check the spec for drift". Not for writing the implementation (use {{ns:do}}) or reviewing code against the spec (use {{ns:review}}). Five commands automate the mechanics: init, add, todo, set, sync.'
allowed-tools: Bash, Read, Edit, Write
---

# spec

Manage a spec-driven workflow for any project. The spec lives in a `spec/` directory at the
project root. Its `README.md` holds a feature-status table. Per-topic doc files carry stable
append-only IDs (e.g. `AUTH-1`, `API-3`).

Use this skill to keep each spec's status current: every feature carries a status, and the row
is updated (via `set`) as the work moves. Check and maintain statuses as features are planned,
researched, and shipped.

The allowed statuses come from the legend in the project's `spec/README.md` (the sentence
starting `Status values:`), so a project that already uses its own set (e.g. `planned` and
`partial`) keeps it. `add` and `set` refuse a status the legend lacks, and `add` defaults to the
first legend value that is not `done`. The legend `init` writes defines:

- `done` - implemented and covered by tests.
- `pending` - documented, not yet built. The default for a new spec.
- `research` - needs investigation or design before it can be built.

## Document-first discipline

A feature is documented via `add` (status `pending`, or `research` if it needs design work)
before planning or implementation begins. Implementation follows via the {{ns:do}} skill. Once
implemented and verified, the table row is flipped to `done` via `set`. The {{ns:review}} skill
validates that the implementation matches the spec. This sequence is mandatory: spec first, then build.

## Commands

### init

Scaffold the spec dir in a project that does not yet have one.

```bash
{{self}}/resources/spec.py init PROJECT
```

Creates `spec/README.md` with the table header, status legend, and Conventions section.
Idempotent: if `README.md` already exists, prints a message and exits 0 without touching it.

After `init`, populate per-feature spec docs by reviewing the existing codebase: read the
source, identify features already built, and call `add` for each with an appropriate status.
That review is the agent's job, not the script's.

### add

Add a new feature spec doc and append a table row.

```bash
{{self}}/resources/spec.py add "Feature Name" PROJECT --status pending --desc "Short description"
```

Slugifies the name to `<slug>.md`, creates the doc with an H1 and a starter ID (`PREFIX-1`),
and appends a row to the table. Exits 3 if the spec dir is not initialized or the file already
exists, and 2 for a status outside the legend. The default status is the legend's first value
that is not `done` (`pending` in the `init` legend). Use `--status research` for a feature that
still needs design, or `--status done` when back-filling an already-built feature.

### todo

List specs not yet done (any status other than `done`).

```bash
{{self}}/resources/spec.py todo PROJECT
{{self}}/resources/spec.py todo PROJECT --json
```

Prints one line per pending row as `<status><TAB><feature><TAB><spec-cell>`. Use this to
decide what to implement next. `--json` emits a JSON array for programmatic use.

### set

Update the status of an existing table row, matched by feature name. This is the primary way to
keep statuses current as work moves.

```bash
{{self}}/resources/spec.py set "Feature Name" PROJECT --status done
```

Rewrites the status cell of the matching row in place, preserving its spec link. Use it to move
a row between the legend's statuses: flip to `done` after implementation and verification, or to
`research` when a `pending` feature turns out to need design first. Exits 3 if the spec dir is
not initialized or no row matches the name, and 2 for a status outside the legend. Do not
hand-edit the table; the script keeps it canonical and parseable.

### sync

Report status counts and surface inconsistencies: a table row whose referenced doc file is
missing, or a `*.md` in the spec dir not referenced by any row.

```bash
{{self}}/resources/spec.py sync PROJECT
{{self}}/resources/spec.py sync PROJECT --json
```

Exits 0 when clean, 1 when any inconsistency is found. Run after merging branches, renaming
files, or manual edits to the table to catch drift.

## Workflow summary

1. New project: `init`, then `add` one entry per feature (status `pending`, or `research` if it
   needs design first).
2. New feature request: `add` first (status `pending`), then plan and implement via the
   {{ns:do}} skill.
3. After implementation: `set` the row to `done`, run `sync` to verify consistency.
4. Backfill existing project: `init`, then `add` each known feature with its current status.
5. Periodic review: `todo` to see what is unimplemented; `set` to keep statuses current; `sync`
   to catch drift.

## Notes

- `--dir D` overrides the spec directory name (default: `spec/`; falls back to `specs/` if
  it exists).
- Stable IDs in doc files are append-only. Mark a retired statement as removed; never reuse
  the number.
- The table parser tolerates the mind-style pipe format. Keep rows in the canonical form:
  `| Feature | Status | [slug.md](slug.md) |`.
