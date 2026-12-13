## Headline

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- Strata v0.2.13 debuts as an experimental backend with 27 models across Qwen3.6, Flash-Next, Swift, Coder, Unsloth, Gyro, and NVFP4 families, on CUDA, ROCm, Metal, and SYCL.
- TheNoise v0.20.0 adds Wan 2.2 video models (I2V-A14B-Turbo, H3-Video-Turbo, Fibo-2.0-Edit-Turbo) and the Ideogram-4.6 image model, with Windows CUDA support and the spatial upscaler disabled by default for image and video generation.
- Video generation is now selectable in the chat with its own filter tab, and the video progress endpoint reports stage, completed, and total.
- The router gains a cost classifier and cost_select sugar that ranks candidates by input and output cost, routing to the cheapest option.
- FLM NPU runtime is selectable from the GUI, letting you switch between XRT and HRX builds with automatic update and replace.

## Breaking Changes

### ⚠️ These notes are AI generated and will be revised by a human ⚠️
