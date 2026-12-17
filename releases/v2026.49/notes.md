## Headline

- The new AMD Loom backend brings enhanced LLM performance to Strix Halo and Radeon AI PRO R9700, on Windows and Linux. Learn more: https://youtu.be/TlrvGTVDZR0
- Gufo is now natively supported on Windows!
- Video generation is now available. Wan 2.1 and Wan 2.2 models run on both the stable-diffusion.cpp and TheNoise backends.
- New MCP tools let your MCP clients manage models, check server health, generate audio, and search the web through Lemonade.

## Breaking Changes

- The `--backend cpu` and `--backend hybrid` options are no longer supported; pass `--backend npu` instead.
- All CPU and hybrid model IDs (e.g., Llama-3.2-1B-Instruct-CPU) were removed; use the new NPU model IDs (e.g., Llama-3.2-1B-Instruct-NPU).
- Checkpoint paths changed from onnx-ryzenai format to `*_rai_1.9.0_npu` format.
- `POST /v1/responses` on a router collection now returns 400 when given `previous_response_id`, `conversation`, or `item_reference`.
- `previous_response_id` is now marked as partially supported, since llama.cpp and router collections reject it.
- On Windows, `gufo:rocm` now binds to 127.0.0.1 instead of 0.0.0.0, so other machines can no longer reach it.
- Model REST API calls that set backend arguments (`llamacpp_args`, `whispercpp_args`, `merge_args`) now require the admin API key; the regular API key gets 403.
- `ModelManager` C++ API: `download_model()`, `register_model()`, `register_user_model()`, and `replace_options()` now require an `allow_backend_args` parameter.
- For OpenMOSS models, a non-empty `voice` field now triggers voice design instead of acting as a style instruction, so clients sending `voice=default` will get voice design.
- stable-diffusion.cpp now rejects `output_format=mp4`; use TheNoise for MP4 output.
- Loom model bundles cached before this release without a Quick start record in `info.json` will fail to load.
- The `kDefaultDevice` constant and `BundlePlan::preset` field were removed from the Loom public API.
