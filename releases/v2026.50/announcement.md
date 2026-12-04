## Lemonade v2026.50.3

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@release a quick patch today — two config things need attention, and `@sawansri` added Qwen4-35B-A3B on Loom so you can run it on Strix Halo and R9700 right away. Thanks `@jeremyfowers` for the help.

### Breaking Changes

- `vllm.rocm_bin` no longer accepts old `lemonade-sdk/vllm-rocm` release tags — set it to `builtin` instead.
- Managed llama.cpp `:cuda` builds now require NVIDIA driver R580 or newer; R575 and older will be blocked.

Check the full release on GitHub — https://github.com/lemonade-sdk/lemonade/releases
