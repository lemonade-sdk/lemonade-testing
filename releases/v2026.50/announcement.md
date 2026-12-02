## Lemonade v2026.50.0

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.50 is out: AMD Instinct MI300X and MI350 join vLLM with a single portable bundle; TheNoise adds 3D mesh generation and MCP tools can now create and cancel videos; your token usage is logged locally; and auto context sizing respects AMD iGPU memory and Linux cgroup limits.

### Breaking Changes

- Prometheus labels `device`, `model_name`, `recipe`, `checkpoint`, and `type` from backends are now prefixed with `exported_` to avoid duplicate-label scrape failures — Prometheus will finally accept Lemonade's /metrics endpoint.

### ⚡ Instinct MI300X + MI350 with vLLM

`@sreeram-11` switched the vLLM ROCm install from stale GitHub releases to AMD's device-all portable bundles and added gfx942 (MI300X) and gfx950 (MI350), so those cards run right out of the box. Thanks `@fl0rianr` for the help.

### 🔮 3D mesh generation in TheNoise

`@fl0rianr` upgraded TheNoise to v0.17.0 with Hunyuan3D-2.1, exporting STL and OBJ files through `POST /v1/3d/generations`.

### 🎬 MCP video tools

`@fl0rianr` added `lemonade_generate_video`, `lemonade_get_video`, and `lemonade_cancel_video` to the MCP tool suite, and the POST /videos endpoint now accepts a start image for image-to-video workflows on both TheNoise and stable-diffusion.cpp.

### 📝 Local token usage log

`@ramkrishna2910` added a per-request JSONL log at `<config>/usage/usage-YYYY-MM-DD.jsonl` with daily rollover, configurable retention, and opt-in content capture — under `telemetry.usage_log`.

### 🧠 Smarter context sizing on AMD and Linux

`@meghsat` made AMD iGPU context sizing use dedicated and shared memory instead of only OS-visible RAM, and `@hunhoffe` had auto-tune on Linux pick the smaller of host RAM and cgroup v2 free memory, preventing OOM-kills in containers.

### Additional Improvements

- `@ramkrishna2910` fixed Prometheus label parsing and added per-backend metric prefixes; `@sreeram-11` fixed the vLLM metrics parser for v0.19/0.20; `@ramkrishna2910` fixed POST /api/generate and /api/chat to actually apply system and format fields; `@ramkrishna2910` added the target host and port to the "Could not connect" error message.
- `@meghsat` fixed non-streaming chat 500s when reasoning models return `content: null`.
- `@fl0rianr` moved TheNoise image generation to the queued job API with render deadlines, retry-on-429, and proper cancel-on-deadline; `@fl0rianr` fixed Trellis 3D to catch transport errors and auto-reset on disconnect.
- `@mike2307` fixed cloud models losing context window on re-load and added `max_model_len` for vLLM-style cloud providers.
- `@itomek` fixed stale Monitor polls overwriting newer telemetry with a generation counter and a bounded timeout.
- `@fl0rianr` added engine variant grouping to the GUI model list and a Convert to Custom / Restore Built-in workflow.
- `@fl0rianr` added an API contract test to CI, fixed system-stats to follow device discovery order, and added a POST /api/v1/models/unregister route.

Check v2026.50.0 on GitHub Releases — I'd love to see what you build with 3D mesh generation! https://github.com/lemonade-sdk/lemonade/releases
