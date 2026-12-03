## Lemonade v2026.50.1

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.50.1 is out: vLLM now supports AMD's Instinct MI300X and MI350 GPUs via the portable device-all bundle, TheNoise adds 3D mesh generation with Hunyuan3D-2.1, MCP tools get full video controls, and a new local token usage log puts your LLM spend front and centre.

### Breaking Changes

- Setting `vllm.rocm_bin` to an old `lemonade-sdk/vllm-rocm` release tag now throws a runtime error on upgrade — set `vllm.rocm_bin` to `builtin` to restore the backend.

### 🖥️ vLLM for AMD Instinct MI300X / MI350

`@sreeram-11` switched the vLLM ROCm install from the discontinued GitHub releases to AMD's portable device-all bundle and added gfx942 (MI300X) and gfx950 (MI350) support. Thanks `@fl0rianr` for the help.

### 🧊 3D mesh generation with Hunyuan3D-2.1

`@fl0rianr` upgraded TheNoise to v0.17.0 and added mesh generation with Hunyuan3D-2.1, exporting STL and OBJ formats for your 3D pipelines.

### 🎬 MCP video generation, retrieval, and cancellation

`@fl0rianr` added `lemonade_generate_video`, `lemonade_get_video`, and `lemonade_cancel_video` MCP tools, and the `/videos` REST endpoint now accepts a start image for image-to-video workflows.

### 📊 Local token usage log

`@ramkrishna2910` added a per-day JSON log (`<config>/usage/usage-YYYY-MM-DD.jsonl`) with daily rollover and configurable retention — you can't optimise what you can't measure.

### 💾 Smarter auto context sizing

`@meghsat` made the auto context size calculation account for AMD iGPU dedicated and shared memory, and `@hunhoffe` made Linux respect cgroup v2 container limits — larger models now fit on more machines.

### Additional Improvements

- `@fl0rianr` added engine variant grouping to the GUI model list, a Convert to Custom / Restore Built-in workflow, and a `POST /models/unregister` route.
- `@ramkrishna2910` fixed system and format field application on `/api/generate`, Prometheus backend label renaming, and added per-backend metrics prefixes.
- `@sreeram-11` and `@sunilmehta-si` fixed the vLLM telemetry metrics parser for v0.19/0.20.
- `@mike2307` added `max_model_len` as a context-window fallback for vLLM-compatible cloud providers.
- `@itomek` fixed a race condition in the GUI3 Monitor that could let stale telemetry overwrite newer snapshots.

Check v2026.50.1 on GitHub Releases — happy to see what you build with 3D mesh generation and MCP video tools! https://github.com/lemonade-sdk/lemonade/releases/tag/v2026.50.1
