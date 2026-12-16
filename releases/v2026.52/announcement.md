## Lemonade v2026.52.0

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@everyone v2026.52.0 is out: backends can now handle up to 8 parallel requests, reasoning effort gets a granular menu, every API response carries token accounting, and multi-GPU context auto-sizing is here.

### Breaking Changes

- The `vllm:rocm` key in `backend_versions.json` is gone — use `vllm:rocm-stable` or `vllm:rocm-nightly` instead.
- If you had a `bin/vllm/rocm` directory, it's now `bin/vllm/rocm-nightly`, and `/system-info` reports two vLLM entries instead of one.

### ⚡ Parallel requests up to 8

`@fl0rianr` added `parallel_requests` (1–8) to `POST /v1/load` and the `--parallel-requests` CLI flag so llama.cpp, Gufo, and Loom can run multiple chat requests at once, each with its own context allocation — and the health endpoint now tells you how many parallel slots a model is using.

### 💭 Reasoning effort selection

`@fl0rianr` brought a per-model reasoning effort menu beyond the old binary On/Off, with native capability discovery for llama.cpp, GUFO, and Loom, a dynamic thinking menu in the GUI, and a `reasoning_effort` parameter on the `/v1/chat/completions` API.

### 💰 Token accounting in API responses

`@fl0rianr` added an `x_lemonade_context` extension to chat completion responses (both streaming and non-streaming) that exposes total, cached, and uncached prompt tokens, slot ID, retained context tokens, and per-model context capacity across all backends.

### 🖥️ Multi-GPU context auto-sizing

`@fl0rianr` made context auto-tuning work across multiple GPUs for llama.cpp (CUDA, ROCm, Vulkan) with PCI-based detection, and added tensor-parallel context sizing for vLLM on ROCm.

### Additional Improvements

- `@superm1` added a `loom:system` backend for distro-packaged Loom with automatic fallback to the managed HRX backend.
- `@mike2307` made cloud discovery fetch `/v1/model/info` to fill in reasoning effort tiers, modalities, and temperature support.
- `@PCAssistSoftware` added collapsible per-file paths with copy buttons to the Files tab in the GUI.
- `@meghsat` hid the context size setting in the GUI for backends that don't support it.
- `@zaneni6` improved Docker NPU passthrough docs, fixed FLM on Windows paths with parentheses, improved FastFlowLM logging, and bumped FLM to v1.0.16.
- `@blackdeathdrow` fixed the Strata server returning 401 when `STRATA_API_KEY` is set in the environment.
- `@iswaryaalex` fixed Strata downloads on ModelScope by adding SHA-256 checksums.
- `@fl0rianr` and `@siavashdev` added Podman rootless support for container backends, plus fixed the router to serve resident models immediately during other model loads, bumped TheNoise to v0.20.1, and widened the model visibility filter for experimental backends.
- `@RedFox-Fr` fixed the bundled code-debug benchmark scenario to prevent empty responses.

Check v2026.52.0 on GitHub Releases — I'd love to see what you build with parallel requests and reasoning effort selection! https://github.com/lemonade-sdk/lemonade/releases
