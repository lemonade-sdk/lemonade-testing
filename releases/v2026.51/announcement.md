## Lemonade v2026.51.0

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.51 is out: Strata debuts as an experimental backend with 27 models; TheNoise gets Windows CUDA and three new Wan 2.2 families; video generation gets its own chat tab; the router can now rank by cost; and FLM runtime is switchable from the GUI.

### Breaking Changes

- The `upscale` parameter in image and video generation requests now defaults to `false` — callers that relied on the upstream implicit default will no longer see upscaling unless they set it explicitly.

### 🔬 Strata v0.2.13

`@julianxhokaxhiu` brought in Strata as an experimental backend with 27 models spanning Qwen3.6, Flash-Next, Swift, Coder, Unsloth, Gyro, and NVFP4 families, across CUDA, ROCm, Metal, and SYCL. Thanks `@iswaryaalex` and `@theCalcaholic` for the integration work.

### 💥 TheNoise v0.19.1 with Windows CUDA

`@bitgamma` bumped TheNoise to v0.19.1 with Windows CUDA support, added the Wan 2.2 I2V-A14B-Turbo, H3-Video-Turbo, and Fibo-2.0-Edit-Turbo families, and disabled the spatial upscaler by default for image and video generation.

### 🎬 Video generation in chat

`@fl0rianr` added video as a selectable model kind in the chat composer so you can generate, display, stop, resume, and download clips right from chat — with its own filter tab. `@Bekhouche` added a progress field (`stage`, `completed`, `total`) to `GET /v1/videos/{id}` so you can follow the generation in real time.

### 💰 Cost-based routing

`@Bekhouche` added a cost classifier and `cost_select` sugar that ranks candidates by `cost_input_per_million + cost_output_per_million` and routes to the cheapest option, falling back to `default_model` when no candidate has cost data. Thanks `@SlawomirNowaczyk` and `@meghsat` for the help.

### ⚙️ FLM runtime switcher

`@julianxhokaxhiu` added a Runtime selector in the GUI and a new `flm.runtime` config key that lets you switch between XRT and HRX builds — it downloads and verifies the selected build before replacing the installed one. Thanks `@fl0rianr`.

### Additional Improvements

- `@Bekhouche` added `min_turns`/`max_turns` and `gte`/`lte` metadata comparators for trajectory-signal routing.
- `@Izayauh` added thinking blocks (`thinking_delta`, `signature_delta`) to Anthropic-compatible streaming with thanks to `@manderson240` and `@fl0rianr`.
- `@fl0rianr` added conversation branching in the GUI chat view and Gufo vision projector support, plus updated the Custom Model Editor to use dynamic checkpoint fields from `/system-info`.
- `@superm1` migrated TLS from mbedTLS to OpenSSL 3.x across the codebase, added OS-level locking for TheRock cleanup, excluded MI350 GPUs from Vulkan, and updated the vLLM device summary.
- `@itomek` set a Content-Security-Policy for the desktop app, fixed sd-cpp timeouts on dropped connections, and restored partial chat replies after reload.
- `@pwilkin` added Loom model bundle support from `extra_models_dir`.
- `@ramkrishna2910` added `--no-mmproj` to load vision models text-only and fixed partial reply handling.
- `@jeremyfowers` bumped Halogen and added Qwen4-35B-A3B with draft head support.
- `@sawansri` restricted container mounts to regular files and directories only.
- `@zaneni6` updated FLM NPU to v1.0.15, `@fl0rianr` added `user_registered` to model-listing API responses, `@bitgamma` disabled torch.compile by default for Windows ROCm, and `@superm1` removed unused CI runners.

Check v2026.51.0 on GitHub Releases — fire up Strata and cost_select and tell me what you build! https://github.com/lemonade-sdk/lemonade/releases
