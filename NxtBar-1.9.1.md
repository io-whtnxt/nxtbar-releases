# NxtBar 1.9.1

## Inference Speed row

- New popover-only **Inference Speed** field (Settings → host → Popover): live `PP 2,048/5,611 · Gen 93.6 t/s` while the Studio's oMLX works — decode rate plus prefill progress — and lifetime averages with an `avg` marker while idle. Untick Network and tick it to swap. Renders only when a server reports speed data; per-host choice, menu bar untouched.
- One honesty note: oMLX reports no live prefill rate, so live PP is progress counts; the PP rate appears only as an average when idle.
