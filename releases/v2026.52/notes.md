## Headline

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- llama.cpp, Gufo, and Loom backends now support parallel requests, allowing up to 8 simultaneous inference calls per loaded model.
- Reasoning effort selection is now available across llama.cpp, Gufo, and Loom backends with a native API parameter and a dynamic per-model menu in the GUI.
- API responses include an x_lemonade_context extension with per-request token accounting, showing cached and uncached prompt tokens, slot ID, and per-model context capacity.
- Context auto-sizing now accounts for multi-GPU setups, distributing context across devices for llama.cpp and enabling tensor-parallel context for vLLM on ROCm.

## Breaking Changes

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- The `vllm:rocm` key in `backend_versions.json` is replaced by `vllm:rocm-stable` and `vllm:rocm-nightly`; scripts and configs referencing the old key will not find a matching backend.
- An existing `bin/vllm/rocm` directory is renamed to `bin/vllm/rocm-nightly` at startup, and `/system-info` now reports two vLLM version entries instead of one.
