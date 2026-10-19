# Output Ranges

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Documented in README; tests and fixtures assert these. **Do not change without updating docs and fixtures.**

| API | Range / shape |
|-----|----------------|
| `spike_count` | integer `≥ 0` |
| `spike_density` | real `≥ 0` (`n / duration` with both bounds given, even for 0 or 1 spike; `0` if a bound is inferred and `n < 2`) |
| `isi_stats` | all fields `≥ 0` |
| `detect_bursts` | vector of `UnitRange{Int}` (maybe empty) |
| `windowed_spike_features` | `count, density, isi_mean, isi_cv, burst_count ≥ 0` |
| `normalized_feature_vector` | length 4, each in `[0, 1]` |

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `e98ffef` (main)*
