# `str_lower` and `str_upper` collide with abaco's

**Status:** repaired in 2.7.2, 2026-12-30: `itihas_str_lower` and `itihas_str_upper`, and the old names are gone. `xalloc`, which avatara has as well, became `itihas_xalloc` with them.
**Placement:** `src/util.cyr`, `str_lower` and `str_upper`: lines 168 and 185 of `dist/itihas.cyr`.
**Discovered:** 2026-12-30, while sankhya's `mod_inverse` was given another name for kiran (sankhya 3.5.1).
**Severity:** High for a program with both, which is every one that has sankhya and dhvani. None for others.
**Affects:** itihas 2.7.1 (tag `2.7.1`, also `main`) with abaco 2.11.0, on cyrius 6.7.24.
**Needed by:** kiran 2.0.0, phase 10.4 (`world` with `audio`).

## Summary

Both libraries have a `str_lower(s)` and a `str_upper(s)`. itihas's take a `Str` and answer with one, and abaco's take a C string and answer with one. Cyrius has one namespace, and the last definition serves the whole program:

- **abaco first, itihas behind it**: abaco's own calls get itihas's functions, which take the text of a unit's name for a `Str` and read a length out of its letters. `UnitRegistry_new()` ends the program with `itihas: fatal - heap allocation failed`, exit 134, or the build stops with `dead-code elimination corrupted 1 live function body/bodies; refusing to emit`.
- **itihas first**: it works, as itihas calls neither of them itself. But the compiler warns twice, and a game's gate that allows no warning refuses that.

## Repro

```cyrius
include "lib/abaco.cyr"
include "lib/itihas.cyr"
fn main(): i64 {
    alloc_init();
    var r = UnitRegistry_new();
    println("a registry of units is there");
    return 0;
}
var r = main();
sys_exit_group(r);
```

## What would do

A prefix, `itihas_str_lower` and `itihas_str_upper`. Nobody but itihas's own suite calls them, neither its `src/` nor any repository beside it. The old names can't stay beside the new ones, since it is the names that collide.
