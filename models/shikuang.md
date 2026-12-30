---
release_date: "December 23, 2026"
model_name: "ShiKuang"
category: "music"
summary: "Symbolic music generator that plans each onset autoregressively and draws all simultaneous polyphonic notes in parallel with masked diffusion, shipped as five MIT-licensed checkpoints for unconditional, zero-shot and text-to-MIDI generation."
slug: "shikuang"
---

# ShiKuang

ShiKuang is a hierarchical **symbolic** music generator — it writes MIDI note events, not audio — built around the observation that doubling a melody in unison doubles the number of note-wise decoding steps without adding an onset. Instead of emitting every note in sequence, it plans each onset autoregressively and generates the simultaneous notes of that onset in parallel by masked diffusion: a supplied melody or bass guides the first pass, and later passes let already-sampled notes guide one another. On four corpora the unconditional model reaches a mean 0.8968 onset accuracy and 4.56 FMD, beating REMI (0.8664 / 6.40), MMT (0.7852 / 67.14) and Amadeus (0.8743 / 14.02) while decoding 89.5 notes per second in a single pass — 4.9× the throughput of REMI. With the same temporal backbone, one pass improves consonance over a parallel Transformer by 9.4 percentage points for a supplied melody and 9.6 for a supplied bass. The text-conditioned variant adds a frozen Flan-T5-Base encoder trained on MidiCaps (151k tracks): on 500 paired captions, one-pass Text-ShiKuang includes every requested instrument in 70.2% of arrangements against 26.0% for eight-pass Amadeus-S, and a blinded audio-LLM judge ranks it first in both text alignment and musical quality across three judge families. Five checkpoints are released as pure FP32 inference weights (no optimizer state) at their validation minimum: four 127M unconditional models (SOD orchestral, LakhClean multi-track, POP909 and Pop1k7 pop piano) and the 164M Text-ShiKuang model. Code and weights are MIT-licensed; the training corpora keep their own academic licenses.

## Links

- HuggingFace: https://huggingface.co/LiZesheng/ShiKuang
- GitHub: https://github.com/LIZESHENG13/ShiKuang
- arXiv: https://arxiv.org/abs/2612.39052
- Demo: https://lizesheng13.github.io/ShiKuang/

## Features

- music_gen: yes
- musical_notation: yes
- text_to_music: yes (text-shikuang-midicaps-164m)
- instrument_control: yes (via text caption on Text-ShiKuang)
- streaming: no
- input_modalities: text caption, melody or bass prompt, unconditional
- output: MIDI (symbolic only, no audio)
- license: MIT
- parameters: 127M (four unconditional checkpoints), 164M + frozen Flan-T5-Base (Text-ShiKuang)
- architecture: onset-level autoregressive temporal backbone + masked discrete diffusion over simultaneous notes
- checkpoints: shikuang-sod-127m, shikuang-lakhclean-127m, shikuang-pop909-127m, shikuang-pop1k7-127m, text-shikuang-midicaps-164m
- training_data: SOD orchestral, LakhClean, POP909, Pop1k7, MidiCaps (151k captions)
- benchmark: 0.8968 mean OA (T=1) and 4.56 FMD (T=2) across four corpora; 82.30% instrument F1 / 68.0% exact coverage on MidiCaps text-to-MIDI
- throughput: 89.5 notes per second per pass, 4.9x REMI
- publication: arXiv 2612.39052, 2026
- code_license: MIT

## Comparison

- music_gen: ✅
- input_modalities: text, melody, bass
- streaming: ❌
- languages: -
- license: MIT

## Innovation

Making polyphony parallel inside a single decoding step: the temporal backbone stays autoregressive across onsets while masked diffusion fills in every simultaneous note at once, which removes the note-by-note redundancy of unison and chordal writing and gives a 4.9× throughput gain plus a 9+ point consonance improvement over a parallel Transformer at the same backbone.
