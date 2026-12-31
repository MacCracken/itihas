# Architecture Overview

> **Itihas** — structured world history

## Module Map

```
itihas/
├── src/
│   ├── main.cyr          — binary entry point / smoke test
│   ├── lib.cyr           — library aggregator (public API; drives distlib bundle)
│   ├── util.cyr          — itihas_xalloc, case folding, sort, tracing, JSON escaping, strict integers
│   ├── error.cyr         — ItihasError codes + ItihasErr {code, msg} Err payload
│   ├── era.cyr           — historical periods, date ranges, era categories
│   │                       25 eras (8 global + 17 regional), temporal/scope lookups
│   ├── civilization.cyr  — major civilizations, geographic extent, traits
│   │                       53 civilizations, by_region/active_at/by_name
│   ├── event.cyr         — structured historical events, categories, significance
│   │                       105 events, category/significance filters
│   ├── causality.cyr     — causal links between events, strength ratings
│   │                       chain traversal: causes_of/effects_of
│   ├── interaction.cyr   — civilization interaction graph, influence scoring
│   │                       trade/war/diplomacy
│   ├── calendar.cyr      — calendar system metadata (type, epoch, months)
│   │                       8 pre-built calendar systems
│   ├── figure.cyr        — historical figures, domain classification
│   │                       52 figures across 8 domains
│   ├── campaign.cyr      — military campaigns, battles, commanders
│   │                       14 campaigns with belligerents and outcomes
│   ├── site.cyr          — archaeological sites, location, discovery metadata
│   │                       32 sites with period and type classification
│   ├── trade.cyr         — historical trade routes, endpoints, commodities
│   │                       15 trade routes with civilization context
│   ├── logging.cyr       — sakshi logging init (itihas_log_init)
│   ├── serial.cyr        — JSON serialization for all types (*_to_json);
│   │                       Result-returning decoders for era/civ/event (*_from_json)
│   ├── hoosh.cyr         — LLM-powered historical queries + data-answer path
│   └── mcp.cyr           — five MCP tools over bote (opt-in, not in the bundle)
├── tests/
│   ├── itihas.tcyr       — full unit suite, 613 assertions (cyrius test)
│   └── itihas.bcyr       — 36-benchmark suite (cyrius bench)
├── tests-mcp/
│   └── itihas-mcp.tcyr   — MCP suite, 65 assertions (--features mcp)
├── dist/
│   ├── itihas.cyr        — single-file consumer bundle (cyrius distlib)
│   └── itihas.deps       — stdlib leaves the bundle needs in scope (cyrius deps)
```

## Data Flow

```
Year / region query
  │
  ├─→ era           — eras_containing(year), eras_by_scope(), eras_by_region()
  ├─→ civilization   — civs_active_at(year), civs_by_region(region), civ_by_name()
  ├─→ event         — events_by_category(), event_by_name()
  ├─→ causality     — causes_of(event), effects_of(event)
  ├─→ interaction   — interactions_for(civ), interactions_between(a, b), influence_score()
  ├─→ calendar      — all_calendars(), calendar_by_name()
  ├─→ figure        — figures_by_domain(), figure_by_name()
  ├─→ campaign      — all_campaigns(), campaign_by_name()
  ├─→ site          — all_sites(), site_by_name()
  └─→ trade         — all_routes(), route_by_name(), routes_by_commodity()
```

## Pre-built Data

| Module | Count | Examples |
|--------|-------|---------|
| Eras | 25 | Bronze Age, Classical Antiquity, Tang Dynasty, Vedic Period |
| Civilizations | 53 | Mesopotamia, Mali Empire, Khmer Empire, Inca Empire |
| Events | 105 | Invention of Writing, Fall of Rome, Moon Landing |
| Causalities | 13 | Writing → Hammurabi, Printing Press → French Revolution |
| Interactions | 21 | Egypt ↔ Hittite (War/Diplomacy), Rome ↔ China (Trade) |
| Calendars | 8 | Gregorian, Julian, Islamic, Hebrew, Chinese, Hindu, Maya, Egyptian |
| Figures | 52 | Hammurabi, Confucius, Hypatia, Mansa Musa, Ada Lovelace |
| Campaigns | 14 | Alexander's Conquests, Punic Wars, Mongol Invasions |
| Sites | 32 | Pompeii, Machu Picchu, Angkor Wat, Gobekli Tepe |
| Trade Routes | 15 | Silk Road, Trans-Saharan, Amber Road |

## Record Storage

A record is a block of 8-byte fields at offsets named by an enum
(`CIV_NAME=0; CIV_REGION=8;`), read through `#inline` accessors
(`fn civ_name(p) { return load64(p+CIV_NAME); }`). `era` puts a
`#derive(accessors)` struct over the same layout, and its accessors call the
generated ones (`fn era_name(p) { return Era_name(p); }`).

A table is built on first access with `itihas_xalloc()`, then copied into a static
array declared beside it: the vec, its records and their Str headers. Subsequent
calls return that copy, which neither `alloc_reset()` nor a caller's
`alloc_push()` scope can take back. The year-sorted views and the JSON decoders'
key lists are kept the same way. The arrays take 50,424 bytes of zero-initialized
memory, and nothing in the file.

## Downstream Consumers

```
itihas
  ├─→ sankhya    — ancient mathematical systems (era-aware calendar arithmetic)
  ├─→ avatara    — historical simulation (civilization dynamics, era transitions)
  ├─→ kiran      — game engine (historical scenarios, timeline rendering)
  ├─→ joshua     — strategy game (historical civilizations, events)
  ├─→ jnana      — knowledge system (historical facts, timeline queries)
  ├─→ lipi       — linguistics (historical script/language context)
  └─→ vidya      — programming reference (history of computing)
```

## Design Principles

- **Data-driven**: Historical data as fixed-layout records in static storage, read through accessors
- **Queryable**: Every dataset supports lookup, filtering by year/region/category
- **Composable**: Each module is independent — consumers include only what they need
- **No third-party deps**: Cyrius stdlib only, regenerated into `lib/` from the
  `[package].cyrius` pin rather than vendored in-repo
- **Graph-ready**: Causality chains and interaction graphs for relational queries
- **Compact**: a 138 KB static ELF with all 338 entities under `CYRIUS_DCE=1` (714 KB
  without)
