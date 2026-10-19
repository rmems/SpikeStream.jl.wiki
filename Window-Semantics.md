# Window Semantics

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Important for fixtures and interoperability (LIM-41).

## `spike_count` / `spike_density`

With explicit `t_start` / `t_end`, counting uses **inclusive** endpoints on the sorted timeline (`searchsortedfirst` / `searchsortedlast`).

`spike_density` with **both** bounds given (and a positive duration) is `n / (t_end - t_start)`, even for 0 or 1 spike: a single spike in `[0, 1]` has density `1.0`. If either bound is omitted, the missing edge comes from the first or last spike, and fewer than 2 spikes return `0.0`. This changed in [#40](https://github.com/rmems/SpikeStream.jl/pull/40) ([`e98ffef`](https://github.com/rmems/SpikeStream.jl/commit/e98ffef)); before that, any input with fewer than 2 spikes returned `0.0`.

## Finite spike times only

Every public function first runs `_sorted_finite_times`, which converts to a sorted `Float64` copy and throws `ArgumentError("spike times must be finite")` on `NaN` or `±Inf` ([#40](https://github.com/rmems/SpikeStream.jl/pull/40)).

## `windowed_spike_features`

Window `k` starts at `t0 + k*step` for integer `k = 0, 1, …, n_win - 1`, so adding `step` repeatedly no longer drifts. The window count is `floor(span / step)`, plus one more only when the leftover is larger than a float tolerance (`32 * eps * max(|t0|, |t_end|, |step|, 1)`). A real remainder still gives a short last window, but a floating-point sliver does not ([#40](https://github.com/rmems/SpikeStream.jl/pull/40)).

Each window ends at `min(t0 + k*step + window_size, t_end)`. When `window_size / step` is (within tolerance) an integer `m`, the end is computed as `t0 + (k + m)*step` instead.

When the window/step ratio is an integer, each spike is binned by snapping `(t - t0) / step` to the nearest integer within tolerance, and it belongs to windows `k` through `k + m - 1`. So with `step = 0.1`, the time `0.3` lands in the window that starts at `3*0.1`, not the one before it. Spikes before `t_start` are skipped.

With explicit `t_end`, spikes with `t >= t_end` are **not** counted in any window, including overlapping ones (before [#40](https://github.com/rmems/SpikeStream.jl/pull/40), overlapping windows could still count spikes past an explicit `t_end`).

When `t_end` is omitted and data is non-empty, the stream end is `last(times)` with the right edge **closed**, so the last spike is counted in every window that ends there. (Before [#40](https://github.com/rmems/SpikeStream.jl/pull/40) the end was `nextfloat(last(times))`.)

If there are zero windows, the function returns an empty `Vector` of the window named-tuple type (`WindowFeature[]`), not `NamedTuple[]`.

## Fixtures

`test/fixtures/spike_vectors.json` encodes these rules. Golden values for density windows and windowed features depend on the half-open vs inclusive distinction. [#40](https://github.com/rmems/SpikeStream.jl/pull/40) changed one case to match the new density rule: `spike_density` over `[0.0, 1.0]` went from `0.0` to `1.0`, and that case's normalized vector density slot went from `0.0` to `0.1`.

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `e98ffef` (main)*
