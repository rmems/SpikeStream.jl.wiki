# Output Ranges

Documented in README; tests and fixtures assert these. **Do not change without updating docs and fixtures.**

| API | Range / shape |
|-----|----------------|
| `spike_count` | integer `≥ 0` |
| `spike_density` | real `≥ 0` |
| `isi_stats` | all fields `≥ 0` |
| `detect_bursts` | vector of `UnitRange{Int}` (maybe empty) |
| `windowed_spike_features` | `count, density, isi_mean, isi_cv, burst_count ≥ 0` |
| `normalized_feature_vector` | length 4, each in `[0, 1]` |

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `d2229e2` (main)*
