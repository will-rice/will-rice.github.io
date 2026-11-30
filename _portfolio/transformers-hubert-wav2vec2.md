---
title: "HuBERT & Wav2Vec2 in huggingface/transformers"
excerpt: "TensorFlow implementations of Meta's self-supervised speech models, merged into Hugging Face Transformers in 2021 across two PRs of about 2,250 lines each."
collection: portfolio
order: 4
---

**Pull requests:** [Adding TFWav2Vec2Model (#11617)](https://github.com/huggingface/transformers/pull/11617) · [Add TFHubertModel (#12206)](https://github.com/huggingface/transformers/pull/12206)

Wav2Vec2 and HuBERT are Meta's self-supervised speech models. They learn speech representations from unlabeled audio and fine-tune into strong ASR with little labeled data. When they landed in Hugging Face Transformers they were PyTorch-only. I wrote the TensorFlow implementations so TensorFlow users, including anyone deploying to TFLite, could load the same pretrained checkpoints.

| Model | PR | Merged | Size |
| --- | --- | --- | --- |
| [TFWav2Vec2](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/wav2vec2/modeling_tf_wav2vec2.py) | #11617 | June 2021 | +2,250 lines |
| [TFHubert](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/hubert/modeling_tf_hubert.py) | #12206 | July 2021 | +2,259 lines |

Each port covers the full model: the convolutional feature encoder over raw waveforms, the Transformer encoder, and the CTC head for speech recognition. The ports load PyTorch weights and match the PyTorch outputs, which Transformers' cross-framework tests check.

This work fed directly into production. At Spokestack, TFWav2Vec2 was the base of an on-device ASR system delivering real-time transcription on embedded hardware.
