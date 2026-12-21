---
release_date: "December 17, 2026"
model_name: "LvW-DeCrackle"
category: "audio_understanding"
summary: "Tiny streaming declick/dehiss model (313K params) for digitized vinyl and tape, running in a browser AudioWorklet at 10.7 ms latency."
slug: "lvw-decrackle"
---

# LvW-DeCrackle

LvW-DeCrackle is a small streaming audio-restoration model that removes clicks, crackle, surface noise, rumble and hiss from digitized records and tapes. At 313,505 parameters it is built for browsers rather than GPUs: it runs inside a Web Audio AudioWorklet from one JavaScript file with embedded fp16 weights and a hand-written WebAssembly SIMD kernel, adding 10.7 ms of latency at 48 kHz and using about 1.55% of one M4 core. The model is an STFT network — a 512-sample window with 256-sample hop at 48 kHz, 32 ERB band gains, a 3-tap complex deep filter on bins 0–63 and an optional 30 Hz rumble filter — feeding a causal convolution and two 128-unit GRUs; ONNX exports (fp32, fp16, int8) and a PyTorch reference are also provided. It powers the "Clean my rip" feature in the author's vinyl-player and cassette-deck projects. The author reports honestly that the release **failed its gate**: it beats a tuned median-filter declicker on real 78 rpm transfers (20.2 vs 86.7 clicks/min; input 29.7) and lowers the hiss floor, but misses the +6 dB synthetic SI-SDR target at +5.35 dB, and on 8 of 60 clean clips it alters the music more than allowed by taking quiet treble for hiss. The blind listening test has not been run yet. Trained on a 16 GB M4 Mac from CC-licensed music, CC0 vinyl noise and Freesound tape hiss; Apache-2.0.

## Links

- HuggingFace: https://huggingface.co/Lucasgitguy-co/LvW-DeCrackle
- GitHub: https://github.com/Gitguy268/lvw-decrackle

## Features

- use_case: vinyl and tape restoration — declick, crackle, surface noise, hiss and rumble removal
- input: stereo 48 kHz audio
- output: cleaned audio
- audio_length: streaming, any length
- base_model: custom lightweight STFT network
- parameters: 313,505
- architecture: 512-sample STFT, 32 ERB band gains, 3-tap complex deep filter on bins 0-63, causal conv plus two 128-unit GRUs, optional 30 Hz rumble filter
- latency: 10.7 ms at 48 kHz
- formats: ONNX fp32 / fp16 / int8, AudioWorklet WebAssembly, PyTorch reference
- runtime: 1.55% of one M4 core in Chromium AudioWorklet
- benchmark: real 78 rpm clicks 29.7 to 20.2 per minute; synthetic SI-SDR gain +5.35 dB against a 6 dB gate
- training_data: CC-licensed music, CC0 vinyl noise, Freesound tape hiss, synthetic damage
- weights_license: Apache-2.0
- music_gen: no
- music_understanding: no
- streaming: yes
- real_time: yes
- license: Apache-2.0

## Comparison

- use_case: vinyl and tape restoration
- input: stereo audio
- audio_length: streaming
- base_model: custom
- license: Apache-2.0

## Innovation

Fits a complete vinyl/tape restoration front-end into a 313K-parameter STFT network that runs in a browser AudioWorklet with WebAssembly SIMD at 10.7 ms latency and 1.55% of one CPU core — no server, no GPU, and a single JavaScript file with embedded weights.
