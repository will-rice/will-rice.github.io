---
permalink: /resume/
title: "Resume"
author_profile: true
redirect_from:
  - /cv/
---

**Machine Learning Engineer: Voice Agents, Speech & Audio, Multimodal Inference Optimization**

Remote, US-based · [wrice20@gmail.com](mailto:wrice20@gmail.com) · [LinkedIn](https://www.linkedin.com/in/william-rice/) · [GitHub](https://github.com/will-rice) · [Hugging Face](https://huggingface.co/wrice) · [Kaggle](https://www.kaggle.com/willrice)

## Experience

### Lip Sync Engineer, Daugherty Enterprises and Foundation
*Contract · Remote · Jan 2026 – Present*

- Lead the lip-sync workstream, setting technical direction, designing architecture, and defining the roadmap, which accelerated project milestones.
- Architected real-time multimodal voice agents with audio-driven talking-head avatars: cascade ASR → LLM → streaming TTS pipelines feeding a diffusion-transformer renderer, delivered as fMP4 over WebSocket to interactive avatar applications. Built in PyTorch and deployed with TensorRT.
- Architected and deployed a scalable in-house text-to-speech (TTS) and speech-to-text (STT) serving stack on multi-GPU infrastructure, replacing vendor speech APIs and eliminating external licensing costs.
- Built end-to-end TypeScript streaming speech pipelines with a Whisper vLLM backend, integrating endpointing, voice activity detection (VAD), partial transcription, and beam-search/connectionist temporal classification (CTC) decoding for low-latency speech processing.
- Optimized lip-sync inference latency through two-step distillation (DMD2 with adversarial refinement), a distilled variational autoencoder (VAE), FP8 quantization, TensorRT, and PyTorch kernel-level tuning, enabling real-time lip synchronization on target devices.
- Design and implement multi-user batching, backpressure handling, and GPU scheduling in asynchronous FastAPI services using Python asyncio, sustaining concurrent real-time streams per device.
- Design composite lip-sync metrics (SyncNet similarity, identity verification with ArcFace, learned mouth quality, and video quality assessment) and integrate them as a Group Relative Policy Optimization (GRPO) reward in the denoising rollout, improving audio-video alignment during training.

### Automatic Speech Recognition Consultant, Eluve
*Contract · Remote · Dec 2024 – Apr 2025*

- Fine-tuned Whisper on code-mixed Indonesian/English medical speech data, improving automatic speech recognition (ASR) accuracy for clinical notes.

### Machine Learning Engineer, Worbler AI
*Full-time · Remote · Sep 2023 – Apr 2026*

- Trained and optimized generative talking-head models on GPU for lip synchronization to arbitrary audio, producing realistic audio-synchronized facial movement.
- Built a large language model (LLM) system with the OpenAI API, using structured outputs to generate templates that power an internal video generation system, which streamlined the video-creation workflow.
- Optimized the LLM system with a Python closed loop that iteratively refined prompts, using an LLM-as-a-judge to score template quality, which improved template accuracy and consistency.
- Built an embedding-based retrieval service in FastAPI using Sentence Transformers, matching text embeddings of track metadata to improve music selection for video template generation.
- Developed novel speaker generation for user-customized TTS voices.
- Curated a diverse, expressive TTS dataset from 300+ speakers, expanding voice and prosody coverage to strengthen model training and improve speech naturalness.

### Machine Learning Engineer, Spokestack
*Full-time · Remote · Jan 2020 – Sep 2023*

- Built and shipped the open-source [Spokestack Python](https://github.com/spokestack/spokestack-python) library for embedded speech applications using Python and Cython, with on-device wake word, ASR, and NLU.
- Shipped an on-device ASR system built on TFWav2Vec2, delivering real-time transcription on embedded hardware.
- Trained and shipped Natural Language Understanding (NLU) models using TensorFlow and TensorFlow Lite, meeting strict on-device latency and memory constraints for accurate intent detection.
- Built the NLU training library incorporated into the production AutoML system.
- Developed a noise-reduction model using PyTorch to clean TTS training data, improving synthesized speech clarity and reducing artifacts in the final output.

### Machine Learning Engineer, Pylon AI
*Full-time · Chattanooga, TN · Apr 2019 – Jan 2020*

- Researched and implemented a TTS prototype and carried it from research to production.
- Prototyped an audio-generation model using Generative Adversarial Networks (GANs) in TensorFlow, demonstrating the feasibility of generating realistic audio.

### Graduate Research Assistant, University of Tennessee at Chattanooga
*Chattanooga, TN · Aug 2018 – Aug 2019*

- Achieved the first successful application of GANs to ground-penetrating radar (GPR) data using TensorFlow, generating realistic subsurface features.
- Built an automated synthetic data pipeline generating physics-based GPR training data on a high-performance computing (HPC) cluster, reducing data-creation time and enabling faster model training.
- Deployed an underground object detection system to an edge device for on-site inference.

### Machine Learning Intern, Pylon AI
*Internship · Chattanooga, TN · Sep 2017 – Apr 2019*

- Researched and implemented a sequence-to-sequence Named Entity Recognition (NER) model using TensorFlow, improving the accuracy of entity extraction.
- Implemented intent classification with hierarchical attention networks using Python and TensorFlow, improving the reliability of user intent detection.
- Improved and optimized the production intent/slot NLU model, increasing intent classification and slot-filling accuracy.

## Open Source

- **[vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni): Chatterbox TTS.** Added in-tree support for Resemble AI's Chatterbox (Turbo and Original) to vLLM's omni-modality serving framework in [#8700](https://github.com/vllm-project/vllm-omni/pull/8700): a two-stage speech-token and flow-decoder pipeline with chunked streaming, classifier-free guidance, and batched voice cloning, real time at 64 concurrent requests on one H100.
- **[huggingface/transformers](https://github.com/huggingface/transformers): HuBERT & Wav2Vec2 (TensorFlow).** Added [TFHubert](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/hubert/modeling_tf_hubert.py) and [TFWav2Vec2](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py), TensorFlow implementations of Meta's self-supervised speech models.
- **[vadkit](https://github.com/will-rice/vadkit) (TypeScript).** Voice activity detection library (FireRedVAD, Silero, FSMN-VAD, WebRTC) behind one streaming API for endpointing.
- **[whisper-rl](https://github.com/will-rice/whisper-rl).** RL post-training of Whisper with GRPO, using word error rate as the reward. The published model, [wrice/whisper-tiny-grpo](https://huggingface.co/wrice/whisper-tiny-grpo), cuts held-out WER from 0.97 to 0.62 and CER from 0.58 to 0.28 against base Whisper-tiny on the Common Voice test set, improving 69 of 81 locales.
- **[pe-av-syncnet](https://github.com/will-rice/pe-av-syncnet).** Reimplementation of SyncNet on Meta's Perception Encoder Audio-Visual representations for lip-sync evaluation.
- **[denoisers](https://github.com/will-rice/denoisers) (PyTorch).** Library of waveform audio denoisers for speech enhancement.
- **[spokestack-python](https://github.com/spokestack/spokestack-python).** Python library for embedded speech applications: on-device wake word, ASR, and natural language understanding.

## Publications

- **Enhanced Underground Object Detection with Conditional Adversarial Networks.** Will Rice, Maxwell Omwenga, Dalei Wu, Yu Liang. ISSAT International Conference on Data Science and Intelligent Systems (DSIS), Las Vegas, Aug 2019. [DSIS19-59](https://www.issatconferences.org/Abstracts/DSIS/Content_DSIS/content_DSIS_19/59.html)
- **Applying Generative Adversarial Networks to Intelligent Subsurface Imaging and Identification.** M.Sc. thesis, University of Tennessee at Chattanooga, May 2019. [scholar.utc.edu/theses/595](https://scholar.utc.edu/theses/595/)

## Awards

- **Kaggle Competition Gold Medal, 2026 AI Agent Security: Multi-Step Tool Attacks** (15th of 4,186 teams). Red-teamed LLM agents, discovering multi-step tool-misuse attacks via automated prompt optimization against a judge. [Code](https://github.com/will-rice/ai-agent-security-2026)
- **Kaggle Competition Silver Medal, 2026 NeuroGolf Championship** (78th of 2,963 teams). Orchestrated agent fleets generating minimal ONNX solvers for ARC-AGI tasks, gated on a 5,000-sample corpus.
- **Kaggle Competitions Expert**, ranked 541 of 217,590.
- **3rd Place, Graduate Research Poster**, 2019 CECS Technology Symposium: "Edge Computing Enabled Cognitive Portable GPR."

## Education

- **M.Sc. Computer Science**, University of Tennessee at Chattanooga, 2016 – 2019
- **B.Sc. Interdisciplinary Studies**, East Tennessee State University, 2014 – 2016

## Technologies

- **Languages:** Python, Rust, C/C++, SQL, TypeScript
- **Frameworks:** PyTorch, PyTorch Lightning, Hugging Face, TensorFlow, TFLite, Scikit-Learn, OpenCV, FastAPI, Gradio
- **Speech & Audio:** Automatic Speech Recognition (ASR/STT), Text-to-Speech (TTS), wake word & keyword spotting, voice activity detection, speech enhancement, neural audio codecs
- **Modeling:** Deep learning, generative and multimodal models (Diffusion, Transformer, GAN, VAE), Self-Supervised Learning, Reinforcement Learning, Natural Language Understanding (intent/slot, NER)
- **Inference & Optimization:** TensorRT, TensorRT-LLM, vLLM, vLLM-Omni, ONNX Runtime, FP8 quantization, distillation
- **LLM Systems:** Voice agents, agents and tool use, MCP servers, structured outputs, coding agents (Claude Code, Codex, etc.)
- **Training & Infrastructure:** Distributed training (DDP, FSDP, DeepSpeed), Weights & Biases, Ray, Docker, CI/CD, observability, Linux, AWS, GCP
