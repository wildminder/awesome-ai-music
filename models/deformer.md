---
release_date: "December 16, 2026"
model_name: "DeFormer"
category: "audio_understanding"
summary: "Meta FAIR's latent-based music source separation model that splits a stereo mixture into 12 instrument-family stems in a single pass."
slug: "deformer"
---

# DeFormer

DeFormer is Meta FAIR's music source separation model that goes beyond the usual four-stem convention. Instead of isolating only drums, bass, vocals and a residual "other", it decomposes a stereo music recording into **12 instrument-family stems** — `drums`, `bass`, `vocals`, `piano`, `ac_guitar`, `e_guitar`, `wind`, `pitched_perc`, `keys`, `sitar`, `sfx` and `strings` — in one pass. It separates inside a shared latent space where the per-stem streams interact through time-frequency attention, and decodes every stem with a single shared decoder. Moving from 4 to 12 targets demands finer discrimination of sparse and timbrally entangled sources, which the paper addresses with extended cross-source interaction plus a training recipe adapted to sparse and skewed supervision. On the internal held-out set the paper model reaches 6.59 dB mean cSDR over 12 targets, 1.06 dB ahead of the closest of four retrained baselines, and a human study with domain-expert annotators reports a clear subjective gap in audio quality and adjacent-source bleeding. Four checkpoints are released: the paper model (155.8M), an adversarially fine-tuned paper model (155.8M), DeFormer-S (46.0M) and DeFormer-M (152.5M, 7.88 dB cSDR). Weights are gated on Hugging Face under CC BY-NC 4.0; the models run on 44.1 kHz stereo audio in 4-second windows with overlap-add for full songs.

## Links

- HuggingFace: https://huggingface.co/facebook/DeFormer
- GitHub: https://github.com/facebookresearch/DeFormer
- Paper: https://arxiv.org/abs/2612.27220
- Website: https://facebookresearch.github.io/DeFormer

## Features

- use_case: 12-stem music source separation
- input: stereo 44.1 kHz audio, 4-second windows
- output: 12 instrument-family stems — drums, bass, vocals, piano, ac_guitar, e_guitar, wind, pitched_perc, keys, sitar, sfx, strings
- audio_length: full songs via overlap-add
- base_model: custom DeFormer latent separation model
- parameters: 155.8M paper / 46.0M DeFormer-S / 152.5M DeFormer-M
- architecture: shared latent space with time-frequency cross-stem attention and one shared decoder
- benchmark: 6.59 dB mean cSDR on 12 stems, internal held-out; 7.88 dB DeFormer-M
- training_data: artist-disjoint internal held-out set; MoisesDB evaluation
- weights_license: CC-BY-NC-4.0, gated on Hugging Face
- code_license: CC BY-NC 4.0
- access: gated
- music_gen: no
- music_understanding: yes
- track_separation: yes
- publication: arXiv 2612.27220, ICLR 2027
- license: CC BY-NC 4.0

## Comparison

- use_case: 12-stem source separation
- input: stereo audio
- audio_length: full songs
- base_model: custom DeFormer
- license: CC-BY-NC-4.0

## Innovation

Scales music source separation from the four-stem convention to 12 instrument-family stems in a single pass by separating in a shared latent space with time-frequency cross-stem attention, backed by a training recipe for sparse, skewed supervision and released as four checkpoints from 46M to 155.8M parameters.
