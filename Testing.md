# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

## Suites in `test/runtests.jl`

| Testset | Focus |
|---------|--------|
| Package loads | Exports present |
| spike_count + density | Windows, partial bounds; explicit-window density for a single spike ([#40](https://github.com/rmems/SpikeStream.jl/pull/40)) |
| reject non-finite spike times | `NaN`/`±Inf` raise `ArgumentError` on every public function ([#40](https://github.com/rmems/SpikeStream.jl/pull/40)) |
| ISI stats | Means, empty/two-spike edge cases |
| burst detection | Contiguous short ISIs |
| windowed extraction | Multi-window features; integer-`k` starts with no float sliver, `0.3` bins into `[0.3, 0.4)` |
| window edges, slivers, and errors | Bad `window_size`/`step`, real-remainder short window, spikes before `t_start`, non-integer window/step, closed right edge for implicit `t_end`, snapping at large `t0` ([#40](https://github.com/rmems/SpikeStream.jl/pull/40)) |
| normalized vector | Bounds and components; one conversion and sort of the input |
| frozen spike fixtures (LIM-41) | Golden JSON + range invariants |

Coverage upload: separate Codecov workflow (`Pkg.test(coverage=true)` + processcoverage).

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `e98ffef` (main)*
