# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Package | Role relative to SpikeStream.jl |
|---------|----------------------------------|
| **SpikeStream.jl** (this) | Spike-train feature extraction (Julia) |
| **[kinetic-signals](https://github.com/rmems/kinetic-signals)** | Continuous/kinetic signal features (Rust): Hurst, Hawkes, GBM surprise, entropy, volatility |
| **axon-encoder** | Continuous → spikes |
| **nir-rs** | NIR graph IR |
| **neuromod / hybrid-fusion** | Dynamics and ANN↔SNN orchestration |

No Cargo/Julia FFI between SpikeStream and kinetic-signals today — consume each API in the appropriate language or bridge at the application layer.

## Related

- [Architecture](Architecture)
- [Fixtures](Fixtures)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `5001d5e` (main)*
