## Lemonade v2026.50.5

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@release v2026.50.5 is out: a quick release today to fix the `vllm.rocm_bin` setting and add Qwen4 support to Gufo.

### Breaking Changes

- Setting `vllm.rocm_bin` to an old `lemonade-sdk/vllm-rocm` GitHub release tag (like `vllm0.20.1-rocm7.12.0-gfx1151`) now throws a runtime error — set it to `builtin` instead.

### 🤖 Qwen4 on Gufo with its own MTP head

`@jeremyfowers` added Qwen4-35B-A3B to the Gufo catalog with its own MTP head — just run `lemonade pull Qwen4-35B-A3B-Gufo` to try it.

Check v2026.50.5 on GitHub Releases — let me know how it works for you! https://github.com/lemonade-sdk/lemonade/releases
