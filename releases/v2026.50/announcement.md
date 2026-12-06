## Lemonade v2026.50.7

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@release v2026.50.7 is out: streaming throughput in chat and benchmarks is now accurate, a Gufo model name bug that broke user recipes is fixed, and there are two breaking changes to be aware of.

### Breaking Changes

- The `vllm.rocm_bin` config option no longer accepts old `lemonade-sdk/vllm-rocm` GitHub release tags — set it to `builtin` instead to use AMD's device-all portable bundles.
- `lemonade bench --json` now outputs a v2 schema with `method` and `samples` fields on the `ttft_ms`, `pp_tps`, and `tps` objects — consumers still parsing the v1 schema will fail.

### Hotfixes

`@pwilkin` fixed streaming throughput calculations in chat and benchmarks by using backend timing and usage data — the numbers you see are now the real numbers. `@sofiageo` fixed a Gufo model name bug that sent the bare recipe name instead of the served name, causing user recipes to fail with a 404 "model not served" error.

Check v2026.50.7 on GitHub Releases — please let us know if you run into anything! https://github.com/lemonade-sdk/lemonade/releases
