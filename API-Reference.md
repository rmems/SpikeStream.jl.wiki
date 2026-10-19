# API Reference

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

All functions take `spike_times::AbstractVector{<:Real}` unless noted. Each one first makes one sorted `Float64` copy and throws `ArgumentError` if any time is `NaN` or `±Inf` ([#40](https://github.com/rmems/SpikeStream.jl/pull/40), [`e98ffef`](https://github.com/rmems/SpikeStream.jl/commit/e98ffef)).

## `spike_count(spike_times; t_start=nothing, t_end=nothing) -> Int`

Count spikes. With no bounds, returns `length(spike_times)`. With bounds, inclusive window after sort (`searchsortedfirst` / `searchsortedlast`). If `t_end < t_start`, returns `0`.

## `spike_density(spike_times; t_start=nothing, t_end=nothing) -> Float64`

`count / duration`. With both `t_start` and `t_end` given, this holds even for 0 or 1 spike (one spike in `[0, 1]` gives `1.0`). If either bound is missing, it is taken from the first or last spike, and fewer than 2 spikes return `0.0`. A non-positive duration returns `0.0`. (Changed in [#40](https://github.com/rmems/SpikeStream.jl/pull/40).)

## `isi_stats(spike_times) -> NamedTuple`

`(mean, std, min, max, cv)` of inter-spike intervals. All non-negative. Fewer than 2 spikes → zeros. CV = `std/mean` (0 if mean ≤ 0). Single ISI → `std = 0`.

## `detect_bursts(spike_times; max_isi=0.02, min_spikes=3) -> Vector{UnitRange{Int}}`

Contiguous runs where each ISI ≤ `max_isi` and length ≥ `min_spikes`. Indices into the **sorted** spike sequence.

## `windowed_spike_features(...; window_size, step=window_size, t_start, t_end)`

Requires `window_size > 0`, `step > 0` (otherwise `ArgumentError`). Returns a `Vector` of named tuples (`WindowFeature`, fields typed `Float64`/`Int`):

```text
(t_start, t_end, count, density, isi_mean, isi_cv, burst_count)
```

Burst detection inside windows uses **API defaults** (`max_isi=0.02`, `min_spikes=3`), not fixture-only override params for standalone `detect_bursts`.

Window starts are `t0 + k*step` for integer `k`, so float drift no longer adds an extra sliver window. See [Window Semantics](Window-Semantics).

## `normalized_feature_vector(...; t_start, t_end, max_density=1000.0) -> Vector{Float64}`

Length-4 vector in `[0, 1]`:

| Index | Component | Normalization |
|-------|-----------|----------------|
| 1 | count | `1.0` if any spikes else `0.0` |
| 2 | density | `clamp(d / max_density, 0, 1)` |
| 3 | isi CV | `clamp(cv / 2, 0, 1)` |
| 4 | bursts | `clamp(burst_count / max(c, 1), 0, 1)` |

Uses default burst params (same as windowed features).

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `e98ffef` (main)*
