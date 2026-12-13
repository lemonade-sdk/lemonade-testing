## Lemonade v2026.51.4

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.51.4 is out: Strata debuts as an experimental backend with 27 models; TheNoise gets Wan 2.2 video, Ideogram-4.6, and Windows CUDA; video models land their own tab in chat; the router ranks by cost; and the FLM NPU runtime becomes selectable from the GUI.

### 🧪 Strata backend with 27 models across four platforms

`@julianxhokaxhiu` added Strata v0.2.13 as an experimental backend — 27 models spanning Qwen3.6, Flash-Next, Swift, Coder, Unsloth, Gyro and ready-made NVFP4 families, with CUDA, ROCm, Metal and SYCL support and per-model GPU memory pool detection. Thanks `@iswaryaalex` and `@theCalcaholic` for the help.

### 🎬 TheNoise v0.20.0: Wan 2.2 video, Ideogram-4.6, Windows CUDA

`@bitgamma` brought Wan 2.2 I2V-A14B-Turbo, H3-Video-Turbo and Fibo-2.0-Edit-Turbo video models to TheNoise, added the Ideogram-4.6 image model, landed Windows x86_64 CUDA support (alongside Linux), and disabled the spatial upscaler by default for both image and video generation.

### 🎥 Video models get their own tab in chat

`@Bekhouche` made video models appear as "Video" in the chat model list with a dedicated filter tab — you can send prompts to a video model, watch it generate, stop or resume, and download the clip. The progress API reports stage, completed and total counts while the clip runs.

### 💸 Route to the cheapest model

`@Bekhouche` added a cost classifier and `cost_select` routing sugar — the router ranks candidates by `cost_input_per_million + cost_output_per_million` and sends your request to whichever is cheapest, falling back to the default model when no candidate has cost data. Thanks `@SlawomirNowaczyk` and `@meghsat` for wiring it up.

### 🔄 FLM NPU runtime switchable from the GUI

`@julianxhokaxhiu` added a runtime selector in the GUI (XRT vs HRX) with automatic download and verify — just pick your build and Lemonade swaps it in for you. Thanks `@fl0rianr` for the help.

### Additional Improvements

- `@fl0rianr` added conversation branching in the chat view — copy any message into a branch that keeps history up to that point.
- `@Izayauh` added thinking blocks (thinking_delta, signature_delta) to Anthropic `/v1/messages` streaming, and `@fl0rianr` fixed ping event re-emission so Claude Code won't idle-timeout on long prompt prefills.
- `@ramkrishna2910` fixed the desktop app preserving partial reasoning replies with completion warnings after reload.
- `@ramkrishna2910` added `--no-mmproj` support so a vision model can load text-only by omitting `--mmproj`.
- `@pwilkin` added Loom model bundle support from `extra_models_dir` so bundles can live alongside your custom models.
- `@fl0rianr` added Gufo vision projector (mmproj) checkpoint support in the GUI, and `@meghsat` fixed the router editor staying empty for collection.router models.

Check v2026.51.4 on GitHub Releases — I'd love to see what you build with Strata and cost-based routing! https://github.com/lemonade-sdk/lemonade/releases
