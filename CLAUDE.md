# Itihas — Claude Code Instructions

## Project Identity

**Itihas** (Sanskrit: इतिहास — "thus it was", history, chronicle) — Structured world history: civilizations, eras, events, historical figures, campaigns, sites, trade routes, and calendar metadata

- **Type**: Cyrius library (ported from Rust v1.5.0)
- **License**: GPL-3.0-only
- **Compiler**: Cyrius 6.7.24 — pinned in `cyrius.cyml` `[package].cyrius`
- **Version**: SemVer 2.0.0

## Consumers

sankhya (ancient math), avatara (simulation), kiran (game engine), joshua (strategy), jnana (knowledge), lipi (linguistics), vidya (programming reference)

## Development Process

### P(-1): Scaffold Hardening (before any new features)

0. Read roadmap, CHANGELOG, and open issues — know what was intended before auditing what was built
1. Test + benchmark sweep of existing code
2. Cleanliness check: `cyrius build src/main.cyr build/itihas && ./build/itihas`
3. Get baseline benchmarks (when `.bcyr` harness exists)
4. Internal deep review — gaps, optimizations, security, logging/errors, docs
5. External research — domain completeness, missing capabilities, best practices, world-class accuracy
6. Cleanliness check — must be clean after review
7. Additional tests/benchmarks from findings
8. Post-review benchmarks — prove the wins
9. Repeat if heavy

### Work Loop / Working Loop (continuous)

1. Work phase — new features, roadmap items, bug fixes
2. Cleanliness check: `cyrius build src/main.cyr build/itihas && ./build/itihas`
3. Test + benchmark additions for new code
4. Run benchmarks (when `.bcyr` harness exists)
5. Internal review — performance, memory, security, throughput, correctness
6. Cleanliness check — must be clean after audit
7. Deeper tests/benchmarks from audit observations
8. Run benchmarks again — prove the wins
9. If audit heavy → return to step 5
10. Documentation — update CHANGELOG, roadmap, docs
11. Version check — VERSION and `cyrius.cyml` in sync (`cyrius.cyml` derives its version from `VERSION` via `${file:VERSION}`)
12. **Release benchmark gate (MANDATORY)** — before any version release, run the full benchmark suite, record deltas vs the prior release in the CSV history, and confirm no regressions. No version ships without a benchmark run.
13. Return to step 1

### Task Sizing

- **Low/Medium effort**: Batch freely — multiple items per work loop cycle
- **Large effort**: Small bites only — break into sub-tasks, verify each before moving to the next. Never batch large items together
- **If unsure**: Treat it as large. Smaller bites are always safer than overcommitting

### Refactoring

- Refactor when the code tells you to — duplication, unclear boundaries, performance bottlenecks
- Never refactor speculatively. Wait for the third instance before extracting an abstraction
- Refactoring is part of the work loop, not a separate phase. If a review (step 5) reveals structural issues, refactor before moving to step 6
- Every refactor must pass the same cleanliness + benchmark gates as new code

### Key Principles

- **Never skip benchmarks.** Numbers don't lie. The CSV history is the proof.
- **Benchmarks are mandatory for every version release.** Each release captures deltas vs the prior version in the CSV history to track performance and catch regressions — no version ships without a benchmark run.
- **Tests + benchmarks are the way.** Minimum 80%+ coverage target.
- **Own the stack.** If an AGNOS project wraps an external lib, depend on the AGNOS project.
- **No magic.** Every operation is measurable, auditable, traceable.
- **Cyrius attributes use bare `#attr` syntax**, not Rust's `#[attr]` (in Cyrius `#[...]` is just a comment — a silent no-op). Real, compiler-recognized attributes: `#must_use`, `#deprecated("reason")`, `#regalloc N`, `#derive(...)`, `#ref`, `#inline`, `#skip-lint`. (`#non_exhaustive` is NOT a Cyrius attribute.)
- **`#inline`** on field accessors, so a query loop reads a field through its public name with no call.
- **`#must_use`** on pure functions whose result is a bug to discard (warns at `fn();` statement use; assignment/return/arg-passing are fine).
- **`#regalloc`** on benchmark-proven hot paths (routes hot locals to callee-saved regs). Never add it without a measured win — numbers in the CSV.
- **`#deprecated("reason")`** on stale APIs; warns at every call site.
- **Avoid temporary allocations** — build into a caller-provided buffer / `str_builder` rather than allocating throwaway strings; borrow (pass pointers) before copying.
- **Feature-gate optional deps** — consumers pull only what they need.
- **tracing on all operations** — structured logging for audit trail.

## DO NOT
- **Do not commit or push** — the user handles all git operations (commit, push, tag)
- **NEVER use `gh` CLI** — use `curl` to GitHub API only
- Do not add unnecessary dependencies — keep it lean
- Do not skip benchmarks before claiming performance improvements
- Do not commit `build/`, `target/`, or `lib/` (vendored stdlib)
- **NEVER bump version** (VERSION, cyrius.cyml) unless the user explicitly says to

## Documentation Structure

```
Root files (required):
  README.md          — quick start, features, dependency stack, consumers, license
  CHANGELOG.md       — per-version changes (Added/Changed/Fixed/Removed)
  CLAUDE.md          — this file (development process, principles, DO NOTs)
  CONTRIBUTING.md    — fork, branch, make check, PR workflow
  SECURITY.md        — supported versions, scope, reporting
  CODE_OF_CONDUCT.md — Contributor Covenant
  LICENSE            — GPL-3.0-only

docs/ (required):
  architecture/
    overview.md      — module map, data flow, consumers, dependency stack
  development/
    roadmap.md       — OPEN work only (arcs + backlog). Completed releases live
                       in CHANGELOG.md and are not duplicated here.

docs/ (present):
  development/
    mcp-port-reference.md — the spec src/mcp.cyr was written against in 2.5.0
  guides/
    usage.md         — patterns, philosophy, code examples
  sources/
    README.md + one file per data module — provenance for the historical data

docs/ (when earned — not scaffolded empty):
  adr/
    NNN-title.md     — architectural decision records
```

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/):

```markdown
# Changelog

## [Unreleased]
### Added — new features
### Changed — changes to existing features
### Fixed — bug fixes
### Removed — removed features
### Performance — benchmark-proven improvements (include numbers)

## [X.Y.Z] - YYYY-MM-DD
### Added
- **module_name** — what was added and why
```

Rules:
- Every PR/commit that changes behavior gets a CHANGELOG entry
- Performance claims MUST include benchmark numbers
- Breaking changes get a **Breaking** section with migration guide
- Group by module when multiple changes in one release
