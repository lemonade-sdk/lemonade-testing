## Lemonade v2026.50.4

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

@release this hotfix covers the `vllm.rocm_bin` breaking change and fixes the ModelScope checksums that were blocking installs, with a new CI check so it won't happen again.

### Breaking Changes

- Setting `vllm.rocm_bin` to an old `lemonade-sdk/vllm-rocm` GitHub release tag now throws a runtime error at startup — set it to `builtin` instead to use the new AMD device-all bundles.

### Additional Improvements

- `@jeremyfowers` fixed the broken ModelScope checksums for llama.cpp and re-uploaded the FastFlowLM Windows zips, and added a CI check so every backend pin-bump PR must include the hashes.

Check v2026.50.4 on GitHub Releases — happy to hear how it goes! https://github.com/lemonade-sdk/lemonade/releases
