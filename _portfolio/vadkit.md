---
title: "vadkit"
excerpt: "Multi-provider voice activity detection for the browser. FireRedVAD, Silero, FSMN-VAD, and WebRTC VAD behind one TypeScript API, each parity-tested against its reference implementation."
collection: portfolio
order: 3
---

**Code:** [will-rice/vadkit](https://github.com/will-rice/vadkit) · **npm:** [vadkit](https://www.npmjs.com/package/vadkit) · **Live demo:** [will-rice.github.io/vadkit](https://will-rice.github.io/vadkit/)

Voice activity detection decides when someone starts and stops talking. It drives endpointing in every real-time voice agent: when to send audio to ASR, and when the user has finished their turn. vadkit puts four VAD models behind one browser API, so you can swap providers without rewriting the pipeline.

## What it does

- **One API, four providers.** Options like `speechThreshold`, `riseDelaySec`, `fallDelaySec`, and `prePadSec` mean the same thing no matter which model is underneath.
- **A complete session layer.** Microphone capture, speech start and end events, and the utterance's raw 16 kHz audio (including pre-padding) handed to you on speech end, ready for ASR. `encodeWav` turns an utterance into a WAV for upload.
- **Streaming or offline.** Feed PCM chunks of any length, or decode a file with the browser's `OfflineAudioContext` and run it through the same path.
- **The demo runs all four providers side by side on one mic feed.** Audio never leaves the page.

| Provider | Frame | Model size | License |
| --- | --- | --- | --- |
| FireRedVAD | 10 ms | 3.3 MB, PCM in | Apache-2.0 |
| Silero v5 | 32 ms | 2.3 MB | MIT |
| FSMN-VAD | 10 ms | 2.6 MB, PCM in | Apache-2.0 |
| WebRTC VAD | 10/20/30 ms | 29 KB WASM, inlined | BSD-3-Clause |

## Engineering details

- **Parity-tested.** Every provider is tested against its reference implementation with committed fixtures. The WebRTC provider is bit-exact against py-webrtcvad across all four aggressiveness modes.
- **Running an offline model causally.** FSMN-VAD (FunASR's DFSMN) was built for offline use. vadkit runs it streaming, which shifts frames by two relative to FunASR and perturbs the first 0.76 s (one receptive field). After that the outputs agree to float32 noise, and the parity fixture pins both properties.
- **No races on recurrent state.** AudioWorklet callbacks arrive event-driven, so the engine serializes all stateful model calls. ONNX inference goes through one shared queue, which makes it safe to run several ONNX-backed sessions at once on onnxruntime-web's single-threaded WASM backend.
- **Small bundles.** Feature frontends live inside the ONNX graphs, so every provider consumes raw PCM. Subpath entry points are isolated, and a WebRTC-only app tree-shakes onnxruntime-web out entirely to 38 KB total.
