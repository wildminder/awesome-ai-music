---
release_date: "2026"
model_name: "VibE-SVC2"
category: "music"
summary: "IEEE TASLP 2026 singing voice conversion framework with independent vibrato pitch-style and timbre-style control, a zero-shot style converter and vocal-fry correction; MIT code."
slug: "vibe-svc2"
---

# VibE-SVC2

VibE-SVC2 is a singing voice conversion framework from Korea University that changes *how* a sung line is performed while preserving its lyrics and melody. It offers two independently controlled style families: pitch styles (straight versus vibrato) and timbre styles (straight, belt, breathy and vocal fry). Building on VibE-SVC at Interspeech 2025, it adds an energy style converter that removes residual target-style information from the energy contour, and a zero-shot pitch-style converter called ZSP that mimics the style of a reference audio clip instead of a fixed style ID. Vibrato rate becomes an independent inference-time control, separate from the vibrato-extent scaling already available in VibE-SVC, and a Subharmonic Correction algorithm repairs F0 contours so vocal-fry samples can be converted into other timbres. The pipeline uses HuBERT-soft content features, RMVPE F0 extraction, a diffusion decoder and BigVGAN v2 at 24 kHz; pretrained pitch and timbre models are trained on VocalSet and the zero-shot converters on GTSinger English. The official implementation is MIT-licensed; reference checkpoints are hosted on a gated Hugging Face repository and also on Google Drive. This is a different project from the video-to-music model named VIBE.

## Links

- GitHub: https://github.com/castlechoi/VibE-SVC2
- Demo: https://castlechoi.github.io/VibE-SVC2-demo/

## Features

- music_gen: yes (singing voice conversion)
- singing_generation: yes
- voice_conversion: yes
- input_modalities: singing audio, target style ID or reference audio
- streaming: no
- languages: English
- license: MIT
- architecture: HuBERT-soft + RMVPE F0 + diffusion SVC decoder + BigVGAN v2
- pitch_styles: straight, vibrato
- timbre_styles: straight, belt, breathy, vocal fry
- zero_shot_style: yes (ZSP pitch-style converter)
- vibrato_control: independent rate and extent scaling
- sample_rate: 24 kHz
- training_data: VocalSet, GTSinger English subset
- paper: IEEE TASLP 2026, under review at time of release

## Comparison

- music_gen: ✅
- input_modalities: singing audio, style reference
- streaming: ❌
- languages: English
- license: MIT

## Innovation

Fine-grained, independent control of pitch style and timbre style in singing voice conversion: an energy style converter and zero-shot ZSP converter improve style transfer, vibrato rate can be scaled separately from extent at inference time, and Subharmonic Correction makes vocal-fry sources convertible — combining these into a single framework that outperforms prior methods on objective and subjective evaluations.
