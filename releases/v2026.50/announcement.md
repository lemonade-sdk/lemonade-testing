## Lemonade v2026.50.2

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.50.2 is out: vLLM ROCm now supports Instinct MI300X and MI350 GPUs via AMD's device-all bundles, TheNoise adds 3D mesh generation, MCP tools let external clients manage video workflows, and a local token usage log is here.

### Breaking Changes

- The `vllm.rocm_bin` config option no longer accepts old `lemonade-sdk/vllm-rocm` GitHub release tags — set it to `builtin` instead.

### 🖥️ vLLM for AMD ROCm: Instinct MI300X and MI350

`@sreeram-11` switched the vLLM ROCm installation from the now-retired `lemonade-sdk/vllm-rocm` releases to AMD's device-all portable bundles, adding support for Instinct MI300X and MI350. `@fl0rianr` helped with the implementation.

Learn More: https://youtu.be/zfFuFRdyWgg

### 🧊 3D mesh generation via TheNoise

`@fl0rianr` upgraded TheNoise to v0.17.0 and added 3D mesh generation with Hunyuan3D-2.1 — exports to STL and OBJ formats are now available through the same `/v1/3d/generations` endpoint.

### 🎬 Video tools for MCP

`@fl0rianr` added `lemonade_generate_video`, `lemonade_get_video`, and `lemonade_cancel_video` to the MCP tool suite, and the POST `/videos` endpoint now accepts an optional start image for image-to-video workflows on both TheNoise and stable-diffusion.cpp.

### 📊 Local token usage log

`@ramkrishna2910` built a local token usage log that writes one JSON line per LLM request to `<config dir>/usage/usage-YYYY-MM-DD.jsonl`, with daily rollover, configurable retention (`max_size_mb` and `max_days`), and opt-in content capture — enabled via `telemetry.usage_log`.

### 💡 Smarter auto context sizing

`@meghsat` made AMD iGPU context sizing use dedicated and shared memory instead of OS-visible RAM, and `@hunhoffe` added cgroup v2 container limit detection on Linux so llama-server respects your container's `--memory` constraint.

### Additional Improvements

- `@mike2307` fixed cloud models losing max_context_window and added `max_model_len` as a fallback context-field for vLLM-compatible providers.
- `@mikemikimike` added a RoutingHelperLease so the validate endpoint keeps an LLM judge helper loaded during validation.
- `@itomek` fixed the GUI3 Monitor race condition where stale telemetry snapshots overwrote newer data.
- `@fl0rianr` added automatic backend recovery when Trellis disconnects, switched TheNoise endpoints to the queued job API, updated system-stats GPU ordering, and added API contract tests to CI.
- `@ramkrishna2910` fixed the CLI "Could not connect" error to include the server URL, fixed `/api/generate` to apply system and format fields, and renamed backend Prometheus labels to prevent duplicate-label scrape failures.
- `@sreeram-11` fixed the vLLM telemetry metrics parser to correctly read vLLM 0.19/0.20 metrics.

Check v2026.50.2 on GitHub Releases — I'd love to see what you build with the new 3D mesh and MCP video tools! https://github.com/lemonade-sdk/lemonade/releases
