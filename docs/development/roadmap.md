# Development Roadmap

> **Current**: 2.7.2 | **Compiler**: cyrius 6.7.24 | **Tests**: 613 + 65 MCP | **Coverage**: 92% (reference) | **Lint**: clean | **Doc gate**: clean

This file tracks **open work only**, pinned to the minor line that owns it.
Completed releases live in [CHANGELOG.md](../../CHANGELOG.md) and are not
duplicated here.

Each item is its own work-loop cycle (cleanliness + benchmark gates, per
CLAUDE.md) unless it is marked batchable. A Large item is cut into the patch
releases listed under it, one per cycle.

| Line | Theme | Gate to start |
|------|-------|---------------|
| [2.7.x](#27x--structural-arc) | Native structs for the nine remaining data modules | — (next) |
| [2.8.x](#28x--query-engine-and-footprint) | Shared query helpers, static-data footprint | 2.7.x complete |
| [2.9.x](#29x--data-and-presentation) | New records, `*_to_str` formatters | 2.7.x complete |
| [2.x.x](#2xx--backlog-unpinned) | Unpinned backlog | demand |

---

## 2.7.x — Structural arc

**Native `#derive(accessors)` structs for the nine data modules still on
hand-maintained offset enums.** `era` moved in 2.5.1. The rest read and write
fields with `load64(p + OFFSET)` / `store64` against offset enums that nothing
checks: two fields sharing an offset would alias silently, where a struct makes
it a compile error. Strictly **one module per patch release**, each with layout
assertions that pin every field to its offset in both directions, and its own
interleaved A/B. 2.7.0 shipped the `era` / `civ` / `event` JSON decoders,
2.7.1 the move to cyrius 6.7.24 and 2.7.2 the renames that let abaco and avatara
stand beside itihas, so the arc starts at 2.7.3.

| Release | Module | Why this order |
|---------|--------|----------------|
| 2.7.3 | `civilization` | Hottest after `era`: `civs_active_at`, `civs_by_region` and the founding-year view |
| 2.7.4 | `event` | 105 rows, the year-sorted view and three range queries |
| 2.7.5 | `campaign` | Range query plus the commander/belligerent token matchers |
| 2.7.6 | `site` | Two range predicates (occupation, discovery) |
| 2.7.7 | `trade` | Commodity and civilization token matchers |
| 2.7.8 | `figure` | Domain filter only |
| 2.7.9 | `interaction` | Read by `influence_score`'s in-place scan |
| 2.7.10 | `causality` | Read by `causal_chain`'s frontier walk |
| 2.7.11 | `calendar` | 8 rows, no hot path |

**Rule from the `era` migration, binding on every row above.** Keep the `x_*`
names as the public API and mark each one `#inline`: `x_field(p)` delegating to
the generated `X_field(p)` is then one load at the call site, and hot paths call
the public name. Through 2.7.0 the compiler did not inline them, and routing
`era`'s hot queries through the wrappers cost +12.3% on `eras_containing_500bce`.

## 2.8.x — Query engine and footprint

Starts after 2.7.x, so the shared helpers can be written once against the
generated accessors instead of raw offsets.

| Item | Effort | Detail |
|------|--------|--------|
| **Generic filter/lookup helpers** | Large | About 31 near-identical filter bodies across the ten data modules (by-name, by-region, by-year, by-token). One filter shape per patch, behind the benchmark gate. The 2.4.2 token-membership semantics (`str_list_has`, `str_list_has_name`) are the contract to preserve. |
| **Static-data footprint** | Large | The data modules embed 38 KB of strings, 28% of the 138 KB DCE build. Moving them out of the binary touches every data module. Demand-gated within the line: start when a consumer reports binary size as a problem. |

## 2.9.x — Data and presentation

| Item | Effort | Detail |
|------|--------|--------|
| **Carthage and Khwarezmian civilization records** | Medium | Lets the Punic Wars interaction and the Mongol–Khwarezm references point at real records instead of free text. Moves `civ_count` 53 → 55 and the 338-entity total, which cascades into tests, `src/lib.cyr`, `src/main.cyr`, README and the architecture overview. Each record needs its provenance in `docs/sources/civilizations.md`. |
| **`*_to_str` display formatters** | Medium | The Rust original had `Display` on every type. One formatter per record type, writing into a caller-supplied `str_builder` (the `_into` pattern from `serial.cyr`), with the ongoing-era sentinel rendered as "present" the way `resolve_era_lookup` already does. |
| **`null` for "no discovery year" in JSON** | Low | `site_to_json` emits a never-lost site's `SITE_DISC_NONE` as `"discovered": 0`, a year that does not exist. `null` is the honest value, but it changes the JSON a consumer parses, so it ships with the formatters rather than in a patch. Found in the 2.6.2 sweep. |
| **Data questions left open in 2.6.2** | Low | Rows where the sweep found sources in conflict, so nothing was changed: Leptis Magna's start (-1000 in some references, the late 7th century BCE in others); Ranald MacDonald's civilization ("United States", though he was born in British North America); the Egyptian civil-calendar epoch (-2781, the Sothic reckoning, where the cited Dershowitz and Reingold use Nabonassar, -747); "Roman Empire" and "Assyrian Empire" records that start at their cities' founding rather than the empire's. Each needs a decision and a line in `docs/sources/`. |

Civilization-name fields stay **free text, not foreign keys**: 97 of 256
references name a polity or culture with no record of its own, and that is
correct data (see [usage.md](../guides/usage.md#civilization-names-are-free-text)).
A reference whose *dates* contradict the record it names is still a bug.

## 2.x.x — Backlog (unpinned)

Pinned to a line when a consumer needs it.

| Item | Effort | Detail |
|------|--------|--------|
| **The `ITIHAS_ERR_*` codes** | Low | `src/error.cyr` defines the error enum. Since the decoders, one code is returned: `ITIHAS_ERR_DESERIALIZE`, inside the `ItihasErr {code, msg}` record a `*_from_json` Err carries. Codes 1–9 are still returned by nothing: lookups return 0 and filters an empty vec. Either adopt them through the same record (a Result-returning lookup) or retire codes 1–9 with a deprecation cycle. A decision, not a bug; found in the 2.6.2 sweep. |
| **Decoders for the other seven record types** | Medium | `era`, `civ` and `event` have `*_from_json` because sankhya embeds them. `figure`, `calendar`, `campaign` (with nested battles), `site`, `route`, `causality` and `interaction` have writers only. The serial.cyr `_json_de_*` helpers make each one mechanical, but each needs its Rust 1.x field types checked for the integer ranges first. Pinned when a consumer embeds one. |
| **argonaut consolidation** | Medium | argonaut is ported upstream (424 tests) but not integrated. itihas has its own `src/serial.cyr`, so this is an optional consolidation, not a gap. |
| Historical map data (boundaries per era) | Large | — |
| Cultural diffusion tracking | Large | — |
| Historical population estimates | Medium | — |
| Historical climate correlation | Medium | — |
