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
| spike_count + density | Windows, partial bounds |
| ISI stats | Means, empty/two-spike edge cases |
| burst detection | Contiguous short ISIs |
| windowed extraction | Multi-window features |
| normalized vector | Bounds and components |
| frozen spike fixtures (LIM-41) | Golden JSON + range invariants |

Coverage upload: separate Codecov workflow (`Pkg.test(coverage=true)` + processcoverage).

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `5001d5e` (main)*
