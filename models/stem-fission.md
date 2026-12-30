---
release_date: "December 17, 2026"
model_name: "Stem Fission"
category: "audio_understanding"
summary: "Meta FAIR's music source separation model that conditions a separator on embeddings from the self-supervised PupuM2D music foundation model, reaching 14.97 dB mean cSDR on MUSDB18-HQ with Large, Small and vocal-dereverb checkpoints."
slug: "stem-fission"
---

# Stem Fission

Stem Fission is Meta FAIR's music source separation model. Rather than training a separator purely on mixtures paired with isolated stems — a scarce resource — it conditions the separator on features extracted from **PupuM2D**, a self-supervised music foundation model pre-trained on millions of songs without access to isolated stems, and bridges the gap between stem-labelled datasets and large-scale unlabeled music. The paper runs single-variable ablations across conditioning backbones, encoder scale, spectral front ends, band counts, transformer geometry and temporal context to isolate the design choices that govern separation quality. On the standard MUSDB18-HQ four-stem benchmark it reaches **14.97 dB average cSDR** (15.30 vocals, 16.84 drums, 15.68 bass, 12.05 other; 14.48 dB under the strictest joint museval protocol), state of the art on every stem at release, and human listeners rate the outputs as highly as ground-truth stems on average. Three checkpoints ship: `v1-Large` (1034M parameters, 4.1 GB, 7 GB bf16 VRAM, the default), `v1-Small` (444M, 1.8 GB, 4 GB VRAM, roughly 40× faster for on-device use) and `dereverb-v1-Large` (909M, takes isolated vocals and returns vocals plus reverb). Songs are processed in 8-second overlapping chunks with a quality setting (`medium` / `high` / `highest`) trading passes and overlap for speed; `v1-Large` runs one network per stem so separating only vocals, bass or drums costs a third of the time, while `v1-Small` separates everything jointly. Code and weights are MIT-licensed; the audio encoders derive from PupuM2D, also MIT.

## Links

- HuggingFace: https://huggingface.co/facebook/stem-fission
- GitHub: https://github.com/facebookresearch/stem-fission
- arXiv: https://arxiv.org/abs/2612.27694
- Website: https://stemfission.com/

## Features

- use_case: 4-stem music source separation and vocal dereverb
- input: mono or stereo audio at any sample rate
- output: vocals, drums, bass, other (v1); vocals, reverb (dereverb-v1-Large)
- audio_length: full songs, 8-second overlapping chunks
- base_model: PupuM2D self-supervised music encoder
- parameters: 1034M v1-Large / 444M v1-Small / 909M dereverb-v1-Large
- vram: 7 GB at bf16 for Large, 4 GB for Small
- storage: 4.1 GB Large / 1.8 GB Small / 3.6 GB dereverb
- quality_presets: medium, high, highest (1, 3, 3 passes; 2, 2, 4 chunks per sample)
- benchmark: 14.97 dB mean cSDR on MUSDB18-HQ, 14.48 dB under joint museval
- music_gen: no
- music_understanding: yes
- track_separation: yes
- publication: arXiv 2612.27694, 2026
- code_license: MIT
- weights_license: MIT

## Comparison

- use_case: 4-stem source separation
- input: stereo audio
- audio_length: full songs
- base_model: PupuM2D
- license: MIT

## Innovation

Conditions a separator on embeddings from a self-supervised music foundation model trained on millions of songs without isolated stems, turning the vast corpus of mixed audio into separation supervision and, after systematic single-variable ablations, setting a new state of the art on every MUSDB18-HQ stem.
