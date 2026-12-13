---
release_date: "December 8, 2026"
model_name: "Magenta RealTime 3"
category: "music"
summary: "Google DeepMind's 2.3B full-duplex live accompaniment model: listens to a streaming audio input and plays along in sync, steered by style and role tokens; runs locally on Apple Silicon."
slug: "magenta-realtime-3"
---

# Magenta RealTime 3

Magenta RealTime 3 (MRT3) is an open-weights live music model from Google DeepMind that continuously listens to an incoming audio stream — an instrument, a hummed melody or a DAW output — and plays a synchronized accompanying part while following text or audio style prompts and explicit role steering. Unlike its predecessors, which were controlled by MIDI or text/audio prompts, MRT3 is a full-duplex audio-to-audio model built around a 2.3B-parameter streaming encoder–decoder Transformer over discrete SpectroStream tokens: a 10-layer conditioning encoder reads the input audio together with MusicCoCa style embeddings and role tokens, a 10-layer temporal decoder attends to its own past output through sliding-window self-attention and attention sinks, and a 6-layer depth decoder emits the 12 RVQ tokens of each 25 Hz frame. It is trained with an 8-frame, 320 ms causal offset so generated audio lands in phase with the player without a click track, and uses decoder noise injection plus Distance-Aware Dropout to keep cross-attention to the live input from being drowned out by its own autoregressive history. Inference runs locally at one 40 ms frame per step on Apple Silicon through the open-source C++/MLX engine with an 8-bit quantized model and single-pass CFG distillation. Code is Apache-2.0 and weights CC BY 4.0, with additional Google usage terms.

## Links

- HuggingFace: https://huggingface.co/google/magenta-realtime-3
- GitHub: https://github.com/magenta/magenta-realtime
- Blog: https://magenta.withgoogle.com/magenta-realtime-3
- Demo: https://magenta.withgoogle.com/mrt3
- arXiv: https://arxiv.org/abs/2508.04651

## Features

- music_gen: yes (live accompaniment)
- input_modalities: live audio stream, text or audio style prompt, role steering
- streaming: yes (40 ms frames)
- languages: -
- license: Apache-2.0 / CC-BY-4.0
- parameters: 2.3B
- architecture: streaming encoder–decoder Transformer over SpectroStream tokens with MusicCoCa style embeddings
- real_time: yes
- audio_to_music: yes
- text_to_music: yes
- full_duplex: yes
- frame_size: 40 ms
- anticipation: 320 ms causal offset, 8 frames
- context: 2 s attention window, 40 s input history
- hardware: Apple Silicon via C++/MLX engine, 8-bit quantized
- training_method: Distance-Aware Dropout and decoder noise injection

## Comparison

- music_gen: ✅
- input_modalities: live audio, text
- streaming: ✅
- languages: -
- license: Apache-2.0 / CC-BY-4.0

## Innovation

A genuinely full-duplex audio-to-audio live model: the conditioning encoder and streaming cross-attention let a 2.3B Transformer accompany arbitrary live audio rather than just follow MIDI or text, while a fixed 320 ms prediction offset and Distance-Aware Dropout solve latency and exposure bias without an external clock. Mechanistic analysis found separate internal oscillators tracking the model's own beat and its partner's beat in nearly orthogonal subspaces.
