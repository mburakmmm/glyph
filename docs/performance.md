# Glyph Performance & Benchmarks (`docs/performance.md`)

> **Reference Contract:** [AGENTS.md](../AGENTS.md) §22  
> **Benchmark Suite:** [`benchmarks/bench_suite.nox`](../benchmarks/bench_suite.nox)  
> **Regression Policy:** Equivalent-fixture slowdowns >15% trigger root-cause investigation (this is a regression inspection budget, not an external SLA guarantee).

---

## 1. Measurement Environment & Reproducibility

Run the full 3-round suite directly with the pinned compiler:

```bash
noxc check benchmarks/bench_suite.nox
noxc run benchmarks/bench_suite.nox
```

Recorded baseline run conditions (`v1.3.1`, Phase 14 Optimizations):
- **Compiler:** `noxc 2.9.11` (default LLVM AOT backend, with `-falign-loops=32`, loop-region borrowed locals, 16 KiB small-object slabs, stable list handles, `nox.strings` SIMD byte scanning, and `nox.json.pos_*` zero-node cursor traversal)
- **Host OS:** Windows x86_64 (`noxc run benchmarks/bench_suite.nox`, 3 independent rounds)
- **Baseline Comparison:** Stdlib `nox.template.render_blocks` (`{{ var }}` scalar/loop substitution without AST, filters, expressions, contextual HTML/URL escaping, inheritance, or `ResourceBudget` tracking)

---

## 2. Measured Results (3 Independent Rounds, `noxc 2.9.11` + Phase 14)

| Scenario | Round 1 | Round 2 | Round 3 | vs Pre-Phase-14 |
|---|---:|---:|---:|---|
| Small template cold compile (`5` vars) | `11,392 ns` | `7,058 ns` | `7,492 ns` | Lex + Pratt parse + static hints |
| Small template warm render (`5` vars) | `1,768 ns` | `1,622 ns` | `1,631 ns` | **~1.33x faster** (`2,160 ns` → `~1.63 µs`) |
| Baseline `nox.template.render_blocks` (`5` vars) | `1,124 ns` | `1,079 ns` | `1,170 ns` | Flat placeholder replacement only |
| Loop `10` items | `5,857 ns` | `4,633 ns` | `4,610 ns` | **~2.9x faster** (`13.45 µs` → `~4.62 µs`) |
| Loop `1,000` items | `445,700 ns` | `406,500 ns` | `424,600 ns` | **~3.0x faster** (`1.25 ms` → `~415 µs`; `nox.template`: `265–291 µs`) |
| Loop `10,000` items (`248,899` bytes) | `6,053,600 ns` | `3,902,300 ns` | `4,030,600 ns` | **~3.9x faster** (`15.63 ms` → `~3.97 ms`, linear `O(n)`) |
| `3`-level `extends` inheritance (warm) | `3,701 ns` | `3,579 ns` | `3,575 ns` | **~2.0x faster** (`7,225 ns` → `~3.58 µs`) |
| `10`-level `extends` + `super()` chain (warm) | `8,169 ns` | `8,102 ns` | `8,002 ns` | **~2.3x faster** (`18.72 µs` → `~8.09 µs`) |
| Nested `include` + `macro` (`{% from ... %}`) | `5,572 ns` | `5,342 ns` | `5,295 ns` | **~1.48x faster** (`7,857 ns` → `~5.32 µs`) |
| Heavy HTML escape (`400 x <a&"'>`) | `36,134 ns` | `34,530 ns` | `34,756 ns` | **~1.48x faster** (`51.28 µs` → `~34.6 µs`) |
| Same heavy payload in `OutputMode.Text` | `1,019 ns` | `969 ns` | `977 ns` | Clean pass-through |
| `CompileCache` cold (`3`-level `p3.html`) | `42,300 ns` | `46,500 ns` | `35,400 ns` | Full loader + dependency fingerprint + pre-chain |
| `CompileCache` warm hit (`p3.html`) | `171 ns` | `166 ns` | `167 ns` | **~4.3x faster** (`717 ns` → `~167 ns`, **~212–280x** vs cold) |
| Streaming `GlyphWriter` (`1 KB` batch) | `5,400 ns` | `500 ns` | `600 ns` | Buffered chunk path |
| Streaming `GlyphWriter` (`1 MB` / `16 x 64 KB`, no-op sink) | `3,700 ns` | `1,000 ns` | `1,100 ns` | `1,048,576` bytes flushed via single-chunk fast path |

---

## 3. Key Architectural Properties Verified

1. **True O(n) Writer Scaling & Loop Frame Reuse:** `GlyphWriter` stores completed 512-chunk batches in `completed_batches` and joins once in `to_string()` (zero quadratic re-copying), while `validate.annotate_ast_hints` enables single-frame reuse and lazy `loop` metadata when a loop has no inner `set` or `loop` references (`10,000` rows in `~3.9–4.0 ms`).
2. **Compile-Time Static HTML Context & Zero-Allocation Clean HTML Path:** `annotate_ast_hints` proves `HtmlText`-only balanced templates (`static_html_balanced`) at compile time to skip runtime `HtmlContextTracker` scanning while preserving `escape_html_with_span` and `TrustedMarkup` checks; `escape_html_with_span` returns clean strings with zero allocations via SIMD `index_of_any_byte`.
3. **Pre-Resolved Inheritance/Macros & O(1) Cache Validation:** `CompileCache` caches pre-resolved `InheritanceChain`, static `include`/`import` targets, and pure `MacroTable` modules on `Template`, while `MemoryLoader` tracks a monotonic version for O(1) dependency validation on warm cache hits (`~167 ns`).
4. **Cache Isolation Without Bypass:** Warm cache hits still key on `origin_id`, `fingerprint`, `OutputMode`, `autoescape`, `TrustTier`, `allow_safe`, registry generations, `catalog.version`, `locale`, and `GLYPH_VERSION`.
