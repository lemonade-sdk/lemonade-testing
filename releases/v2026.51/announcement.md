## Lemonade v2026.51.5

@everyone v2026.51 is out: Strata debuts with 27 models, FLM 1.0.15 brings Qwen4-35B-A3B to the NPU, video generation lands right in chat, and the router now picks the cheapest model automatically!

### 🧪 Strata debuts with 27 models

`@julianxhokaxhiu` brought Strata v0.2.13 as an experimental backend: 27 models spanning Qwen3.6, Flash-Next, Swift, Coder, Unsloth, Gyro, and NVFP4 families across CUDA, ROCm, Metal, and SYCL. Strata backends are also on the ModelScope mirror. Thanks `@iswaryaalex` and `@theCalcaholic` for the help.

### ⚡ FLM 1.0.15: Qwen4-35B-A3B on the NPU

`@zaneni6` bumped FastFlowLM to v1.0.15 with new NPU models: Qwen4-35B-A3B (35B MoE vision with tool calling), MiniCPM5, and DFlash 2 drafts that speed up Qwen3.5 and Inkling. `@julianxhokaxhiu` also added a Runtime selector in the GUI to switch between XRT and HRX builds. Thanks `@fl0rianr` for the help.

### 🎬 Video models in chat, now with progress tracking

`@Bekhouche` added video as a selectable model kind with its own filter tab in the chat composer, so you can generate, stop, resume, and download clips in one place. The video progress endpoint reports stage, completed count, and total.

### 💥 TheNoise v0.20.0

`@bitgamma` added Wan2.2-I2V-A14B-Turbo and H3-Video-Turbo video models, the Fibo-2.0-Edit-Turbo image editing model, and the new Ideogram-4.6 image model. Windows gets CUDA support and long-path-safe installs, LTX models load again, and the spatial upscaler is now off by default so generation runs fast out of the box.

### 💰 Cost classifier picks the cheapest model

`@Bekhouche` added a `cost` classifier and `cost_select` routing sugar that ranks candidates by combined input and output cost and routes to the cheapest, falling back to `default_model` when no candidate has cost data. Thanks `@SlawomirNowaczyk` and `@meghsat` for the help.

### Additional Improvements

- `@jeremyfowers` added Qwen4-35B-A3B on Halogen and as Loom models.
- `@Bekhouche` added trajectory-signal routing conditions (`min_turns`, `max_turns`) and `gte`/`lte` numeric comparators for metadata.
- `@fl0rianr` added conversation branching in the chat view, `user_registered` in model-listing API responses, dynamic checkpoint fields in the Custom Model Editor, and heartbeat pings during long prefills in `/v1/messages`. Thanks `@meghsat` for the help.
- `@Izayauh` added thinking blocks to the Anthropic `/v1/messages` streaming adapter so reasoning content comes through. Thanks `@manderson240` and `@fl0rianr` for the help.
- `@itomek` set a Content-Security-Policy header for the desktop app. Thanks `@ramkrishna2910` for the help.
- `@superm1` migrated TLS from mbedTLS to OpenSSL 3.x, added OS-level locking for ROCm runtime cleanup, and excluded MI350 GPUs from Vulkan.
- `@ramkrishna2910` added `--no-mmproj` to load vision models text-only, and partial chat replies are now kept with visible completion warnings.
- `@pwilkin` added support for reading Loom model bundles from `extra_models_dir`. Thanks `@PCAssistSoftware` for the help.
- `@meghsat` fixed router JSON loading errors in the GUI.

Check v2026.51.5 on GitHub Releases. I'd love to see what you build with Strata and cost-based routing! https://github.com/lemonade-sdk/lemonade/releases
