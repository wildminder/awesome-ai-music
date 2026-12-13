---
release_date: "November 26, 2026"
model_name: "YuE2-RS-FTW 4.6B"
category: "music"
summary: "Ruach Studio's 4.64B open lyrics-to-song model, grown from YuE2-3B by block expansion from 28 to 38 layers and trained on 6,648 hours; ships BF16 and GGUF weights under CC BY-NC-SA 4.0."
slug: "yue2-rs-ftw-4-6b"
---

# YuE2-RS-FTW 4.6B

YuE2-RS-FTW 4.6B ("Full Tsunami Wave") is Ruach Studio's local lyrics-to-song model, grown from m-a-p's YuE2-3B rather than merely fine-tuned. Ten new layers are inserted after YuE2's original layers 2, 5, 7, 10, 13, 16, 19, 21, 24 and 27, each initialized as a copy of its neighbour with its output projection at zero, so at step zero the model sings exactly what the 3B sings; only the new layers learned in the first phase. Both the AR score tower and the NAR flow-matching sound tower were expanded, then the score half was finished with the score in its loss, the sound half on top of the frozen score tower, and finally the whole sound tower received a two-epoch polish on 571 hours of public tracks. Parameters grow from 3.63B to 4.64B and layers from 28 to 38 while all original weights are retained. Training ran on three RTX 3090s in a home studio from 11 to 30 November 2026, using 6,648 hours of Ruach Studio's Tsunami Wave set and its cleaned public subsets, with the full training vocabulary published. The v1 early-preview release provides BF16 safetensors in m-a-p's layout plus BF16, Q8_0 and Q6_K GGUF quants and ComfyUI weight pairs; Q8_0 is the recommended quant, measuring essentially no loss against BF16. Runs locally in Ruach Studio, ComfyUI or from the command line, with no account or credits. Weights are CC BY-NC-SA 4.0; the studio code is AGPL-3.0.

## Links

- HuggingFace: https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B
- GitHub: https://github.com/igrbible/Ruach_Studio
- Website: https://ftw.ruachstudio.art/

## Features

- music_gen: yes
- singing_generation: yes
- lyrics_support: yes
- input_modalities: style prompt, lyrics
- streaming: no
- languages: English, Russian, Ukrainian, Chinese, Japanese, French, Italian, Greek, Portuguese
- license: CC BY-NC-SA 4.0
- parameters: 4.64B
- base_model: m-a-p/YuE2-3B
- architecture: block-expanded 38-layer AR–NAR Mixture-of-Transformers with flow matching
- training_data: 6,648 hours of Tsunami Wave set plus cleaned public subsets
- hardware: 3x RTX 3090, 24 GB each
- formats: BF16 safetensors, BF16 / Q8_0 / Q6_K GGUF, ComfyUI weight pairs
- recommended_quant: Q8_0

## Comparison

- music_gen: ✅
- input_modalities: lyrics, style prompt
- streaming: ❌
- languages: 9
- license: CC BY-NC-SA 4.0

## Innovation

Structural growth instead of a plain fine-tune: ten zero-initialized duplicate layers expand YuE2-3B from 28 to 38 layers without discarding any original weights, then both score and sound towers are trained in stages and the sound tower polished — yielding a 4.64B open song model with near-lossless GGUF quants for local hardware.
