# Glyph Development Roadmap (`docs/roadmap.md`)

> Synchronized with [AGENTS.md](../AGENTS.md) §24 and [todo.md](../todo.md).  
> **Honesty Rule:** Only phases whose code, tests, and release gates have been executed and verified are marked complete.

| Phase | Target Version | Scope Summary | Status |
|---|---|---|---|
| **Phase 0** | `v0.0.1-audit` | Toolchain lock (`noxc 2.1.186`), stdlib/language PoCs, `nox.json`, repo & CI/Release scaffolding, `compatibility.md`, `ARCHITECTURE.md`, `ADR-0001` | **Done** (`tests/audit/audit_test.nox`) |
| **Phase 1** | `v0.0.2-core-lexer` | `Value`, `SourceSpan`, typed `GlyphError`, `ResourceBudget`, `Token`, O(n) `Lexer` | **Done** (`tests/value/`, `tests/lexer/`) |
| **Phase 2** | `v0.0.3-parser-ast` | `ADR-0002`, Pratt expression parser, AST, `if`/`for`/`set`, static validation | **Done** (`tests/parser/`, `tests/expression/`) |
| **Phase 3** | `v0.1.0` **(MVP)** | `Environment`, `Template`, `Scope`, chunked `Writer`, default HTML escaping, MVP filters, `MemoryLoader`, Vertical Slice #1 | **Done** (`tests/rendering/`, `tests/security/`, `examples/hello/`) |
| **Phase 4** | `v0.2.0` | `ADR-0005`, `ADR-0007`, `FilesystemLoader`, `include`, `ParseCache`/`CompileCache`, dependency invalidation | **Done** (`tests/loaders/`, `tests/cache/`) |
| **Phase 5** | `v0.3.0` | `ADR-0006`, `extends`, `block`, `super()`, `macro`, `import`, `call/caller`, Vertical Slice #2 | **Done** (`tests/composition/`, `examples/blog_layout/`) |
| **Phase 6** | `v0.4.0` | `ADR-0003`, `ADR-0004`, `ADR-0012`, contextual HTML/URL/JS/CSS tracker, `TrustedMarkup`, XSS corpus | **Done** (`tests/security/`) |
| **Phase 7** | `v0.5.0` | Full built-in filter/test catalog, `FilterSpec`/`TestSpec`/`FunctionSpec`, `HelperContext`, cost metering | **Done** (`tests/filters/`) |
| **Phase 8** | `v0.6.0` | `ADR-0008`, `ADR-0009`, i18n/locale/plural, HTML/Text/XML/MD/JSON/Email modes, streaming `GlyphWriter` | **Done** (`tests/locale/`, `examples/email/`) |
| **Phase 9** | `v0.7.0` | `ADR-0010`, `integrations/nyx/`, `integrations/aether/`, `glyph` CLI, diagnostic JSON, Vertical Slice #3 | **Done** (`tests/integration/`, `cli/`, `examples/nyx/`, `examples/aether/`) |
| **Phase 10** | `v1.0.0` **(STABLE)** | Fuzzing, property/differential/mutation/concurrency tests, benchmarks, WASM verification, CI/SBOM, **v1.0 Release Gate** | **Done** (`tests/fuzz/`, `tests/concurrency/`, `benchmarks/`, `docs/performance.md`, `docs/testing.md`) |
| **Phase 11** | `v1.1.0` | `ADR-0011`, `ADR-0013`, `with`/`filter` blocks, `component`/`slot`, `namespace()`, constant folding, `PackageLoader`/`ReadOnlyAdapterLoader`, `TelemetryHook`, `aura_export`, Tree-sitter, AOT codegen PoC | **Done** (`tests/advanced/advanced_v11_test.nox`; async I/O writer deferred to `v2.0`) |
| **Phase 12** | `v1.2.0` | NOX `2.2.38` alignment: `nox.json.pos_*` zero-node JSON, `JsonWriter` diagnostics, scalar `match`, `__all__` API hygiene, `nox.json` `source`/`bin`, `nox.wasm.Limits` multi-tenant runner, `nox.safehttp` recipe & updated benchmarks | **Done** (`tests/value/`, `tests/security/`, `examples/wasm_multitenant_host/`) |
| **Phase 13** | `v1.3.0` | NOX `2.9.11` alignment: SIMD `nox.strings` byte scanning (`safety.nox`, `loader.nox`, `glyph_nyx.nox`), stable list handles (`writer.nox`), WASM `--reactor` (`examples/wasm_reactor/`), `nox.json` `tags`/`publish.ref` & `noxc publish --dry-run` | **Done** (`tests/audit/`, `examples/wasm_reactor/`) |
| **Phase 14** | `v1.3.1` | Performance optimizations: loop frame reuse & lazy `loop` metadata, true `O(n)` `GlyphWriter`, compile-time `static_html_balanced`, pre-resolved inheritance/macros & in-place `_exec_block`, `MemoryLoader` versioned `O(1)` cache validation | **Done** (`benchmarks/bench_suite.nox`, `docs/performance.md`) |
