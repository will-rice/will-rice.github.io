---
title: "PE-AV SyncNet"
excerpt: "SyncNet rebuilt on Meta's Perception Encoder Audio-Visual model, trained contrastively to score whether audio and lip movement are in sync."
collection: portfolio
order: 5
---

**Code:** [will-rice/pe-av-syncnet](https://github.com/will-rice/pe-av-syncnet)

Lip-sync models need a judge. SyncNet is the standard way to measure whether speech audio matches the lip movement on screen. This project rebuilds SyncNet on top of Meta's Perception Encoder Audio-Visual (PE-AV) model, a large pretrained encoder with joint audio and video representations.

## How it works

- **Pretrained encoder.** Audio and video clips are embedded with Hugging Face's `PeAudioVideo` model, and the synchronization score is a similarity between the learned embeddings.
- **Contrastive training.** Positives are the original, synchronized clips. Negatives are generated automatically by shifting audio against video in time, so any collection of talking-head videos becomes training data without labels.
- **Objective.** Binary cross-entropy on sync versus out-of-sync, tracked with validation loss and binary accuracy.

## Uses

- **Lip-sync evaluation.** Scoring generated talking-head video, the same role SyncNet similarity plays in the composite lip-sync metrics I use as a GRPO reward.
- **Detecting sync problems** in edited or post-produced video.
- **Deepfake screening**, where mismatched audio and mouth movement are a telltale sign.

## Engineering

Built with PyTorch Lightning, with multi-GPU training via DeepSpeed Stage 2, BF16 mixed precision, gradient checkpointing for the large encoder, Weights & Biases logging, and a typed Pydantic config.
