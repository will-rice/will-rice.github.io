---
title: "Chatterbox TTS in vLLM-Omni"
excerpt: "Merged in-tree support for Resemble AI's Chatterbox into vLLM's omni-modality serving framework: a two-stage pipeline with chunked streaming, voice cloning, and real-time throughput at 64 concurrent requests."
collection: portfolio
order: 1
---

**Pull request:** [vllm-project/vllm-omni#8700](https://github.com/vllm-project/vllm-omni/pull/8700), merged November 2026

Resemble AI's Chatterbox is a widely used open text-to-speech model with built-in voices and transcript-free voice cloning, but the upstream package serves one request at a time through its own autoregressive loop and codec decoder. This contribution adds both checkpoints, Turbo and the English Original, to [vLLM-Omni](https://github.com/vllm-project/vllm-omni) as in-tree models that serve under the framework's native data plane.

## How it works

Both checkpoints run as the same two-stage pipeline:

- **Stage 0, token generation.** vLLM's `GPT2Model` (Turbo) or `LlamaModel` (Original) generates speech tokens from prompts whose embeddings carry the text and the reference conditioning. The Original's classifier-free guidance runs as a paired companion request through the existing guided scheduler.
- **Stage 1, waveform synthesis.** A flow decoder renders mel spectrograms and a HiFT vocoder renders the waveform, chunk by chunk under async streaming with a fixed left context and position-aligned flow noise.
- **Serving.** One adapter handles `/v1/audio/speech` in both complete and streamed form, the shared WebSocket sentence frontend, the built-in voice, and cloning from reference audio. Reference encoders batch every waiting request together on the GPU, and encoded references are kept in a shared speaker cache.

## Results

Measured on one H100, with the deploy profiles tuned per checkpoint:

- **Real time at 64 concurrent requests.** Turbo holds a median real-time factor of 0.74 with the built-in voice and 0.91 with a cloned voice, where the framework's existing TTS baselines pass 1.0 at the same concurrency.
- **Faster than upstream at one request.** Turbo reaches an RTF of 0.085 with CUDA graphs against the upstream package's 0.163, with word error rate and speaker similarity held within noise of upstream on the shared evaluator.
- **Verified against upstream.** The stage-1 tests run upstream's own flow inference and encoder forward over the same modules and assert bit-equality; batched rows match single rows to 1e-5.

The contribution is about 11,700 lines across 78 files, including the model code, the serving adapter, deploy profiles, benchmarks, and the test suites.
