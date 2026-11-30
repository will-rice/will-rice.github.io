---
title: "Spokestack Python"
excerpt: "Open-source library for adding a voice interface to any Python app, from Raspberry Pi smart speakers to web backends: VAD, wake word, ASR, NLU, and TTS in one pipeline."
collection: portfolio
order: 7
---

**Code:** [spokestack/spokestack-python](https://github.com/spokestack/spokestack-python) · **PyPI:** [spokestack](https://pypi.org/project/spokestack/)

I built and shipped Spokestack's Python library while at Spokestack. It gives any Python application a complete voice interface, with a focus on embedded devices like the Raspberry Pi, where models run on-device through the TFLite interpreter. The repo has 141 stars on GitHub.

## The speech pipeline

`SpeechPipeline` chains the stages of a voice interface over live microphone audio:

1. **Voice activity detection** checks each audio frame for speech.
2. **Wake word** detection runs a TFLite keyword-spotting model on those frames.
3. **Speech recognition** starts once the wake word fires, turning the following audio into a transcript.
4. **Activation timeout** closes the interaction when the user stops talking.

Applications respond through event callbacks such as `on_activate` and `on_recognize`, and preconfigured profiles like `WakewordSpokestackASR` cover common setups in one line.

## Beyond recognition

- **Natural language understanding.** A TFLite joint intent-detection and slot-filling model turns a transcript into structured data an application can act on. I trained these NLU models to fit strict on-device latency and memory budgets.
- **Text-to-speech.** A TTS client and audio output give the application a voice.

The library is written in Python and Cython, with native audio I/O through PortAudio.
