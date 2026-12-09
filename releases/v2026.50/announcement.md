## Lemonade v2026.50.10

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@release v2026.50.10 is out: Qwen4-35B-A3B lands on Loom, Halogen gets a draft checkpoint, and `lemonade bench --json` gets a more detailed schema.

### Breaking Changes

- The `vllm.rocm_bin` config key no longer accepts an old `lemonade-sdk/vllm-rocm` GitHub release tag — the server throws a runtime error at startup. Set it to `builtin` instead.
- `lemonade bench --json` fields `ttft_ms`, `pp_tps`, and `tps` are now objects with a method string and samples count instead of plain numbers, and the model object carries a `metrics_version` key — consumers expecting the v1 schema will break.

### 🤖 Qwen4-35B-A3B joins Loom and llama.cpp

`@jeremyfowers` added Qwen4-35B-A3B entries to the Loom catalog — three new quantizations alongside the original so you can pick the right balance of speed and quality. Loom users with Strix Halo or an R9700 should go `lemonade pull Qwen4-35B-A3B-Loom` for the fastest speeds, and llama.cpp users on any platform can grab `lemonade pull Qwen4-35B-A3B-GGUF`.

### Additional Improvements

- `@jeremyfowers` bumped the Halogen backend to 0.22.4, added Qwen4-35B-A3B-Halogen, and introduced a `draft` checkpoint for speculative decoding.
- `@ramkrishna2910` lowered Loom's VRAM detection threshold so the Radeon AI PRO R9700 (~29.9 GiB usable) is properly recognized as radeon-r9700 instead of falling back to gfx1201-16gb.

Check v2026.50.10 on GitHub Releases — I'd love to see your Qwen4 results! https://github.com/lemonade-sdk/lemonade/releases
