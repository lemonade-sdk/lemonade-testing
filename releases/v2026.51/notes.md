## Headline

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- Strata v0.2.13 debuts as an experimental backend with 27 models across Qwen3.6, Flash-Next, Swift, Coder, Unsloth, Gyro, and NVFP4 families, on CUDA, ROCm, Metal, and SYCL.
- TheNoise v0.19.1 adds Windows CUDA support and Wan 2.2 models — I2V-A14B-Turbo, H3-Video-Turbo, and Fibo-2.0-Edit-Turbo — while disabling the spatial upscaler by default for image and video generation.
- Video generation is now selectable in the chat with its own filter tab, and the video progress endpoint reports stage, completed, and total.
- The router gains a cost classifier and cost_select sugar that ranks candidates by input and output cost, routing to the cheapest option.
- FLM NPU runtime is selectable from the GUI, letting you switch between XRT and HRX builds with automatic update and replace.

## Breaking Changes

### ⚠️ These notes are AI generated and will be revised by a human ⚠️

- The `upscale` parameter in image and video generation requests now defaults to false when not provided, so existing callers that relied on the upstream implicit default will no longer see upscaling.
