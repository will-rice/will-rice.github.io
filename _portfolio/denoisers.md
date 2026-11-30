---
title: "Denoisers"
excerpt: "PyTorch library of waveform speech denoisers (WaveUNet and UNet1D) with pretrained models on the Hugging Face Hub, a PyPI package, and an interactive demo."
collection: portfolio
order: 6
---

**Code:** [will-rice/denoisers](https://github.com/will-rice/denoisers) · **PyPI:** [denoisers](https://pypi.org/project/denoisers/) · **Demo:** [Hugging Face Space](https://huggingface.co/spaces/wrice/denoisers)

A PyTorch library for removing noise from speech by operating directly on raw waveforms. It ships two architectures, pretrained checkpoints you can load in one line, and the training code to build your own. `pip install denoisers`, then `WaveUNetModel.from_pretrained(...)`.

## Architectures

- **WaveUNet.** An implementation of the [Wave-U-Net](https://arxiv.org/abs/1806.03185) encoder-decoder with skip connections, tuned for high-fidelity restoration.
- **UNet1D.** A custom 1D U-Net inspired by diffusion-model backbones, designed to be efficient enough for real-time processing.

## Pretrained models

| Model | Sample rate | Architecture | Use |
| --- | --- | --- | --- |
| `wrice/waveunet-vctk-24khz` | 24 kHz | WaveUNet | Speech denoising |
| `wrice/waveunet-vctk-48khz` | 48 kHz | WaveUNet | High-quality speech denoising |
| `wrice/unet1d-vctk-24khz` | 24 kHz | UNet1D | Efficient speech denoising |
| `wrice/unet1d-vctk-48khz` | 48 kHz | UNet1D | High-quality speech denoising |
| `wrice/unet1d-vctk-8to48khz` | 8–48 kHz | UNet1D | Robust multi-rate denoising |
| `wrice/unet1d-xeno-canto-32khz` | 32 kHz | UNet1D | Birdsong denoising |

## Training and evaluation

- **Losses:** L1 plus multi-resolution STFT loss (spectral convergence and log magnitude at several resolutions) for better perceptual quality.
- **Metrics:** SNR, SDR, SI-SNR, SI-SDR, PESQ, and DNS-MOS.
- **Training:** PyTorch Lightning with multi-GPU support, EMA weights, data augmentation, and push-to-Hub.

Denoising is also practical infrastructure for speech work. At Spokestack, cleaning TTS training data with a noise-reduction model improved the clarity of the synthesized speech.
