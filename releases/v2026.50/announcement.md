## Lemonade v2026.50.0

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.50 is out: 3D mesh generation lands through TheNoise, MCP tools can now orchestrate video jobs, a local token usage log helps you keep tabs on what your models consume, and Ollama compatibility gets a serious upgrade.

### Breaking Changes

- `vllm.rocm_bin` no longer accepts old `lemonade-sdk/vllm-rocm` release tags (for example, `vllm0.20.1-rocm7.12.0-gfx1151`). Set it to `builtin` to avoid a startup error.
- The `telemetry.file` config key has been renamed to `telemetry.usage_log`. Rename it in your config to avoid a startup parse error.

### 3D mesh generation via TheNoise

`@fl0rianr` added mesh generation with Hunyuan3D-2.1 models — you can now produce STL and OBJ files through the new `POST /v1/3d/generations` endpoint with configurable octree resolution and triangle count.

### 🎬 MCP tools for video generation and cancellation

`@fl0rianr` added `lemonade_generate_video`, `lemonade_get_video`, and `lemonade_cancel_video` MCP tools, and extended the video endpoints to accept a start image for image-to-video generation on both TheNoise and stable-diffusion.cpp backends.

### 💾 Local token usage log

`@ramkrishna2910` added a local token usage log that writes one JSON line per LLM request to your config directory, with daily rollover, automatic pruning, and opt-in content capture — so you can dial in exactly how much detail you want to keep.

### Better Ollama compatibility

`@ramkrishna2910` fixed `/api/generate` to actually apply system and format fields, and made `/api/chat` enforce JSON schema constraints — so the endpoints now behave like Ollama does, not like they did before.

### Additional Improvements

- `@sreeram-11` updated vLLM ROCm to AMD's device-all portable bundles with MI300X (gfx942) and MI350 (gfx950) GPU support, and `@fl0rianr` helped with validation.
- `@sreeram-11` fixed the vLLM telemetry metrics parser for vLLM 0.19/0.20 so GPU cache usage shows up correctly in Prometheus.
- `@sreeram-11` renamed conflicting backend Prometheus labels to `exported_<name>` so duplicate-label scrape failures no longer kill your metrics.
- `@meghsat` fixed auto context size calculation on AMD iGPUs to use dedicated and shared memory, enabling larger models to fit.
- `@hunhoffe` made auto-tune respect cgroup v2 memory limits on Linux so containers with `--memory` flags no longer OOM.
- `@fl0rianr` changed the system-stats API so the GPUs array follows discovery order, making the first GPU the primary.
- `@mike2307` fixed non-streaming chat completions on reasoning models that return `content: null` from vLLM.
- `@mike2307` fixed cloud models losing `max_context_window` after load, and `@fl0rianr` added `max_model_len` as a fallback for vLLM-compatible cloud providers.
- `@fl0rianr` added a CI contract test suite that guards the public HTTP and WebSocket route surface against accidental breaking changes.

Check v2026.50.0 on GitHub Releases — I'd love to see what you build with 3D mesh generation and video MCP tools! https://github.com/lemonade-sdk/lemonade/releases
