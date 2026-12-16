## Lemonade v2026.51.5

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.51 is out: Strata debuts with 27 new models, video generation lands right in chat, the router now picks the cheapest model automatically, and TheNoise adds Windows CUDA + Ideogram-4.6!

### 🧪 Strata debuts with 27 models

`@julianxhokaxhiu` brought Strata v0.2.13 as an experimental backend — 27 models spanning Qwen3.6, Flash-Next, Swift, Coder, Unsloth, Gyro, and NVFP4 families across CUDA, ROCm, Metal, and SYCL. Thanks `@iswaryaalex` and `@theCalcaholic` for the help.

### 🎬 Video models in chat, now with progress tracking

`@Bekhouche` added video as a selectable model kind with its own filter tab in the chat composer, so you can generate, stop, resume, and download clips in one place. The video progress endpoint reports stage, completed count, and total so you know exactly where things stand.

### 💥 TheNoise v0.20.0 with Windows CUDA and Ideogram-4.6

`@bitgamma` added Wan 2.2 video models (I2V-A14B-Turbo, H3-Video-Turbo, Fibo-2.0-Edit-Turbo) and the new Ideogram-4.6 image generation model to TheNoise — Windows gets CUDA support, and the spatial upscaler is disabled by default now so generation runs fast out of the box.

### 💰 Cost classifier picks the cheapest model

`@Bekhouche` added a new `cost` classifier and `cost_select` routing sugar — ranks candidates by their combined input and output cost and routes to the cheapest, falling back to `default_model` when no candidate has cost data. Thanks `@SlawomirNowaczyk` and `@meghsat` for the help.

### ⚡ FLM runtime selector in the GUI

`@julianxhokaxhiu` added a Runtime selector in the GUI and a new `flm.runtime` config key so you can switch between XRT and HRX builds of FastFlowLM — it reuses the existing update mechanism to download and verify the selected build before replacing the installed one. Thanks `@fl0rianr` for the help.

### Additional Improvements

- `@Bekhouche` added native trajectory-signal routing conditions (`min_turns`, `max_turns`) and `gte`/`lte` numeric comparators for metadata.
- `@julianxhokaxhiu` added conversation branching in the chat view — copy any message and branch with full history. Thanks `@meghsat` for the help.
- `@Izayauh` added thinking blocks and ping events to the OpenAI-to-Anthropic streaming adapter so reasoning content comes through. Thanks `@manderson240` and `@fl0rianr` for the help.
- `@itomek` set a Content-Security-Policy header for the Tauri desktop app. Thanks `@ramkrishna2910` for the help.
- `@superm1` migrated TLS from mbedTLS to OpenSSL 3.x, added OS-level locking for ROCm runtime cleanup, and excluded MI350 GPUs from Vulkan support.
- `@ramkrishna2910` added `--no-mmproj` to load vision models text-only, and preserves partial chat replies with visible completion warnings after reload.
- `@fl0rianr` added `user_registered` to model-listing API responses and dynamic checkpoint fields in the Custom Model Editor.
- `@pwilkin` added support for reading Loom model bundles from `extra_models_dir`. Thanks `@PCAssistSoftware` for the help.

Check v2026.51.5 on GitHub Releases — I'd love to see what you build with the new Strata backends and cost-based routing! https://github.com/lemonade-sdk/lemonade/releases
