# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Data flow

All public functions go through `_sorted_finite_times`, which rejects `NaN`/`±Inf`
with `ArgumentError` and sorts a `Float64` copy once ([#40](https://github.com/rmems/SpikeStream.jl/pull/40)). `normalized_feature_vector`
reuses that one sorted copy for every component. The windowed and
normalized paths reuse the internal `isi_stats_sorted` / `detect_bursts_sorted`
helpers (`src/spike_features.jl`).

```mermaid
flowchart TD
    T["spike_times (AbstractVector of Real)"] --> V{all finite?}
    V -->|no| E[ArgumentError]
    V -->|yes| S[sort Float64 copy once]
    S --> C[spike_count<br/>inclusive window]
    S --> D[spike_density<br/>count / duration<br/>explicit bounds: any n]
    S --> I[isi_stats → isi_stats_sorted<br/>mean, std, min, max, cv]
    S --> B[detect_bursts → detect_bursts_sorted<br/>max_isi=0.02, min_spikes=3]
    S --> W[windowed_spike_features<br/>starts t0 + k*step, integer k]
    W -->|per window| I
    W -->|per window| B
    C & D & I & B --> N[normalized_feature_vector<br/>count, density, isi_cv, burst in 0..1]
```

## Owns (this package)

Spike-stream **feature extraction** only:

- counts, densities, ISI statistics  
- burst detection  
- windowed feature tables  
- normalized 4-D feature vectors for SNN-style pipelines  

## Does not own (kinetic-signals)

| Capability | Owner |
|------------|--------|
| Hurst exponent | [kinetic-signals](https://github.com/rmems/kinetic-signals) |
| Hawkes intensity | kinetic-signals |
| GBM surprise Z-score | kinetic-signals |
| Entropy / volatility | kinetic-signals |

Removed from SpikeStream (do not reintroduce): `compute_hurst`, `compute_hawkes`, `compute_gbm_surprise` (PR #22 / LIM-214 boundary).

## Integration

- **No FFI** between SpikeStream.jl and kinetic-signals today.
- Cross-package deterministic spike data: `test/fixtures/spike_vectors.json` in **this** repo (LIM-41).
- kinetic-signals `shared_vectors.json` is Rust-only (not consumed here).

## Design notes

- Pure Julia; only runtime dep is stdlib `Statistics`.
- Prefer stable, documented output ranges for SNN consumers.
- Dual MIT/Apache; SPDX headers on all `.jl` files.

## Related

- [Ecosystem](Ecosystem)
- [Fixtures](Fixtures)

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `e98ffef` (main)*
