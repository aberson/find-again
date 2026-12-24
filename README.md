# find-again

**A local command-line search engine for developers who keep a lot of project notes (plans,
handoffs, decision records, incident notes, agent memory files): it indexes the folders you name
into a local SQLite full-text index and answers a query with ranked excerpts and openable
`path:line` locations, never generated answers.**

## Example

Real output, from a copy of this repository whose `find-again.toml` names its `docs` and `plans`
folders. `find-again index` reported 23 documents and 0 diagnostics; then:

```console
$ find-again search "secret exclusion" --limit 3
3 results for "secret exclusion":
1. plans/plan.md:130  (plan, 2026-12-24T05:21:17Z)
   ...and the two-layer secret-exclusion contract (path-glob deny patterns plus content-based secret-pattern scan, per §6 Explicit...
2. docs/findings/v1-retrieval-benchmark.md  (markdown, 2026-12-24T05:21:17Z)
   ...Exclusion/adapter diagnostics observed on the real sample (by code): - `exclusion/git-ignored`: 46 - `exclusion/oversized`: 1 - `exclusion/secret-path...
3. plans/plan.md:202  (plan, 2026-12-24T05:21:17Z)
   ...and test the pre-registered prior-context queries below, exclusion behavior, refresh correctness, and time-to-recovery. Query-to-expected...
```

## What the benchmark shows

On a real notes workspace of 1,293 files ([benchmark report](docs/findings/v1-retrieval-benchmark.md)):

- indexing took 6.8 seconds and every query answered in under 4 ms;
- 3 of 5 pre-registered lookups put the expected file in the top five; the other two were
  indexed but ranked 17th and 9th, behind more focused documents (a ranking gap, recorded as
  a miss);
- no secret-shaped file and no secret-looking content reached the index; on throwaway
  fixture trees, deleted and changed files were reconciled correctly on refresh.

## Install and run

Python 3.12+ and [uv](https://docs.astral.sh/uv/). No runtime dependencies (SQLite FTS5 comes
with Python).

```bash
uv tool install --from git+https://github.com/aberson/find-again find-again
find-again --version
```

Put a `find-again.toml` at the root of the git repository you want to search:

```toml
schema_version = 1
roots = ["docs", ".claude/task-state"]
exclude = ["**/*.env", "**/secrets*"]
max_file_kb = 512
```

Then, from anywhere inside that repository:

```bash
find-again index              # build or refresh the index from the configured roots
find-again search "<query>"   # ranked results with openable path:line locators
find-again status             # index age and adapter diagnostics
```

The configuration is found at the enclosing git root of the current folder (`--root <path>`
overrides it; with no repository and no `--root` it stops with an error rather than crawling).
The index lives at `<root>/.find-again/index.db`; add `.find-again/` to your `.gitignore`.

## Status

- **Works today:** incremental indexing of Markdown, text, JSON and JSONL, with adapters that
  understand plans, handoffs and session state, decision records, incident notes and memory
  files; filters by type, project and date; text and JSON output; two-layer secret exclusion.
  Version tag v0.1.0.
- **Not yet good enough:** ranking. A large general document can be outranked by shorter,
  focused documents on the same topic, which is why two of the five benchmark lookups missed
  the top five. There is no semantic (meaning-based) search; queries are plain terms, AND-ed.

## Design decisions

- **Retrieval only.** Search returns excerpts and exact locators; it never summarizes, answers, or
  calls an LLM.
- **Explicit roots.** Configuration names every searchable root and adapter family. Git ignores,
  deny patterns, and size limits apply before content enters the database.
- **Two-layer secret exclusion.** Path-glob deny patterns (e.g. `**/*.env`, `**/secrets*`) plus a
  content-based secret-pattern scan before any DB insert. A content hit **skips the entire file**
  (never redact-and-index) and emits a diagnostic naming path + pattern id only — never the matched
  text.
- **Derived local index.** SQLite is gitignored and rebuildable; source artifacts remain
  authoritative.
- **Incremental correctness.** Content hashes (SHA-256 of file bytes) identify changes; successful
  refresh removes deleted documents and preserves diagnostics for unreadable inputs.

## Project structure

```
src/find_again/
  models.py    indexed-document / locator / diagnostic / result shapes
  config.py    explicit roots, adapter selection, exclusion policy
  db.py + migrations/   SQLite/FTS schema + migrations
  adapters/    markdown/text, json/jsonl, plan, handoff/session, decision, incident, memory
  indexer.py   discovery, hashing, update/delete reconciliation
  search.py    deterministic FTS querying + filters
  cli.py       index / search / status
```

The decision-record adapter reads YAML-frontmatter Markdown as a **format contract** (a fixed set
of indexed keys), so it does not depend on any particular decision-record tool. See
[plans/plan.md](plans/plan.md) for the full component and field pins.

## Development

```bash
uv sync --extra dev
uv run pytest -q
uv run ruff check .
uv run mypy --strict src
```

## Related

find-again began as one of seven small local-first utilities for a dev workspace, each a
standalone CLI with no shared runtime. [tripwire](https://github.com/aberson/tripwire) (preflight
checks on repository state and agent shell commands) is the other one still maintained;
heads-up, changed-check, same-page, mesh-lens and paper-trail are retired.

More at [github.com/aberson](https://github.com/aberson) and [aberson.github.io](https://aberson.github.io).
