## Headline

- llama.cpp, Gufo, and Loom backends now support parallel requests, allowing up to 8 simultaneous inference calls per loaded model.
- Reasoning effort selection is now available across llama.cpp, Gufo, and Loom backends with a native API parameter and a dynamic per-model menu in the GUI.
- API responses include an x_lemonade_context extension with per-request token accounting, showing cached and uncached prompt tokens, slot ID, and per-model context capacity.
- Context auto-sizing now accounts for multi-GPU setups, distributing context across devices for llama.cpp and enabling tensor-parallel context for vLLM on ROCm.
- vLLM on ROCm now offers stable and nightly channels, selected with the rocm_channel setting.

## Breaking Changes

- vLLM on ROCm now defaults to the `stable` channel. Existing vLLM installs are kept as the `nightly` bundle, so the next vLLM install or model load downloads the stable bundle (~10 GB). To keep using your existing bundle, run `lemonade config set rocm_channel=nightly`. See the [vLLM ROCm channels guide](https://lemonade-server.ai/docs/guide/configuration/vllm/#rocm-channels).
- `bin/vllm/rocm` is renamed to `bin/vllm/rocm-nightly` at startup, and `/system-info` now reports separate `rocm-stable` and `rocm-nightly` versions under `vllm`.
