## Headline

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- vLLM for AMD ROCm now supports Instinct MI300X and MI350 GPUs with AMD's portable device-all bundle.
- TheNoise v0.17.0 adds 3D mesh generation with Hunyuan3D-2.1, exporting STL and OBJ formats.
- MCP tools let external clients generate, retrieve, and cancel videos, and the video endpoint accepts a start image for image-to-video workflows.
- A local token usage log records one JSON line per LLM request with daily rollover and configurable retention.
- Automatic context sizing now accounts for AMD iGPU dedicated and shared memory, and on Linux respects cgroup v2 container limits.

## Breaking Changes

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- Setting `vllm.rocm_bin` to an old lemonade-sdk/vllm-rocm release tag now throws a runtime error on upgrade; set `vllm.rocm_bin` to `builtin` to restore the backend.
