## Headline

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- 3D mesh generation is now available through TheNoise 0.17.0, with Hunyuan3D-2.1 models producing STL and OBJ files.
- A configurable local token usage log writes one JSON line per LLM request to the config directory, with daily rollover, automatic pruning, and opt-in content capture.
- vLLM ROCm updated with MI300X and MI350 GPU support via AMD's device-all portable bundles.
- Better Ollama compatibility: /api/generate now applies system and format fields, and /api/chat enforces JSON schema constraints.
- New MCP tools let your clients generate, fetch, and cancel video jobs, including image-to-video through TheNoise and stable-diffusion.cpp.

## Breaking Changes

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- `vllm.rocm_bin` no longer accepts old `lemonade-sdk/vllm-rocm` release tags; set it to `builtin` to avoid a startup error.
- The `telemetry.file` config key was renamed to `telemetry.usage_log`; rename the key in your config to avoid a startup parse error.
