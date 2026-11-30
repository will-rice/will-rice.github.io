---
permalink: /
title: "Will Rice"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm a machine learning engineer who takes speech and audio research from paper to production. The models that matter usually work fine in a notebook and nowhere near fast enough to ship; closing that gap is the thing I do best.

Right now that means real-time multimodal voice agents: audio-driven talking-head and lip-sync models, with cascade ASR → LLM → streaming TTS pipelines feeding a diffusion-transformer renderer, delivered over WebSocket to interactive avatars. I architected the in-house TTS and STT serving stack behind them on multi-GPU infrastructure, replacing vendor speech APIs, with Whisper served on vLLM. The work is step distillation (DMD2) with adversarial refinement, TensorRT and PyTorch kernel-level tuning, and GPU batching and backpressure that hold multiple concurrent real-time streams per device, plus the evaluation layer that keeps quality from quietly degrading while you optimize for speed.

Before that, eight years across the speech stack: expressive multi-speaker TTS datasets and novel speaker generation at Worbler, on-device ASR, NLU and noise reduction for TTS data at Spokestack, and TTS and NLU prototypes at Pylon.

I contributed the TensorFlow implementations of HuBERT and Wav2Vec2 to [huggingface/transformers](https://github.com/huggingface/transformers), and maintain [vadkit](https://github.com/will-rice/vadkit) and [denoisers](https://github.com/will-rice/denoisers). Most recently I added in-tree support for Resemble AI's Chatterbox to [vLLM-Omni](https://github.com/vllm-project/vllm-omni/pull/8700), vLLM's omni-modality serving framework, where it stays real time at 64 concurrent requests on one H100. I also published [whisper-tiny-grpo](https://huggingface.co/wrice/whisper-tiny-grpo), RL post-training of Whisper with GRPO using word error rate as the reward, which cuts held-out WER from 0.97 to 0.62 across 81 Common Voice locales.

On Kaggle I'm a Competitions Expert, most recently with a gold medal in the 2026 AI Agent Security competition (15th of 4,186 teams).

See the full [resume](/resume/), [projects](/projects/), and [posts](/posts/).

**Open to consulting on voice agents, speech, and inference optimization.** Reach me at [wrice20@gmail.com](mailto:wrice20@gmail.com).
