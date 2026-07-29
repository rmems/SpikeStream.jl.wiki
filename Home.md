# SpikeStream.jl

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Spike-stream feature extraction for spiking neural systems.**

**Version:** 0.1.0 | **Julia:** 1.9–1.12 | **License:** MIT OR Apache-2.0

SpikeStream.jl extracts statistics and SNN-friendly feature vectors from spike-event time streams. Kinetic / continuous signal dynamics (Hurst, Hawkes, GBM surprise, entropy, volatility) live in the Rust sibling **[kinetic-signals](https://github.com/Limen-Neural/kinetic-signals)** — not here.

## Public API

| Function | Role |
|----------|------|
| `spike_count` | Count spikes (optional time window) |
| `spike_density` | Spikes per unit time |
| `isi_stats` | Inter-spike interval mean/std/min/max/cv |
| `detect_bursts` | Contiguous short-ISI runs |
| `windowed_spike_features` | Rolling windows of features |
| `normalized_feature_vector` | Length-4 vector in `[0, 1]` |

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install and quick examples |
| [Project Structure](Project-Structure) | Layout and deps |
| [Architecture](Architecture) | Boundary vs kinetic-signals |
| [API Reference](API-Reference) | Function contracts |
| [Output Ranges](Output-Ranges) | Documented invariants |
| [Window Semantics](Window-Semantics) | Inclusive vs half-open |
| [Fixtures](Fixtures) | Frozen JSON tests (LIM-41) |
| [Benchmarks](Benchmarks) | BenchmarkTools suite |
| [Testing](Testing) | Unit + fixture tests |
| [CI and Quality](CI-and-Quality) | GHA matrix, format, Codecov |
| [Ecosystem](Ecosystem) | Sibling packages |
| [Glossary](Glossary) | Terms |

## Quick Start

```julia
using SpikeStream

spike_times = [0.001, 0.005, 0.009, 0.040, 0.042, 0.044, 0.090]

spike_count(spike_times)
spike_density(spike_times; t_start=0.0, t_end=0.1)
isi_stats(spike_times)
detect_bursts(spike_times; max_isi=0.004, min_spikes=3)
windowed_spike_features(spike_times; window_size=0.03, step=0.03)
normalized_feature_vector(spike_times; t_start=0.0, t_end=0.1, max_density=200.0)
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `d2229e2` (main, through PR #25)*
