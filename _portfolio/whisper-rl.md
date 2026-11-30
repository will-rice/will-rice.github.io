---
title: "Whisper RL"
excerpt: "RL post-training of Whisper with GRPO, using word error rate as the reward. Cuts WER from 0.97 to 0.62 on the Common Voice 26 test set across 81 locales, with the largest gains on low-resource languages."
collection: portfolio
order: 2
---

**Code:** [will-rice/whisper-rl](https://github.com/will-rice/whisper-rl) · **Model:** [wrice/whisper-tiny-grpo](https://huggingface.co/wrice/whisper-tiny-grpo)

Supervised fine-tuning teaches Whisper to match one reference transcript token by token. The metric that actually matters for ASR is word error rate, and WER isn't differentiable. This project optimizes it directly with reinforcement learning, using Group Relative Policy Optimization (GRPO) across every Common Voice locale Whisper has a language token for.

## How it works

For each audio clip in a batch:

1. **Sample a group.** Draw several transcriptions from the current policy with temperature sampling. The clip's language is pinned from its Common Voice locale into Whisper's decoder prompt, because Whisper's own language detection mislabels lower-resource clips.
2. **Score.** Reward each transcription with negative WER against the reference, after text normalization.
3. **Group-relative advantages.** Center and scale rewards within each group, so the group mean is the baseline and no value network is needed.
4. **Policy update.** Optimize the clipped GRPO objective on per-token log-probabilities, with a per-token KL penalty toward a frozen copy of the original model.

Training streams Common Voice with audio decoded and featurized in the dataloader workers, so full splits train with flat memory. It's built on PyTorch Lightning with a Pydantic config, and the reward, advantage, and loss math is unit tested. Newer Common Voice releases are only distributed through the Mozilla Data Collective, so the repo includes an ingest pipeline that turns the per-locale archives into a streamable parquet index without copying audio.

## Results

`openai/whisper-tiny` fine-tuned with GRPO, evaluated on the **Common Voice 26.0 test split**: 4,800 clips round-robin across 81 locales, greedy decoding, corpus-level rates.

| | WER | CER |
| --- | --- | --- |
| `openai/whisper-tiny` | 0.9718 | 0.5836 |
| **whisper-tiny-grpo** | **0.6226** | **0.2789** |
| Change | −0.3492 | −0.3047 |

**69 of 81 locales improved.** The largest gains came where the base model was worst. A baseline WER above 1.0 means runaway insertion, with the model emitting more words than the reference contains:

| Locale | Baseline WER | GRPO WER |
| --- | --- | --- |
| Kazakh (kk) | 2.164 | 0.686 |
| Turkmen (tk) | 1.962 | 0.845 |
| Punjabi (pa-IN) | 1.450 | 0.420 |
| Persian (fa) | 1.612 | 0.791 |
| Hindi (hi) | 0.996 | 0.244 |

Regressions cluster in higher-resource languages where whisper-tiny was already reasonable, such as Korean, Malay, Arabic, and English. The method trades some high-resource accuracy for large low-resource gains.

## Evaluation methodology

- **Disjoint from training data.** The checkpoint trained on Common Voice 22 and is evaluated on the Common Voice 26 test split. Common Voice keeps speaker-disjoint splits stable across releases; intersecting CV22 train with CV26 test over six locales found 1 shared speaker in 4,900.
- **Disjoint from checkpoint selection.** Checkpoints are selected on validation reward, which is optimistically biased, so every reported number comes from the test split instead.
- **Same clips, same order.** Baseline and fine-tuned models score an identical, unshuffled evaluation slice, so any difference comes from the model.
