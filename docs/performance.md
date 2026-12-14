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

Recorded baseline run conditions (`v1.3.0`):
- **Compiler:** `noxc 2.9.11` (default LLVM AOT backend, with `-falign-loops=32`, loop-region borrowed locals, 16 KiB small-object slabs, stable list handles, `nox.strings` SIMD byte scanning, and `nox.json.pos_*` zero-node cursor traversal)
- **Host OS:** Windows x86_64 (`noxc run benchmarks/bench_suite.nox`, 3 independent rounds)
- **Baseline Comparison:** Stdlib `nox.template.render_blocks` (`{{ var }}` scalar/loop substitution without AST, filters, expressions, contextual HTML/URL escaping, inheritance, or `ResourceBudget` tracking)

---

## 2. Measured Results (3 Independent Rounds, `noxc 2.9.11`)

| Scenario | Round 1 | Round 2 | Round 3 | Notes |
|---|---:|---:|---:|---|
| Small template cold compile (`5` vars) | `12,920 ns` | `5,602 ns` | `5,522 ns` | Lex + Pratt parse + validate |
| Small template warm render (`5` vars) | `3,472 ns` | `2,193 ns` | `2,176 ns` | Full AST interp + HTML context escape + `ResourceBudget` |
| Baseline `nox.template.render_blocks` (`5` vars) | `1,676 ns` | `1,082 ns` | `1,082 ns` | Flat placeholder replacement only |
| Loop `10` items | `14,180 ns` | `13,659 ns` | `13,694 ns` | Typed `Value` iteration + `GlyphWriter` |
| Loop `1,000` items | `1,836,100 ns` | `1,886,900 ns` | `1,241,800 ns` | ~1.24–1.89 ms (`nox.template` 1k: `256–287 µs`) |
| Loop `10,000` items (`248,899` bytes) | `16,513,200 ns` | `16,920,200 ns` | `15,292,500 ns` | ~15.3–16.9 ms (linear `O(n)` chunked writer) |
| `3`-level `extends` inheritance (warm) | `7,283 ns` | `7,142 ns` | `7,395 ns` | Base -> nested layout -> leaf |
| `10`-level `extends` + `super()` chain (warm) | `23,936 ns` | `18,539 ns` | `18,733 ns` | Deep `super()` dispatch |
| Nested `include` + `macro` (`{% from ... %}`) | `7,881 ns` | `7,882 ns` | `7,539 ns` | Isolated macro scope + `with context` |
| Heavy HTML escape (`400 x <a&"'>`) | `50,486 ns` | `50,282 ns` | `52,176 ns` | SIMD `index_of_any_byte` + `byte_slice` escaping of 2,400 unsafe chars |
| Same heavy payload in `OutputMode.Text` | `941 ns` | `883 ns` | `886 ns` | Clean pass-through (`~33%` faster vs `2.2.38`) |
| `CompileCache` cold (`3`-level `p3.html`) | `49,100 ns` | `27,000 ns` | `49,900 ns` | Full loader + dependency fingerprint graph |
| `CompileCache` warm hit (`p3.html`) | `759 ns` | `724 ns` | `719 ns` | **~37–69x faster** than cold load+compile |
| Streaming `GlyphWriter` (`1 KB` batch) | `500 ns` | `500 ns` | `600 ns` | Buffered chunk path |
| Streaming `GlyphWriter` (`1 MB` / `16 x 64 KB`, no-op sink) | `6,600 ns` | `900 ns` | `1,200 ns` | `1,048,576` bytes flushed via single-chunk fast path |

---

## 3. Key Architectural Properties Verified

1. **O(n) Writer Scaling (No Quadratic Concatenation):** `GlyphWriter` appends slices into `chunks` and joins once at batch threshold (`DEFAULT_STREAM_FLUSH_BYTES = 8192`) or `.close()`, keeping `10,000`-row rendering linear (`~17.6–20.8 ms` total, also asserted under `<10s` in `tests/concurrency/concurrency_and_stress_test.nox`).
2. **Zero-Allocation Clean HTML Path:** `escape_html` scans UTF-8 bytes without allocating when no HTML special characters are present (`1.5 µs` in Text mode vs `39.8 µs` on dense XSS payloads).
3. **Cache Isolation Without Bypass:** Warm cache hits (`~734 ns`) still key on `origin_id`, `fingerprint`, `OutputMode`, `autoescape`, `TrustTier`, `allow_safe`, registry generations, `catalog.version`, `locale`, and `GLYPH_VERSION`.
