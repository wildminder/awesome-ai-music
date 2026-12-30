<h1 align="center">
『 Awesome Music Generation Models 』
</h1>
<div align="center">
<p> A curated list of open-source music generation models for audio and song synthesis. Models are sorted by release date (newest first).</p>

<img alt="image" src="https://github.com/user-attachments/assets/5bf3f3d4-f3a7-4826-8a0b-632cb6c696de" />
</div>

## ░ Table of Contents

- [Music Generation Models](#music-generation-models)
- [Audio-Language Models (Audio Understanding)](#audio-language-models-audio-understanding)
- [Additional Resources](#additional-resources)

<p align="center">≋≋≋≋≋≋≋≋≋≋≋≋≋≋</p>

## ░ Music Generation Models

### Quick Comparison

| Model | Music Gen | Input Modalities | Streaming | Languages | License |
| :--- | :---: | :---: | :---: | :--- | :--- |
| [ShiKuang](#shikuang) | ✅ | text, melody, bass | ❌ | - | ![MIT][license-mit] |
| [ACE Music V1 Flash](#ace-music-v1-flash) | ✅ | text, lyrics | ✅ | 30 | ![ACE Music Flash][license-ace-music-flash] |
| [Magenta RealTime 3](#magenta-realtime-3) | ✅ | live audio, text | ✅ | - | ![Apache 2.0][license-apache-2.0]<br>![CC BY 4.0][license-cc-by-4.0] |
| [YuE2-RS-FTW 4.6B](#yue2-rs-ftw-4-6b) | ✅ | lyrics, style prompt | ❌ | 9 | ![CC BY-NC-SA 4.0][license-cc-by-nc-sa-4.0] |
| [Humaneness Singing Voice 0.1 Alpha](#humaneness-singing-voice) | ✅ | text, MIDI, voice reference | ❌ | 5 plus wordless | ![CC BY 4.0][license-cc-by-4.0] |
| [musicar-L](#musicar-l) | ✅ | MIDI prompt | ❌ | - | ![CC BY-NC-SA 4.0][license-cc-by-nc-sa-4.0] |
| [WorldSonus](#worldsonus) | ❌ | video, text | ✅ | - | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |
| [Fermata 0.2B v1](#fermata-0-2b-v1) | ✅ | symbolic MIDI/MusicXML | ❌ | - | ![Apache 2.0][license-apache-2.0] |
| [DiffSynth-Music](#diffsynth-music) | ✅ | text, audio | ❌ | zh/en | ![Apache 2.0][license-apache-2.0] |
| [MuLaCover](#mulacover) | ✅ | audio, MIDI, text | ❌ | zh/en/ja/ko/es | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |
| [YuE2](#yue2-3b) | ✅ | lyrics, style prompt | ❌ | 2 | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |
| [MIDI Gen AI](#midigenai) | ✅ | MIDI | ✅ | - | ![MIT][license-mit] |
| [VIBE](#vibe) | ✅ | video, text | ❌ | - | ![Apache 2.0][license-apache-2.0] |
| [0MGE (Neural Granular Engine)](#omge-neural-granular-engine) | ✅ | audio | ❌ | - | ![MIT][license-mit] |
| [MiniMax Music 3](#minimax-music3) | ✅ | lyrics, music description | ❌ | - | ![MiniMax Comm][license-minimax-community] |
| [SymphonyGen](#symphonygen) | ✅ | text | ❌ | - | ![MIT][license-mit] |
| [VocalRender](#vocalrender) | ✅ | text | ❌ | Chinese | ![Apache 2.0][license-apache-2.0] |
| [Allegretto Mini](#allegretto-mini) | ✅ | text | ❌ | English | ![Stability AI][license-stability-ai] |
| [UniMuMo](#unimumo) | ✅ | text, audio, motion | ❌ | English | ![Unknown][license-unknown] |
| [Magenta RealTime 2](#magenta-realtime-2) | ✅ | text | ✅ | English | ![Apache 2.0][license-apache-2.0]<br>![CC BY 4.0][license-cc-by-4.0] |
| [Live Music Diffusion Models (LMDM)](#lmdm) | ✅ | text | ✅ | - | ![MIT][license-mit] |
| [Stable Audio 3](#stable-audio-3) | ✅ | text, audio | ❌ | English | ![Stability AI][license-stability-ai] |
| [TinyMozart v2 85M](#tiny-mozart-v2-85m) | ✅ | unconditional | ❌ | - | ![Unknown][license-unknown] |
| [ACE-Step 1.5](#ace-step-15) | ✅ | text | ❌ | 50+ | ![MIT][license-mit] |
| [HeartMuLa](#heartmula) | ✅ | text | ❌ | zh/en/ja/ko/es | ![Apache 2.0][license-apache-2.0] |
| [VibE-SVC2](#vibe-svc2) | ✅ | singing audio, style reference | ❌ | English | ![MIT][license-mit] |
| [Zen Musician](#zen-musician) | ✅ | text | ❌ | English | ![Apache 2.0][license-apache-2.0] |
| [Uni-MoE (Audio)](#uni-moe-audio) | ✅ | text | ❌ | - | ![Apache 2.0][license-apache-2.0] |
| [Magenta Realtime](#magenta-realtime) | ✅ | text | ✅ | - | ![Apache 2.0][license-apache-2.0]<br>![CC BY 4.0][license-cc-by-4.0] |
| [Foundation-1](#foundation-1) | ✅ | text | ❌ | - | ![Stability AI][license-stability-ai] |
| [LeVo 2 (SongGeneration 2)](#levo-2) | ✅ | text | ❌ | Zh/En | ![Apache 2.0][license-apache-2.0] |
| [Music Flamingo](#music-flamingo) | ❌ | audio | ❌ | - | ![Apache 2.0][license-apache-2.0] |
| [SoulX-Singer](#soulx-singer-music) | ✅ | text | ❌ | Zh/En/Yue | ![Apache 2.0][license-apache-2.0] |

<!-- MODEL:shikuang.md -->
<details id="shikuang">
<summary>ShiKuang</summary>

### ShiKuang

**Description:** ShiKuang is a hierarchical **symbolic** music generator — it writes MIDI note events, not audio — built around the observation that doubling a melody in unison doubles the number of note-wise decoding steps without adding an onset. Instead of emitting every note in sequence, it plans each onset autoregressively and generates the simultaneous notes of that onset in parallel by masked diffusion: a supplied melody or bass guides the first pass, and later passes let already-sampled notes guide one another. On four corpora the unconditional model reaches a mean 0.8968 onset accuracy and 4.56 FMD, beating REMI (0.8664 / 6.40), MMT (0.7852 / 67.14) and Amadeus (0.8743 / 14.02) while decoding 89.5 notes per second in a single pass — 4.9× the throughput of REMI. With the same temporal backbone, one pass improves consonance over a parallel Transformer by 9.4 percentage points for a supplied melody and 9.6 for a supplied bass. The text-conditioned variant adds a frozen Flan-T5-Base encoder trained on MidiCaps (151k tracks): on 500 paired captions, one-pass Text-ShiKuang includes every requested instrument in 70.2% of arrangements against 26.0% for eight-pass Amadeus-S, and a blinded audio-LLM judge ranks it first in both text alignment and musical quality across three judge families. Five checkpoints are released as pure FP32 inference weights (no optimizer state) at their validation minimum: four 127M unconditional models (SOD orchestral, LakhClean multi-track, POP909 and Pop1k7 pop piano) and the 164M Text-ShiKuang model. Code and weights are MIT-licensed; the training corpora keep their own academic licenses.

**Release Date:** December 23, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Musical Notation** | ✅ |
| **Text To Music** | ✅ |
| **Instrument Control** | ✅ |
| **Streaming** | ❌ |
| **Input Modalities** | text caption, melody or bass prompt, unconditional |
| **Output** | MIDI (symbolic only, no audio) |
| **License** | ![MIT][license-mit] |
| **Parameters** | 127M (four unconditional checkpoints), 164M + frozen Flan-T5-Base (Text-ShiKuang) |
| **Architecture** | onset-level autoregressive temporal backbone + masked discrete diffusion over simultaneous notes |
| **Checkpoints** | shikuang-sod-127m, shikuang-lakhclean-127m, shikuang-pop909-127m, shikuang-pop1k7-127m, text-shikuang-midicaps-164m |
| **Training Data** | SOD orchestral, LakhClean, POP909, Pop1k7, MidiCaps (151k captions) |
| **Benchmark** | 0.8968 mean OA (T=1) and 4.56 FMD (T=2) across four corpora; 82.30% instrument F1 / 68.0% exact coverage on MidiCaps text-to-MIDI |
| **Throughput** | 89.5 notes per second per pass, 4.9x REMI |
| **Publication** | arXiv 2612.39052, 2026 |
| **Code License** | MIT |

**Features:** Making polyphony parallel inside a single decoding step: the temporal backbone stays autoregressive across onsets while masked diffusion fills in every simultaneous note at once, which removes the note-by-note redundancy of unison and chordal writing and gives a 4.9× throughput gain plus a 9+ point consonance improvement over a parallel Transformer at the same backbone.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/LiZesheng/ShiKuang)
[![GitHub][link-github]](https://github.com/LIZESHENG13/ShiKuang)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2612.39052)
[![Demo][link-demo]](https://lizesheng13.github.io/ShiKuang/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:shikuang.md -->
<!-- MODEL:ace-music-v1-flash.md -->
<details id="ace-music-v1-flash">
<summary>ACE Music V1 Flash</summary>

### ACE Music V1 Flash

**Description:** ACE Music V1 Flash is the local-inference edition of ACE Music v1, built from Qwen3.5-2B-Base restructured into a looped transformer: its 24 original layers are used as 32 in a prelude–recurrent block–coda layout, with the middle eight layers run twice per token by default. A plan, optional score in ABC notation and 25 music tokens per second come from the looped language model; a five-layer DSpark draft model proposes several tokens at once for speculative decoding; and a 2B DiT plus a convolutional decoder turn tokens into audio in overlapping 30.72-second windows, streaming the song while it is still being written. It produces up to ten minutes of 48 kHz stereo audio, sung in thirty languages or instrumental, from a description and optional lyrics, and can write an editable score first, follow user edits to that score, and cover a supplied song. First audio arrives in 4.4 s on an RTX 5090 and a 3:40 song finishes in 55 s; configurations exist for Apple silicon, NVIDIA, AMD, Vulkan and CPU down to an 8 GB GPU. Weights use the ACE Music v1 Flash Community License Agreement while the code and the Qwen-derived language model are Apache-2.0. The card reports the highest WildSongBench quality and prompt-adherence scores among open-weight systems at release.

**Release Date:** December 11, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Text To Music** | ✅ |
| **Input Modalities** | text description, lyrics, optional ABC score, reference song for covers |
| **Streaming** | ✅ |
| **Languages** | 30 |
| **License** | ![ACE Music Flash][license-ace-music-flash] |
| **Architecture** | looped Qwen3.5-2B language model + DSpark draft model + 2B DiT + convolutional decoder |
| **Sample Rate** | 48 kHz stereo |
| **Duration** | up to 10 minutes |
| **Time To First Audio** | 4.4 s on RTX 5090 |
| **Editable Score** | ✅ |
| **Cover Songs** | ✅ |
| **Hardware** | 8 GB GPU minimum, Apple silicon / NVIDIA / AMD / Vulkan / CPU |
| **Code License** | Apache-2.0 |

**Features:** A looped transformer reuses eight middle layers twice so a 2B-class checkpoint has the effective depth of a larger model while still fitting on a laptop, paired with speculative drafting and a streaming DiT/decoder that starts audio within seconds and lets the score stay editable throughout generation.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
[![GitHub][link-github]](https://github.com/ACE-Music/ACE-Music-V1-Flash)
[![HFSpaces][link-hfspaces]](https://huggingface.co/spaces/ACE-Music/ACE-Music-V1-Flash)
[![Website][link-website]](https://acemusic.ai/acemusic-v1-flash/)


**Additional Tools:**

| Tool | Type | Author |
|------|------|--------|
| Hissyfilter | ![Refiner][tool-type-refiner] | [![mcnameface][tool-author-mcnameface]](https://huggingface.co/mcnameface/ACE-Music-v1-Flash-hissyfilter) |
| MS2 Latent Encoder | ![Encoder][tool-type-encoder] | [![mcnameface][tool-author-mcnameface]](https://huggingface.co/mcnameface/ACE-Music-v1-Flash-MS2-Latent-Encoder) |


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:ace-music-v1-flash.md -->
<!-- MODEL:magenta-realtime-3.md -->
<details id="magenta-realtime-3">
<summary>Magenta RealTime 3</summary>

### Magenta RealTime 3

**Description:** Magenta RealTime 3 (MRT3) is an open-weights live music model from Google DeepMind that continuously listens to an incoming audio stream — an instrument, a hummed melody or a DAW output — and plays a synchronized accompanying part while following text or audio style prompts and explicit role steering. Unlike its predecessors, which were controlled by MIDI or text/audio prompts, MRT3 is a full-duplex audio-to-audio model built around a 2.3B-parameter streaming encoder–decoder Transformer over discrete SpectroStream tokens: a 10-layer conditioning encoder reads the input audio together with MusicCoCa style embeddings and role tokens, a 10-layer temporal decoder attends to its own past output through sliding-window self-attention and attention sinks, and a 6-layer depth decoder emits the 12 RVQ tokens of each 25 Hz frame. It is trained with an 8-frame, 320 ms causal offset so generated audio lands in phase with the player without a click track, and uses decoder noise injection plus Distance-Aware Dropout to keep cross-attention to the live input from being drowned out by its own autoregressive history. Inference runs locally at one 40 ms frame per step on Apple Silicon through the open-source C++/MLX engine with an 8-bit quantized model and single-pass CFG distillation. Code is Apache-2.0 and weights CC BY 4.0, with additional Google usage terms.

**Release Date:** December 8, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Input Modalities** | live audio stream, text or audio style prompt, role steering |
| **Streaming** | ✅ |
| **Languages** | - |
| **License** | ![Apache 2.0][license-apache-2.0]<br>![CC BY 4.0][license-cc-by-4.0] |
| **Parameters** | 2.3B |
| **Architecture** | streaming encoder–decoder Transformer over SpectroStream tokens with MusicCoCa style embeddings |
| **Real Time** | ✅ |
| **Audio To Music** | ✅ |
| **Text To Music** | ✅ |
| **Full Duplex** | yes |
| **Frame Size** | 40 ms |
| **Anticipation** | 320 ms causal offset, 8 frames |
| **Context** | 2 s attention window, 40 s input history |
| **Hardware** | Apple Silicon via C++/MLX engine, 8-bit quantized |
| **Training Method** | Distance-Aware Dropout and decoder noise injection |

**Features:** A genuinely full-duplex audio-to-audio live model: the conditioning encoder and streaming cross-attention let a 2.3B Transformer accompany arbitrary live audio rather than just follow MIDI or text, while a fixed 320 ms prediction offset and Distance-Aware Dropout solve latency and exposure bias without an external clock. Mechanistic analysis found separate internal oscillators tracking the model's own beat and its partner's beat in nearly orthogonal subspaces.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/google/magenta-realtime-3)
[![GitHub][link-github]](https://github.com/magenta/magenta-realtime)
[![Blog][link-blog]](https://magenta.withgoogle.com/magenta-realtime-3)
[![Demo][link-demo]](https://magenta.withgoogle.com/mrt3)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2508.04651)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:magenta-realtime-3.md -->
<!-- MODEL:yue2-rs-ftw-4-6b.md -->
<details id="yue2-rs-ftw-4-6b">
<summary>YuE2-RS-FTW 4.6B</summary>

### YuE2-RS-FTW 4.6B

**Description:** YuE2-RS-FTW 4.6B ("Full Tsunami Wave") is Ruach Studio's local lyrics-to-song model, grown from m-a-p's YuE2-3B rather than merely fine-tuned. Ten new layers are inserted after YuE2's original layers 2, 5, 7, 10, 13, 16, 19, 21, 24 and 27, each initialized as a copy of its neighbour with its output projection at zero, so at step zero the model sings exactly what the 3B sings; only the new layers learned in the first phase. Both the AR score tower and the NAR flow-matching sound tower were expanded, then the score half was finished with the score in its loss, the sound half on top of the frozen score tower, and finally the whole sound tower received a two-epoch polish on 571 hours of public tracks. Parameters grow from 3.63B to 4.64B and layers from 28 to 38 while all original weights are retained. Training ran on three RTX 3090s in a home studio from 11 to 30 November 2026, using 6,648 hours of Ruach Studio's Tsunami Wave set and its cleaned public subsets, with the full training vocabulary published. The v1 early-preview release provides BF16 safetensors in m-a-p's layout plus BF16, Q8_0 and Q6_K GGUF quants and ComfyUI weight pairs; Q8_0 is the recommended quant, measuring essentially no loss against BF16. Runs locally in Ruach Studio, ComfyUI or from the command line, with no account or credits. Weights are CC BY-NC-SA 4.0; the studio code is AGPL-3.0.

**Release Date:** November 26, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Singing Generation** | ✅ |
| **Lyrics Support** | ✅ |
| **Input Modalities** | style prompt, lyrics |
| **Streaming** | ❌ |
| **Languages** | English, Russian, Ukrainian, Chinese, Japanese, French, Italian, Greek, Portuguese |
| **License** | ![CC BY-NC-SA 4.0][license-cc-by-nc-sa-4.0] |
| **Parameters** | 4.64B |
| **Base Model** | m-a-p/YuE2-3B |
| **Architecture** | block-expanded 38-layer AR–NAR Mixture-of-Transformers with flow matching |
| **Training Data** | 6,648 hours of Tsunami Wave set plus cleaned public subsets |
| **Hardware** | 3x RTX 3090, 24 GB each |
| **Formats** | BF16 safetensors, BF16 / Q8_0 / Q6_K GGUF, ComfyUI weight pairs |
| **Recommended Quant** | Q8_0 |

**Features:** Structural growth instead of a plain fine-tune: ten zero-initialized duplicate layers expand YuE2-3B from 28 to 38 layers without discarding any original weights, then both score and sound towers are trained in stages and the sound tower polished — yielding a 4.64B open song model with near-lossless GGUF quants for local hardware.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/goldhub/YuE2-RS-FTW-4.6B)
[![GitHub][link-github]](https://github.com/igrbible/Ruach_Studio)
[![Website][link-website]](https://ftw.ruachstudio.art/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:yue2-rs-ftw-4-6b.md -->
<!-- MODEL:humaneness-singing-voice.md -->
<details id="humaneness-singing-voice">
<summary>Humaneness Singing Voice 0.1 Alpha</summary>

### Humaneness Singing Voice 0.1 Alpha

**Description:** An open-weight model for unaccompanied solo singing from lyrics and performance directions, with an optional flattened note score and a short voice reference. Released by LAION on 18 November 2026 as the final full fine-tune of Humaneness Voice Large 1.7 Singing Experimental after three epochs and 4,776 updates; it loads on its own with no adapter or separate base checkpoint. The architecture is a MOSS Local Transformer with 4.13B trainable parameters and the MOSS Audio Tokenizer v2 with twelve codebooks per acoustic frame, trained on 203,767 recordings totaling 1,481 hours from LAION Synthetic Singing Voice. It sings in English, German, Dutch, French and Spanish, or wordlessly on syllables via `zxx`. Score conditioning is explicitly experimental: on a small paired evaluation strict frame-level pitch-and-time agreement was 7.73% with MIDI versus 6.72% without, and the model often sings a different tune, so outputs should not be treated as faithful renderings of a supplied score. Weights and documentation are CC BY 4.0; the bundled annotation code and external codec retain their own terms. Speech quality after this continuation was not measured — this release is focused on singing.

**Release Date:** November 18, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Singing Generation** | ✅ |
| **Input Modalities** | text (lyrics, performance directions), optional MIDI score, optional voice reference |
| **Streaming** | ❌ |
| **Languages** | English, German, Dutch, French, Spanish, wordless |
| **License** | ![CC BY 4.0][license-cc-by-4.0] |
| **Parameters** | 4.13B trainable |
| **Architecture** | MOSS Local Transformer + MOSS Audio Tokenizer v2, 12 codebooks per frame |
| **Base Model** | laion/Humaneness-Voice-Large-1.7-Singing-Experimental |
| **Training Data** | LAION Synthetic Singing Voice, 203,767 clips / 1,481 hours |
| **Melody Control** | ✅ |
| **Reference Audio** | ✅ |
| **Accompaniment** | no (unaccompanied solo singing) |

**Features:** Full fine-tune of a speech-derived MOSS Transformer into a standalone a cappella singing generator that accepts lyrics, delivery instructions, an optional voice-identity sample and an optional flat MIDI score in one prompt — paired with an unusually candid evaluation showing that score following is still experimental.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/laion/Humaneness-Singing-Voice-0.1-Alpha)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:humaneness-singing-voice.md -->
<!-- MODEL:musicar-l.md -->
<details id="musicar-l">
<summary>musicar-L</summary>

### musicar-L

**Description:** musicar-L is a 464.24M-parameter decoder-only transformer for **symbolic** multi-instrument music generation: it emits MIDI notes, not audio, and renders through a General MIDI SoundFont. One sequence position is one whole note on a 20 ms grid, and five cascade output heads choose its delta-time, instrument, pitch, duration and velocity one after another, each head reading a running state updated by the previous head's sampled choice — a factorised compound token that avoids a flat joint vocabulary. The trunk is 28 pre-norm blocks at width 1152 with RMSNorm, causal full attention (18 heads), RoPE, QK-norm and SwiGLU feed-forward layers. Context is 2,048 notes (roughly 1–4 minutes), covering 129 instruments (128 General MIDI programs plus drums); there are no bar, beat or tempo tokens. This is the uncaptioned pretrained base: besides a MIDI prompt its only controls are two optional window conditions (the set of instruments and the notes per second), so text-conditioned generation lives in the separate `musicar-L-caption`, and `musicar-S` / `musicar-S-piano` are smaller siblings. Training ran from scratch for 126,582 steps over 8.3B notes (GigaMIDI 0.4, Aria-MIDI 0.3, Discover MIDI 0.3) with Muon + AdamW and fp8 torchao matmuls on a single rented RTX 5090 in about 41 hours; teacher-forced validation cross-entropy reached 1.679 nats per note on clean GigaMIDI. BF16 weights are released under CC BY-NC-SA 4.0, with `model.safetensors` and a `generate.py` CLI in the companion code repository.

**Release Date:** October 25, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Musical Notation** | ✅ |
| **Instrument Control** | ✅ |
| **Text To Music** | ❌ |
| **Streaming** | ❌ |
| **Input Modalities** | MIDI prompt, optional instrument-set and notes-per-second window conditions |
| **Output** | MIDI (symbolic only, no audio; rendered with a General MIDI SoundFont) |
| **License** | ![CC BY-NC-SA 4.0][license-cc-by-nc-sa-4.0] |
| **Parameters** | 464.24M (trunk 445.98M, cascade heads 16.28M, embeddings 1.99M) |
| **Architecture** | 28 pre-norm decoder blocks, d_model 1152, 18 attention heads, RMSNorm, RoPE, QK-norm, SwiGLU |
| **Tokenization** | one compound token per note on a 20 ms grid (delta-time 512, instrument 129, pitch 130, duration 512, velocity 32), no bar/beat/tempo tokens |
| **Cascade Heads** | five sequential heads (delta-time → instrument → pitch → duration → velocity), each reading a running state h_t + sum of embeddings of prior choices |
| **Context** | 2,048 notes (~1–4 min), sliding KV-cache rebuild every 512 notes |
| **Instruments** | 129 (128 General MIDI programs + drums) |
| **Conditions** | window instrument set and notes per second, both optional with an explicit "none" value |
| **Sampling** | temperature, top-k, top-p, separate instrument temperature, min-notes, MIDI-prompt continuation |
| **Precision** | BF16 release weights; bf16 autocast with fp8 (torchao float8) training matmuls |
| **Training Data** | GigaMIDI 0.4, Aria-MIDI 0.3, Discover MIDI 0.3 — 8.3B notes, ~1.8 epochs, random ±5 semitone transposition |
| **Training** | 126,582 steps, 65,536 notes/step, Muon (block matrices) + AdamW, WSD schedule, 1× RTX 5090 ~41 h |
| **Evaluation** | 1.679 nats/note on clean GigaMIDI validation (instrument head 0.117) |
| **Variants** | musicar-L-caption (text-conditioned), musicar-S, musicar-S-piano |

**Features:** Factorising a compound note token into five cascade heads: instead of a single joint vocabulary over delta-time, instrument, pitch, duration and velocity, each head sees a running state that accumulates an embedding of every attribute already chosen, so the attributes are modelled jointly at a fraction of the vocabulary cost. Combined with a pure 20 ms-grid note stream that carries no bar, beat or tempo tokens, the model learns timing and multi-instrument texture directly from data, and the two optional window conditions (instrument set, notes per second) give coarse global control without any text encoder — the base checkpoint stays deliberately caption-free while `musicar-L-caption` adds text conditioning on top.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/Dimitri-206265/musicar-L)
[![GitHub][link-github]](https://github.com/DmytroHilei/Music_generative_model)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:musicar-l.md -->
<!-- MODEL:worldsonus.md -->
<details id="worldsonus">
<summary>WorldSonus</summary>

### WorldSonus (Video-to-Audio)

**Description:** WorldSonus gives visual worlds a soundtrack. Built for world models — where interactivity, real-time pacing, and camera geometry all matter at once — it takes a video plus a text instruction and emits stereo audio in 100 ms chunks, generating each chunk as soon as its three video frames are available. The core is a streaming causal autoregressive diffusion model at RTF 0.41; visual temporal differences, an autoregressive Ring-KV history, and causal decoder convolution states persist across chunks, so output is one continuous signal rather than independently decoded clips stitched together. It is also steerable mid-stream: an audio-centric captioning pipeline with chunk-indexed prompt scheduling lets sound instructions change while a sequence is being generated. For spatial alignment it leans on stereo supervision curated from diverse stereo and ambisonic data, and it generalizes beyond its world-model target to open-domain video-to-audio benchmarks, matching or outperforming bidirectional state of the art on acoustic quality and spatial alignment. Video conditioning comes from DINOv3, text from T5Gemma 2, and a causal decoder (64 latent channels at 30 Hz) renders 48 kHz float stereo WAV.

**Release Date:** September 29, 2026

| Feature | Value |
|---------|-------|
| **Audio Generation** | yes |
| **Video To Audio** | yes |
| **Text To Audio** | yes |
| **Streaming** | ✅ |
| **Input Modalities** | video, text instruction |
| **Output** | 48 kHz stereo, float WAV |
| **Architecture** | streaming causal autoregressive diffusion |
| **Video Encoder** | DINOv3 |
| **Text Encoder** | T5Gemma 2 |
| **Decoder** | causal stereo 48 kHz, 64 latent channels at 30 Hz |
| **Chunk Size** | 100 ms, 3 video frames per chunk |
| **Context** | 5-second autoregressive Ring-KV history |
| **Spatial** | yes, stereo supervision from stereo and ambisonic data |
| **Interactive Control** | yes, chunk-indexed prompt scheduling |
| **Real Time Factor** | 0.41 |
| **Weights** | worldsonus_150k_padtrim.pt, 638 inference tensors, 4.12 GB |
| **Checkpoint** | C3 no-H0, 150k EMA, HQ fine-tuned |
| **Requirements** | Python 3.10+, CUDA GPU, FFmpeg and ffprobe |
| **License** | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |

**Features:** Three problems solved together, where most video-to-audio systems only address one. Real time is achieved with a streaming causal architecture that emits 100 ms chunks at RTF 0.41 and keeps Ring-KV history and decoder convolution state alive across chunks instead of re-encoding or stitching per clip. Interactivity comes from an audio-centric captioning pipeline with chunk-indexed prompt scheduling, so a sound instruction delivered mid-generation takes effect from that chunk onward. Spatial alignment is trained directly from curated stereo and ambisonic supervision rather than inferred from mono data, which is what makes camera motion and scene geometry audible in the stereo field.

**Links:**
[![GitHub][link-github]](https://github.com/NoizAI/WorldSonus)
[![HuggingFace][link-huggingface]](https://huggingface.co/FF2416/WorldSonus)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2610.08760)
[![Demo][link-demo]](https://noizai.github.io/WorldSonus/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:worldsonus.md -->
<!-- MODEL:fermata-0-2b-v1.md -->
<details id="fermata-0-2b-v1">
<summary>Fermata 0.2B v1</summary>

### Fermata 0.2B v1

**Description:** Fermata 0.2B v1 is a 201M-parameter decoder-only transformer for **symbolic** multi-track music generation, trained from scratch — the `LlamaForCausalLM` layout is used for tooling compatibility only, and no Llama weights are involved. It does not produce audio: it emits bar-major symbolic tokens through a custom REMI+ tokenizer (`tokenizer_v2`, 9,507-token vocabulary, 24 TPQN), and the project pipeline decodes them to MusicXML/MIDI, which a General MIDI-compatible renderer or SoundFont then turns into sound. Conditioning is a compact header — genre, ensemble type, tempo (5–999 BPM), key (−7…+7), mode, meter, and an instrument plan of General MIDI programs plus an optional `<DRUM_TRACK>` — laid out as `BOS [GENRE] [ENSEMBLE] TEMPO KEY METER <PLAN> {TRACK|DRUM}* <PLAN_END> (BAR ...)* EOS`. Tracks are interleaved bar by bar so every instrument advances together and parts tend to terminate together. Three instruction-tuned tasks are supported: GENERATE from the header, CONTINUE from an existing prefix, and INFILL of masked bars; both conditional tasks scored 12/12 on held-out prompts, with an in-key ratio of 0.81 and dissonance of 0.29 against roughly 0.96 / 0.15 for real human scores. The backbone is 17 layers at d_model 1024 with 16 query / 4 KV heads (GQA), a 2,816-wide SwiGLU FFN, RoPE and RMSNorm. Context is 4,096 tokens (about 35 bars) even though training used 2,048-token windows, so longer pieces are stitched from CONTINUE passes. Pretraining ran 3 epochs / 13,821 steps at global batch 256 over roughly 1.18M bar-major windows with ×12 transposition, in fp8 (torchao, tensorwise) with `torch.compile` on a single 96 GB RTX PRO 6000 Blackwell; the shipped BF16 weights are ~403 MB, and the released checkpoint is the step-299 instruction-tuned snapshot (760 steps, 2 epochs, best validation loss 0.3088) built from PDMX, KernScores/Humdrum, OpenScore Lieder and The Session. Two post-release defects are documented and deliberately left unpatched for reproducibility: a builder bug meant the BPE merges were never applied, so the model effectively trained on an atomic token stream, and MusicXML's 1-based `midi-unpitched` values left drum pitches shifted by +1 GM key (subtract one at render time, or run the optional `sanitize_drums` pass). Recommended sampling is temperature 0.7, top_k 24, repetition penalty ≈1.12; `frequency_penalty` is explicitly to be avoided because it destabilises structural tokens such as `BAR`, `TRK` and `PLAN`. Apache-2.0. Published as `haster/Clef-0.2B` and renamed on October 2, 2026, and explicitly unrelated to Cloudflare's Clef decision models; a successor with a new tokenizer and a GDN-hybrid architecture is planned.

**Release Date:** September 17, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Musical Notation** | ✅ |
| **Instrument Control** | ✅ |
| **Streaming** | ❌ |
| **Input Modalities** | symbolic conditioning header (genre, ensemble, tempo, key, mode, meter, instrument plan), existing prefix, or masked bars |
| **Output** | MusicXML / MIDI (symbolic only, no audio — render with a General MIDI SoundFont or MuseScore) |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Parameters** | 201,398,272 (~0.2B), decoder-only |
| **Architecture** | 17 layers, d_model 1024, 16 query / 4 KV heads (GQA), FFN 2816, RoPE, RMSNorm, SwiGLU |
| **Serialization** | LlamaForCausalLM layout, trained from scratch (no Llama weights) |
| **Tokenizer** | custom bar-major REMI+ (`tokenizer_v2`, 9,507 vocab, 24 TPQN) — not an AutoTokenizer |
| **Context** | 4,096 tokens (~35 bars); trained on 2,048-token windows |
| **Tasks** | GENERATE, CONTINUE, INFILL |
| **Precision** | BF16 release (~403 MB); fp8 tensorwise via torchao for training |
| **Pretraining** | 3 epochs, 13,821 steps, global batch 256, ~1.18M bar-major windows, x12 transposition |
| **Instruction Tuning** | 760 steps, 2 epochs, best validation loss 0.3088 at step 299 (adopted) |
| **Training Data** | PDMX, KernScores/Humdrum, OpenScore Lieder, The Session |
| **Training Hardware** | 1x NVIDIA RTX PRO 6000 Blackwell (96 GB), ~80k tokens/s |
| **Sampling** | temperature 0.7, top_k 24, repetition_penalty ~1.12 (avoid frequency_penalty) |
| **Evaluation** | in-key 0.81, dissonance 0.29, co-termination spread 0.14, early part death 0.10; CONTINUE 12/12, INFILL 12/12 |
| **Known Issues** | BPE merges never applied (atomic token stream); drum pitches shifted by +1 GM key |
| **Former Name** | Clef-0.2B (renamed October 2, 2026) |

**Features:** Bar-major interleaving as a structural prior: instead of encoding one instrument's tokens through to the end before moving to the next, tracks are laid out bar by bar so all parts advance in lockstep and terminate together — directly attacking the "parts die at different times" failure that makes naive multi-track symbolic generation sound wrong, with co-termination spread measured as an explicit metric. The conditioning header is deliberately coarse (nine genres, six ensemble types) so a 0.2B model trained from scratch on ~1.18M windows still produces coherent, key-consistent multi-instrument scores, and a single instruction-tuned checkpoint serves all three of generation, continuation and masked-bar infilling.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/haster/Fermata-0.2B-v1)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:fermata-0-2b-v1.md -->
<!-- MODEL:diffsynth-music.md -->
<details id="diffsynth-music">
<summary>DiffSynth-Music</summary>

### DiffSynth-Music

**Description:** DiffSynth-Music is a suite of controllable music generation models from the DiffSynth-Studio team, built on the ACE-Step-1.5 backbone and trained with the DiffSynth-Studio framework, with controllable generation driven by Diffusion-Templates. It adds composable audio conditioning to a music synthesis backbone through layer-wise key-value (KV-cache) injection: three template models — Control, Prosody, and Reference — are initialized from the backbone diffusion transformer and trained with conditional flow matching, and because a shared variational autoencoder maps every conditioning waveform into one common latent space, their attention memories can be combined. Five control types are supported: beats (a generated click track at a fixed BPM plus the base model's `bpm` parameter tightly aligns the output's timing), vocals (keeps the input vocal track consistent while the model writes the accompaniment), accompaniment (keeps the instruments while the model writes the vocals), prosody (matches the timing and vocal style of every syllable to an extracted prosody signal), and reference (experimental — generates new music from the style, melody, singing style, and timbre of the loudest segment of an input clip). Fixing the template timestep at the clean-data endpoint means each control cache is computed once and reused throughout sampling. Training pairs are mined from real recordings via beat extraction, source separation (Demucs), vocal resynthesis, and reference-excerpt selection. Single-control evaluation on Mandarin and English songs shows improved adherence across all five control types and better lyric fidelity under vocal conditioning relative to the backbone, with automatic music-quality and instruction-following scores broadly comparable to the base models. Apache-2.0, and the inference stack supports disk/CPU offload for low-VRAM GPUs.

**Release Date:** September 14, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | not stated (ACE-Step-1.5 XL diffusion transformer backbone) |
| **Music Gen** | ✅ |
| **Input Modalities** | text (prompt + lyrics), audio (beats, vocals, accompaniment, prosody, reference) |
| **Streaming** | ❌ |
| **Languages** | zh/en (evaluated); backbone ACE-Step-1.5 supports 50+ |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Control Modes** | beats, vocals, accompaniment, prosody, reference (experimental) |
| **Template Models** | Control, Prosody, Reference (initialized from the backbone DiT) |
| **Architecture** | layer-wise KV-cache audio adapters + conditional flow matching |
| **Shared Vae** | conditioning waveforms mapped into one common latent space so attention memories compose |
| **Track Separation** | ✅ |
| **Sample Rate** | 48 kHz |
| **Duration** | up to 240 s in the released examples |
| **Vram** | disk/CPU offload supported for low-VRAM GPUs |
| **Framework** | DiffSynth-Studio + Diffusion-Templates |
| **Inference** | `pip install -e .[audio]`, `DiffSynthMusicPipeline` + `TemplatePipeline` |

**Features:** Control as a composable KV-cache adapter rather than a retrained model: three small template models are trained on top of an unmodified music synthesis backbone, share one variational autoencoder so their conditioning latents can be mixed, and reuse a single precomputed cache per control during sampling — turning beats, vocals, accompaniment, prosody, and reference audio into stackable knobs on an existing text-to-music model.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/DiffSynth-Studio/DiffSynth-Music)
[![GitHub][link-github]](https://github.com/modelscope/DiffSynth-Studio)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2609.12774)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:diffsynth-music.md -->
<!-- MODEL:mulacover.md -->
<details id="mulacover">
<summary>MuLaCover</summary>

### MuLaCover

**Description:** MuLaCover is a controllable cover-song and music-remix model from the HeartMuLa team (MuLa Labs / Vera Praxis Lab). Rather than copying reference audio frame by frame, it transcribes a reference track into symbolic conditions — melody, harmony, and optional drum parts — and injects that symbolic lead sheet into a pretrained text-to-song backbone through gated adaptive cross-attention, so the source's melodic and harmonic identity is preserved while vocals, lyrics, arrangement, and style are regenerated. A second control path skips audio entirely: supply `--melody_midi` and `--chord_midi` (with optional `--drum_midi`) and MuLaCover composes the cover from a symbolic score. Lyrics are UTF-8 text with section markers (`[Intro]`, `[Verse]`, `[Chorus]`, `[Interlude]`, `[Bridge]`, `[Outro]`) and can be kept or rewritten; style is a single line of named fields such as `topic:[Longing]; genre:[country]; instrument:[Strings,acoustic guitar]; mood:[hopeful]`. The pipeline pairs the backbone with HeartCodec (audio codec), Qwen3-Embedding-0.6B (style encoder), and a SymbolicTranscriptor built on YourMT3 plus a chord recognizer, with lazy loading so only the active stage occupies GPU memory. Training uses cross-cover training with partial conditioning; full-song cover generation was evaluated objectively across six systems and in a 22-participant human study across four systems. Source code is Apache-2.0, but the official weights and their generated outputs are CC BY-NC 4.0 with additional `MODEL_LICENSE` terms — commercial use requires written authorization from MuLa Labs. Built on the HeartMuLa backbone (paper: arXiv 2601.10547).

**Release Date:** September 14, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | not stated (five safetensors shards) |
| **Music Gen** | ✅ |
| **Cover Songs** | ✅ |
| **Input Modalities** | reference audio, melody/chord MIDI, lyrics + style tags |
| **Streaming** | ❌ |
| **Languages** | zh/en/ja/ko/es (inherited from the multilingual HeartMuLa backbone) |
| **License** | ![CC BY-NC 4.0][license-cc-by-nc-4.0]<br>![Apache 2.0][license-apache-2.0] |
| **Architecture** | symbolic lead sheet injected into a text-to-song backbone via gated adaptive cross-attention |
| **Style Prompt** | named fields — topic, genre, instrument, mood |
| **Reference Audio** | ✅ |
| **Melody Control** | ✅ |
| **Symbolic Control** | reference audio is converted to melody, harmony and optional drum conditions |
| **Companion Models** | HeartCodec, Qwen3-Embedding-0.6B, SymbolicTranscriptor (YourMT3 + chord recognition) |
| **Lyrics Support** | ✅ |
| **Training** | cross-cover training with partial conditioning |
| **Vram** | lazy loading keeps only the active stage resident; tested with PyTorch 2.10 / CUDA 13 on an NVIDIA B300 |
| **Evaluation** | six-system objective study plus a 22-participant human study |

**Features:** Symbolic rather than acoustic reference conditioning: the reference song is reduced to a lead sheet (melody, chords, optional drums) and injected through gated adaptive cross-attention, which separates "what the song is" from "how it is performed" — enabling remixes that keep identity while changing genre, instrumentation, topic, mood, and lyrics, and enabling pure MIDI-to-cover generation with no audio reference at all.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa/MuLaCover)
[![GitHub][link-github]](https://github.com/HeartMuLa/MuLaCover)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:mulacover.md -->
<!-- MODEL:yue2-3b.md -->
<details id="yue2-3b">
<summary>YuE2</summary>

### YuE2 (3B)

**Description:** YuE2 is the second-generation open music generation model from the m-a-p (Multimodal Art Projection) team, producing complete 48 kHz stereo songs — vocals plus accompaniment — from a style prompt and lyrics, with benchmark scores rivaling Suno v5 on WildSongBench (6.73 SongBench average, 6.96 best-of-8, vs Suno v5's 6.87). Its distinguishing feature is an editable symbolic score: an AR–NAR Mixture-of-Transformers backbone first writes an ABC-notation plan (melody-only or melody plus chords), then generates semantic tokens and acoustic latents through flow matching, which a VAE decodes to stereo audio. Users can edit the score by hand, supply their own ABC, or let an LLM agent iteratively reharmonize, restyle, and rewrite lyrics across multiple revision rounds; a zero-shot cover workflow conditions generation on a transcribed melody (via the companion SheetSage2 model) while preserving song identity. Runs locally on a single 24GB GPU — a 3.6-minute song in ~71 seconds on an RTX 4090 — and ships with companion models (YuE2-Vae, MERT-v2 encoders, SheetSage2 transcription) plus the WildSongBench benchmark. Model weights are non-commercial (CC BY-NC 4.0); the YuE2 technical report is forthcoming and the original YuE paper is cited in the meantime.

**Release Date:** September 9, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Singing Generation** | ✅ |
| **Lyrics Support** | ✅ |
| **Long Form** | ✅ |
| **Streaming** | ❌ |
| **Input Modalities** | lyrics, style prompt, ABC score (optional) |
| **License** | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |
| **Parameters** | 3.6B |
| **Architecture** | AR–NAR Mixture-of-Transformers + flow matching + VAE |
| **Sample Rate** | 48 kHz stereo |
| **Vram** | 24GB GPU (~11 GiB peak, BF16) |
| **Speed** | 3.6-min song in ~71s on RTX 4090 |
| **Editable Score** | ✅ |
| **Agentic Editing** | ✅ |
| **Cover Songs** | ✅ |
| **Languages** | English, Mandarin |

**Features:** Symbolic planning as a first-class interface: the model writes an editable ABC-notation score (melody plus optional chords) before synthesis, so melody and harmony can be shaped directly, an LLM agent can translate musical feedback into iterative score/lyric revisions, and transcribed melodies (SheetSage2) drive zero-shot covers — cutting lyric phoneme error from YuE 1's 36% to 8.4% while running on a single 24GB GPU.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/m-a-p/YuE2-3B)
[![GitHub][link-github]](https://github.com/multimodal-art-projection/YuE)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2503.08638)
[![Demo][link-demo]](https://map-yue2.github.io/)
[![HFSpaces][link-hfspaces]](https://huggingface.co/spaces/mrfakename/yue2-3b)


**Additional Tools:**

| Tool | Type | Author |
|------|------|--------|
| YuE2 Nodes | ![ComfyUI node][tool-type-comfyui-node] | [![piscesbody][tool-author-piscesbody]](https://github.com/piscesbody/ComfyUI-YuE2) |
| YuE2 T8 | ![ComfyUI node][tool-type-comfyui-node] | [![T8mars][tool-author-t8mars]](https://github.com/T8mars/Comfyui-YuE2-T8) |
| FL YuE2 | ![ComfyUI node][tool-type-comfyui-node] | [![filliptm][tool-author-filliptm]](https://github.com/filliptm/ComfyUI-FL-YuE2) |
| YuE2 Trainer | ![Trainer][tool-type-trainer] | [![Starnodes2024][tool-author-starnodes2024]](https://github.com/Starnodes2024/ComfyUI-YuE2-Trainer) |
| ComfyUI Weights | ![Weights][tool-type-weights] | [![Comfy-Org][tool-author-comfy-org]](https://huggingface.co/Comfy-Org/YuE2) |
| IRA Merge | ![Weights][tool-type-weights] | [![goldhub][tool-author-goldhub]](https://huggingface.co/goldhub/YuE2-3B-Ruach_Studio-IRA-Merge) |
| RS Finetunes | ![Weights][tool-type-weights] | [![goldhub][tool-author-goldhub]](https://huggingface.co/goldhub/YuE2-RS-Finetunes) |
| audio.cpp GGUF | ![GGUF][tool-type-gguf] | [![audio-cpp][tool-author-audio-cpp]](https://huggingface.co/audio-cpp/Yue2-3B-GGUF) |
| Realaudio Tokenizer | ![Tokenizer][tool-type-tokenizer] | [![drbaph][tool-author-drbaph]](https://huggingface.co/drbaph/yue2-mothersuperior-realaudio-tokenizer-comfyui) |
| YuE2gen Studio | ![Web UI][tool-type-web-ui] | [![dynamohum][tool-author-dynamohum]](https://github.com/dynamohum/YuE2gen-studio) |
| Industrial Rock | ![LoRA][tool-type-lora] | [![monsterovich][tool-author-monsterovich]](https://huggingface.co/monsterovich/yue2-industrial-rock-lora) |
| LoRA Sandbox | ![LoRA][tool-type-lora] | [![guey-khala-mari][tool-author-guey-khala-mari]](https://huggingface.co/guey-khala-mari/yue2_lora_sandbox) |
| Hum-to-Song | ![LoRA][tool-type-lora] | [![Mothersuperior][tool-author-mothersuperior]](https://huggingface.co/Mothersuperior/YuE2-hum-to-song) |
| Instrumental CoT | ![LoRA][tool-type-lora] | [![Mothersuperior][tool-author-mothersuperior]](https://huggingface.co/Mothersuperior/YuE2-instrumental-cot-full-loras) |
| Instrumental KTO | ![LoRA][tool-type-lora] | [![stevensu][tool-author-stevensu]](https://huggingface.co/stevensu/YuE2-3B-instrumental-kto-lora) |
| Earthdrone | ![LoRA][tool-type-lora] | [![TheMindExpansionNetwork][tool-author-themindexpansionnetwork]](https://huggingface.co/TheMindExpansionNetwork/earthdrone_yue2_v1) |
| Steps From Hell | ![LoRA][tool-type-lora] | [![monsterovich][tool-author-monsterovich]](https://huggingface.co/monsterovich/yue2-steps-from-hell) |
| Keygen Music | ![LoRA][tool-type-lora] | [![monsterovich][tool-author-monsterovich]](https://huggingface.co/monsterovich/yue2-keygen-music-lora) |
| 1980s Eurodisco (deprecated) | ![LoRA][tool-type-lora] | [![jamespetts][tool-author-jamespetts]](https://huggingface.co/jamespetts/yue2-1980s-eurodisco-lora) |
| 1980s Italo Disco (deprecated) | ![LoRA][tool-type-lora] | [![jamespetts][tool-author-jamespetts]](https://huggingface.co/jamespetts/yue2-1980s-italo-disco-lora) |
| 1980s Two-Tone Ska (deprecated) | ![LoRA][tool-type-lora] | [![jamespetts][tool-author-jamespetts]](https://huggingface.co/jamespetts/yue2-1980s-two-tone-ska-lora) |
| Death Metal V1 | ![LoRA][tool-type-lora] | [![pduncan][tool-author-pduncan]](https://huggingface.co/pduncan/YuE2_Deathmetalv1_lora) |
| J-Pop T4 | ![LoRA][tool-type-lora] | [![storagejuju][tool-author-storagejuju]](https://huggingface.co/storagejuju/yue2-jpop-t4-lora) |
| Billie (Voice) | ![LoRA][tool-type-lora] | [![HaileyStorm][tool-author-haileystorm]](https://huggingface.co/HaileyStorm/sv-billie-yue2-lora) |
| Lorn | ![LoRA][tool-type-lora] | [![polinom100][tool-author-polinom100]](https://huggingface.co/polinom100/yue2-lorn-lora) |
| Phonk | ![LoRA][tool-type-lora] | [![supermind][tool-author-supermind]](https://huggingface.co/supermind/YuE2-phonk-lora) |
| Ethio-Music | ![LoRA][tool-type-lora] | [![Behailut][tool-author-behailut]](https://huggingface.co/Behailut/Ethio-Music-YuE2) |
| ArabMaqamRock v3 | ![LoRA][tool-type-lora] | [![akbargherbal][tool-author-akbargherbal]](https://huggingface.co/akbargherbal/arabmaqamrock-yue2-lora) |
| Arabic Instrumental | ![LoRA][tool-type-lora] | [![akbargherbal][tool-author-akbargherbal]](https://huggingface.co/akbargherbal/arabic-instrumental-yue2-lora) |
| ArabMaqamRock Blends | ![LoRA][tool-type-lora] | [![akbargherbal][tool-author-akbargherbal]](https://huggingface.co/akbargherbal/arabmaqamrock-blend-yue2-lora) |
| DreamPop v2 | ![LoRA][tool-type-lora] | [![atomtanstudio][tool-author-atomtanstudio]](https://huggingface.co/atomtanstudio/lora-library/tree/main/yue2/dreampop) |
| Industrial v1 | ![LoRA][tool-type-lora] | [![atomtanstudio][tool-author-atomtanstudio]](https://huggingface.co/atomtanstudio/lora-library/tree/main/yue2/industrial) |
| Old School Hip-Hop | ![LoRA][tool-type-lora] | [![atomtanstudio][tool-author-atomtanstudio]](https://huggingface.co/atomtanstudio/lora-library/tree/main/yue2/oldschoolhiphop) |
| Bulgarian Voices | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-blgr-bulgarian-voices) |
| Chanson Française | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-chnsn-chanson-francaise) |
| Canzone Italiana | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-cnzn-canzone-italiana) |
| Qawwali / Sufi / Tabla | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-qwwl-qawwali-sufi-tabla) |
| Militant Reggae | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-mltnt-militant-reggae) |
| Folk Troubadour | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-trbdr-folk-troubadour) |
| Quiet Storm | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-qtstrm-quiet-storm) |
| Raspy Rock-Soul | ![LoRA][tool-type-lora] | [![becausereasons][tool-author-becausereasons]](https://huggingface.co/becausereasons/yue2-grvl-raspy-rock-soul) |
| Particle Sliders | ![Concept slider][tool-type-concept-slider] | [![ntc-ai][tool-author-ntc-ai]](https://huggingface.co/ntc-ai/yue2-particle-sliders) |
| Concept Sliders | ![ComfyUI node][tool-type-comfyui-node] | [![mikkel][tool-author-mikkel]](https://github.com/mikkel/yue2-concept-sliders) |
| VAE-RS x3 | ![VAE][tool-type-vae] | [![goldhub][tool-author-goldhub]](https://huggingface.co/goldhub/YuE2-VAE-RS-x3) |
| VAE Merge 0.666 | ![VAE][tool-type-vae] | [![Mothersuperior][tool-author-mothersuperior]](https://huggingface.co/Mothersuperior/YuE2-Vae-merge-0.666) |
| Legacy VAE | ![VAE][tool-type-vae] | [![m-a-p][tool-author-m-a-p]](https://huggingface.co/m-a-p/YuE2-Vae-legacy) |
| YuE2 VAE | ![VAE][tool-type-vae] | [![m-a-p][tool-author-m-a-p]](https://huggingface.co/m-a-p/YuE2-Vae) |


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:yue2-3b.md -->
<!-- MODEL:midigenai.md -->
<details id="midigenai">
<summary>MIDI Gen AI</summary>

### MIDI Gen AI (midigenai)

**Description:** midigenai is a GPT-style decoder-only transformer trained from scratch on ~408k symbolic MIDI files (Lakh, LAMD, MAESTRO, POP909, GiantMIDI) for real-time music continuation — play a phrase and the model answers with a coherent continuation, streaming note by note. The default v3 checkpoint (113M parameters) uses a 641-token MidiTok event vocabulary and a 2048-token context, and an MLX backend runs it at ~800 tokens/s on Apple silicon — fast enough for call-and-response jamming inside Ableton Live (~0.5 s latency via the ableton-mcp-pro control surface). The model is symbolic-only: it reads and writes MIDI, with no audio synthesis.

**Release Date:** September 2, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Streaming** | ✅ |
| **Real Time** | ✅ |
| **Input Modalities** | MIDI |
| **Output** | MIDI (symbolic only, no audio) |
| **License** | ![MIT][license-mit] |
| **Parameters** | 113M (v3 default); 25M pilot |
| **Architecture** | GPT-style decoder-only transformer (RoPE, SwiGLU, RMSNorm, FlashAttention-2) |
| **Vocabulary** | 641 event tokens (MidiTok MIDILike) |
| **Context** | 2048 tokens |
| **Training Data** | ~408k MIDI files (Lakh, LAMD, MAESTRO, POP909, GiantMIDI) |
| **Checkpoints** | v2-pilot, v2-production, v2-100m, v3 (default) |
| **Ableton Integration** | ✅ |
| **Mlx Backend** | ✅ |
| **Tempo Invariant** | ✅ |

**Features:** Small-scale from-scratch design: a custom 641-token event vocabulary (MidiTok MIDILike) with RoPE/SwiGLU/RMSNorm beats GPT-2 fine-tunes on every axis (~2.5x fewer tokens per note, 60% less repetition, an order of magnitude faster inference); tempo is stripped at training and re-applied at decode for tempo-invariant learning, and a preallocated-KV-cache MLX backend with one-step-ahead pipelined decoding makes real-time DAW integration practical.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/nicholasbien/midigenai)
[![GitHub][link-github]](https://github.com/nicholasbien/midigenai)
[![Demo][link-demo]](https://nicholasbien.com/midi)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:midigenai.md -->
<!-- MODEL:vibe.md -->
<details id="vibe">
<summary>VIBE</summary>

### VIBE (Video Instruction-aligned Background Music gEneration)

**Description:** VIBE generates background music for a video that follows an explicit text instruction — not just "music that fits this video," but music that fits *and* does what the user asked (tempo, key, mood, instrumentation). Rather than converting audio to discrete tokens, it models music in a continuous latent space: a MiniCPM4-0.5B-based multimodal semantic LM produces planning latents, a RITE (Residual Integration Transformer Encoder) stack refines them, and a local diffusion transformer (LocDiT) denoises under conditional flow matching before a music VAE decodes to 48 kHz stereo. Video conditioning enters through a frozen CLIP ViT-B/32 encoder and semantic routing merges the video and instruction signals into a single conditioning stream. The released checkpoint is the Stage-5 RL policy (GRPO against a Qwen2.5-Omni-7B judge plus deterministic tempo/key rewards), with the LoRA already folded into the base weights. Built on VoxCPM, adapted from speech to music; accepts both video-to-music (first 10 s of the clip) and instruction-only text-to-music, and outputs short-form instrumental music.

**Release Date:** August 31, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Video To Music** | ✅ |
| **Text To Music** | ✅ |
| **Streaming** | ❌ |
| **Input Modalities** | video (first 10s, 8 CLIP frames), text instruction |
| **Output** | 48 kHz stereo, short-form instrumental |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Parameters** | 953.5M |
| **Architecture** | MiniCPM4-0.5B semantic LM + RITE + LocDiT flow matching + music VAE |
| **Base Model** | MiniCPM4-0.5B (Apache-2.0) |
| **Rl Method** | GRPO vs Qwen2.5-Omni-7B judge + verifiable tempo/key rewards |
| **Continuous Latents** | yes (no audio tokenizer) |

**Features:** Instruction alignment through reinforcement learning: GRPO against a multimodal LLM judge (Qwen2.5-Omni-7B watches the video and listens to the generated music, scoring musicality, text-music alignment, and video-music alignment via constrained digit-logit decoding) combined with hard verifiable rewards — rule-based tempo/BPM and musical-key agreement measured on the generated audio, deterministic and immune to reward hacking — on top of a tokenizer-free continuous-latent stack that avoids the quality ceiling and codebook artifacts of discrete tokenization.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/aryanvibhosale/vibe)
[![GitHub][link-github]](https://github.com/aryanvibhosale/vibe)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2608.30125)
[![Demo][link-demo]](https://vibe-text-video-to-music-generation.github.io/vibe/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:vibe.md -->
<!-- MODEL:omge-neural-granular-engine.md -->
<details id="omge-neural-granular-engine">
<summary>0MGE (Neural Granular Engine)</summary>

### 0MGE (Neural Granular Engine)

**Description:** 0MGE is a pre-trained neural granular engine for AI music generation from your own music — scan, train, and generate entirely locally. It scans audio files into millions of micro-grains and trains a navigator to reassemble those grains into new drone landscapes, textures, and atmospheres; the shipped checkpoint was trained on 2,389 tracks (~48 hours) with a 566K-grain pool across three hierarchy tiers (micro/meso/macro). The architecture is a MultiNavigator Transformer (4 heads, 3 layers, 192 hidden) whose six independent stream heads select grains over band-split roles (sub, drums, harmonic, texture, presence, air), steered by a z0-inspired attractor field for long-range coherence. Output is stereo WAV at 22,050 Hz. It is explicitly not text-to-music: generation is conditioned on the learned grain field rather than prompts.

**Release Date:** August 21, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Text To Music** | ❌ |
| **Input Modalities** | audio (reference music library) |
| **Streaming** | ❌ |
| **License** | ![MIT][license-mit] |
| **Architecture** | MultiNavigator Transformer (4 heads / 3 layers / 192 hidden) + attractor field |
| **Grain Pool** | 566K grains (micro ~55ms / meso ~300ms / macro ~3s) |
| **Sample Rate** | 22.05 kHz stereo WAV |
| **Quantization** | INT8 navigator available (weights-only) |
| **Local Inference** | yes |

**Features:** Grain-field navigation instead of token prediction: six band-specialized transformer stream heads pick from a 566K-grain hierarchical pool via softmax over pool similarities, while a learned per-stream attractor field pulls generation toward musically meaningful directions instead of a random walk — enabling long-range coherent drones/textures generated entirely offline.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/0penAGI/0MGE)
[![GitHub][link-github]](https://github.com/0penAGI/0MGE)
[![Demo][link-demo]](https://0penagi.github.io/0MGE/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:omge-neural-granular-engine.md -->
<!-- MODEL:minimax-music3.md -->
<details id="minimax-music3">
<summary>MiniMax Music 3</summary>

### MiniMax Music 3

**Description:** MiniMax Music 3 is a high-performance music generation model for creating complete songs up to five minutes long. Conditioned on lyrics and a detailed music description, it generates structurally coherent songs with expressive vocals, evolving arrangements, and stable long-form audio quality. It combines an 8B Global LLM for long-range musical structure, a 0.6B Local LLM for frame-level acoustic detail, and a continuous hidden-state synthesis system based on Flow Matching and Flow-VAE, producing 32 kHz, 16-bit stereo WAV audio.

**Release Date:** August 13, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Singing Generation** | ✅ |
| **Long Form** | ✅ |
| **Streaming** | ❌ |
| **Input Modalities** | lyrics, music description |
| **License** | ![MiniMax Comm][license-minimax-community] |
| **Base Model** | Qwen3-8B |
| **Architecture** | 8B Global LLM + 0.6B Local LLM + Flow Matching/VAE |
| **Sample Rate** | 32 kHz stereo WAV |
| **Max Duration** | 5 minutes |

**Features:** Hierarchical autoregressive Hybrid-LM: an 8B Global LLM (initialized from Qwen3-8B) models long-range song structure frame by frame while a 0.6B Local LLM restores fine-grained acoustic codebooks, and the two LLMs' final hidden states are fused and passed through Flow Matching (2.4B) + a Flow-VAE decoder to synthesize continuous 32 kHz stereo audio — enabling native five-minute, end-to-end coherent song generation.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/MiniMaxAI/MiniMax-Music3)
[![GitHub][link-github]](https://github.com/MiniMax-AI/MiniMax-Music3)
[![Demo][link-demo]](https://minimax-ai.github.io/music3-demo/)
[![Website][link-website]](https://www.minimax.io)


**Additional Tools:**

| Tool | Type | Author |
|------|------|--------|
| Reggae Test V1 4k | ![LoRA][tool-type-lora] | [![SimpleTuner][tool-author-simpletuner]](https://huggingface.co/SimpleTuner/minimaxmusic-reggae-test-lora-comfyui-v1-4k) |
| Particle Sliders | ![Concept slider][tool-type-concept-slider] | [![ntc-ai][tool-author-ntc-ai]](https://huggingface.co/ntc-ai/minimax-music3-particle-sliders) |
| Native Pack | ![GGUF][tool-type-gguf] | [![echomom][tool-author-echomom]](https://huggingface.co/echomom/echomom-minimax-music3-native) |
| Composer 5.7B Distilled | ![Weights][tool-type-weights] | [![Mothersuperior][tool-author-mothersuperior]](https://huggingface.co/Mothersuperior/minimax-music3-composer-5.7b-distilled) |
| Suno Reggae V1 | ![LoRA][tool-type-lora] | [![bghira][tool-author-bghira]](https://huggingface.co/bghira/minimax-music-suno-reggae-rank128-v1) |
| Suno Reggae V2 | ![LoRA][tool-type-lora] | [![bghira][tool-author-bghira]](https://huggingface.co/bghira/minimax-music-suno-reggae-rank128-v2) |
| Suno Reggae H3 | ![LoRA][tool-type-lora] | [![bghira][tool-author-bghira]](https://huggingface.co/bghira/minimaxh3-suno-reggae-rank128) |
| Music3Lab | ![Toolkit][tool-type-toolkit] | [![coolpoodle][tool-author-coolpoodle]](https://huggingface.co/coolpoodle/music3lab) |
| W4A8 BF16 (ComfyUI) | ![Quant][tool-type-quant] | [![dummy9996][tool-author-dummy9996]](https://huggingface.co/dummy9996/MiniMax-Music3-w4a8-bf16-comfyui/tree/main) |
| DiT + Text Encoder Quants | ![GGUF][tool-type-gguf] | [![molbal][tool-author-molbal]](https://huggingface.co/molbal/Minimax-Music3-GGUF) |
| Single-File Quants (Q2_K-Q6_K) | ![GGUF][tool-type-gguf] | [![realrebelai][tool-author-realrebelai]](https://huggingface.co/realrebelai/MiniMax-Music-3_GGUFs/tree/main) |
| Text Encoder (FP16/FP8) | ![Encoder][tool-type-encoder] | [![rzgar][tool-author-rzgar]](https://huggingface.co/rzgar/minimax_music3_text_encoder_fp16_fp8) |
| Latent Refiner v0.10 | ![Refiner][tool-type-refiner] | [![terminusresearch][tool-author-terminusresearch]](https://huggingface.co/terminusresearch/minimax-music3-latent-refiner-v0.10) |
| Replanner Experiment | ![Refiner][tool-type-refiner] | [![terminusresearch][tool-author-terminusresearch]](https://huggingface.co/terminusresearch/minimax-music3-replanner-experiment) |
| Q8 Pack | ![GGUF][tool-type-gguf] | [![echomom][tool-author-echomom]](https://huggingface.co/echomom/echomom-minimax-music3-q8) |
| Open RVQ Encoder | ![Encoder][tool-type-encoder] | [![SimpleTuner][tool-author-simpletuner]](https://huggingface.co/SimpleTuner/open-rvq-encoder-minimax-music3) |
| Open RVQ Encoder Pooled V4 | ![Encoder][tool-type-encoder] | [![Mothersuperior][tool-author-mothersuperior]](https://huggingface.co/Mothersuperior/open-rvq-encoder-minimax-music3-169m-pooled-v4) |
| Open RVQ Encoder Hotstep V1 | ![Encoder][tool-type-encoder] | [![scragnog][tool-author-scragnog]](https://huggingface.co/scragnog/open-rvq-encoder-minimax-music3-169m-hotstep-v1) |
| Fiona Crapple | ![LoRA][tool-type-lora] | [![terminusresearch][tool-author-terminusresearch]](https://huggingface.co/terminusresearch/minimax-music3-lm-lora-fiona-crapple) |
| Music3 Latent Replanner | ![ComfyUI node][tool-type-comfyui-node] | [![bghira][tool-author-bghira]](https://github.com/bghira/minimax-music3-latent-replanner) |
| MiniMax Music Training Guide | ![Guide][tool-type-guide] | [![bghira][tool-author-bghira]](https://github.com/bghira/SimpleTuner/blob/main/documentation/quickstart/MINIMAX_MUSIC.md) |


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:minimax-music3.md -->
<!-- MODEL:symphonygen.md -->
<details id="symphonygen">
<summary>SymphonyGen</summary>

### SymphonyGen

**Description:** A 3D hierarchical framework for contemporary cinematic orchestration, accepted at ISMIR 2026. Decomposes symphonic scores along the Bar, Track, and Event axes with a cascading decoder architecture that keeps decoding memory far below flat token streams. Conditions generation on a beat-quantized multi-voice harmony skeleton ("short-score" conditioning) that may be user-written, analyzed, or model-generated — enabling outline control while producing full orchestral textures. Refined with GRPO (Group Relative Policy Optimization) using a cross-modal acoustic reward from CLaMP 3 audio embeddings, and suppresses tonal clashes at inference time with dissonance-averse sampling.

**Release Date:** August 3, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Input Modalities** | text (harmony skeleton / short-score conditioning) |
| **Streaming** | ❌ |
| **Languages** | - |
| **License** | ![MIT][license-mit] |
| **Architecture** | 3D hierarchical cascading decoder (Bar × Track × Event) |
| **Conditioning** | beat-quantized multi-voice harmony skeleton |
| **Reinforcement Learning** | GRPO with CLaMP 3 audio reward |
| **Dissonance Averse Sampling** | yes |
| **Output Format** | symbolic (MIDI / orchestral scores) |
| **Accepted** | ISMIR 2026 |
| **Pipeline Tag** | reinforcement-learning |
| **Library** | pytorch |

**Features:** A 3D hierarchical cascading decoder that decomposes orchestral scores along the Bar, Track, and Event axes — keeping decoding memory far below flat token streams while enabling conditioning at every structural level. A beat-quantized harmony skeleton provides "short-score" conditioning (user-written, analyzed, or model-generated), and the model is refined with GRPO against a cross-modal acoustic reward from CLaMP 3 audio embeddings, plus a dissonance-averse sampling algorithm that suppresses unintended tonal clashes during inference.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/SymphonyGen/SymphonyGen)
[![GitHub][link-github]](https://github.com/symphonygen/symphonygen)
[![Website][link-website]](https://symphonygen.github.io/)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2604.25498)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:symphonygen.md -->
<!-- MODEL:vocalrender.md -->
<details id="vocalrender">
<summary>VocalRender</summary>

### VocalRender

**Description:** A score-native singing voice synthesis model that directly transforms composer-oriented symbolic scores — lyrics, MIDI pitches, note values, and tempo — into expressive 48 kHz singing audio. Combines an interleaved lyric–note representation (preserving note-to-word alignment and melisma), continuous acoustic latents via AudioVAE, and autoregressive diffusion for global prosody modeling. Does not require phoneme-level durations, an explicit duration predictor, or a time-aligned acoustic reference. Fine-tuned from VoxCPM2 on the open-source CrawlSinger-OS dataset.

**Release Date:** July 30, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Input Modalities** | text (lyrics + MIDI pitches + note values + tempo) |
| **Streaming** | ❌ |
| **Languages** | Chinese |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Duration** | score-dependent (variable length) |
| **Sample Rate** | 48 kHz |
| **Base Model** | openbmb/VoxCPM2 |
| **Architecture** | interleaved lyric–note representation + AudioVAE + autoregressive diffusion |
| **Pipeline Tag** | text-to-speech |
| **Singing Voice Synthesis** | yes |
| **Score Native** | yes (no phoneme-level durations needed) |
| **Melisma Support** | yes |
| **Training Dataset** | pymaster/CrawlSinger-OS (open-source) |
| **Variants** | VocalRender (base), VocalRender-Pro |

**Features:** Score-native singing voice synthesis: an interleaved representation serializes BPM followed by each lyric syllable and its associated (pitch, note-value) pairs, retaining lyric-to-note alignment and supporting melisma — eliminating the need for phoneme-level durations or time-aligned acoustic references. AudioVAE compresses singing into continuous acoustic latents that preserve fine pitch, timbre, and articulation, while an autoregressive diffusion model handles global prosody modeling and local reconstruction.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/pymaster/VocalRender)
[![GitHub][link-github]](https://github.com/pymaster17/VocalRender)
[![Website][link-website]](https://pymaster17.github.io/VocalRender/)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2607.27768)
[![HuggingFace][link-huggingface]](https://huggingface.co/datasets/pymaster/CrawlSinger-OS)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:vocalrender.md -->
<!-- MODEL:allegretto-mini.md -->
<details id="allegretto-mini">
<summary>Allegretto Mini</summary>

### Allegretto Mini

**Description:** A lightweight, local-first AI music generation model by OSAMA INC (India). Synthesizes stereo audio at 44.1 kHz directly from text prompts using ONNX Runtime — no cloud API, no server-side GPU, no PyTorch dependency required. Built on a three-stage pipeline (T5Gemma text encoder → 20-layer DiT with 8-step rectified-flow sampling → SAME-S decoder) derived from the Stable Audio 3 Small architecture, independently int4-quantized and packaged for efficient local deployment. Total download size ~640 MB.

**Release Date:** July 27, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | ~640 MB (int4 quantized ONNX) |
| **Music Gen** | ✅ |
| **Input Modalities** | text |
| **Streaming** | ❌ |
| **Languages** | English |
| **License** | ![Stability AI][license-stability-ai] |
| **Duration** | up to 10s (default), 8 diffusion steps |
| **Sample Rate** | 44.1 kHz stereo |
| **Platforms** | CPU (ONNX Runtime), GPU (ONNX Runtime EP) |
| **Library** | onnxruntime (no PyTorch needed) |
| **Architecture** | T5Gemma encoder (768-dim, 256 tokens) + 20-layer DiT + SAME-S decoder |
| **Quantization** | int4 MatMulNBits (block_size=16), GatherBlockQuantized for embeddings |
| **Text To Music** | ✅ |
| **Local First** | yes |

**Features:** A production-grade text-to-music model compressed to ~640 MB of int4 ONNX weights that runs entirely on-device via ONNX Runtime — no Python or PyTorch required. The three-stage pipeline (T5Gemma → DiT → SAME-S) is derived from the Stable Audio 3 Small architecture but independently quantized and repackaged for CPU-first local inference, making it one of the smallest and most portable open-weight music generation models available.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/Dev4285/Allegretto-Mini)
[![GitHub][link-github]](https://github.com/aryanisproinroblox-source/Allegretto-Mini)
[![Demo][link-demo]](https://huggingface.co/spaces/Dev4285/Allegretto-Mini-Demo)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:allegretto-mini.md -->
<!-- MODEL:unimumo.md -->
<details id="unimumo">
<summary>UniMuMo</summary>

### UniMuMo

**Description:** A self-contained safe-artifact release of UniMuMo by Motius, repackaging the authors' published weights into a single verifiable checkpoint loaded via `motius.pipelines.unimumo.UniMuMoPipeline`. The model is a 24-layer, 1,024-dimensional dual-stream autoregressive Transformer operating over parallel music and motion token streams at a shared 50 Hz rate (Encodec 32 kHz audio with four 2,048-entry RVQ codebooks; HumanML3D-263 motion at 60 fps; T5-base text encoder and captioner). Supported routes include text-to-motion, text-to-music, joint text-to-music-motion, music-to-dance (AIST++), dance-to-music (D2M-GAN 86-clip protocol), plus captioning on both music and motion inputs. Maximum generation length per call is 10 seconds. The upstream paper is *UniMuMo: Unified Text, Music and Motion Generation* (Yang et al., arXiv 2410.04534).

**Release Date:** July 22, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Input Modalities** | text, audio, motion |
| **Streaming** | ❌ |
| **Languages** | English |
| **License** | ![Unknown][license-unknown] |
| **Release Type** | derivative repackage (Motius re-release) |
| **Upstreams Repo** | hanyangclarence/UniMuMo@a75ddac7 |
| **Pipeline** | motius.pipelines.unimumo.UniMuMoPipeline |
| **Duration** | up to 10 s per call |
| **Sample Rate** | 32 kHz (Encodec audio) |
| **Motion Representation** | HumanML3D-263 at 60 fps |
| **Music Representation** | Encodec 32 kHz, four 2,048-entry RVQ codebooks |
| **Shared Code Rate** | 50 Hz |
| **Architecture** | 24-layer, 1,024-D dual-stream autoregressive Transformer |
| **Text Encoder** | T5-base (encoder + captioner) |
| **Text To Music** | ✅ |
| **Text To Motion** | yes |
| **Joint Text Music Motion** | yes |
| **Music To Dance** | yes |
| **Dance To Music** | yes |
| **Music Captioning** | yes |
| **Motion Captioning** | yes |
| **Benchmarks** | HumanML3D (T2M, M2T), AIST++ (M2D, D2M-GAN 86-clip) |
| **Self Contained** | yes (no upstream import needed) |

**Features:** UniMuMo's novelty is a **single dual-stream autoregressive Transformer** that jointly generates synchronized music and motion tokens from text, plus the reverse routes — all from one set of weights, no external captioners or codecs required at runtime. Motius' release packages every component (Encodec, T5 encoder + captioner, SentencePiece tokenizer, HumanML3D normalization stats, configuration, provenance) into one safe artifact with explicit tensor-layout mapping and a pass-or-fail loader, so `UniMuMoPipeline.from_pretrained` exposes text-to-music-motion, music-to-dance, dance-to-music, and bidirectional captioning behind one entry point. Reproduction audit reports exact code/waveform parity with the upstream runtime (`RMSE=0`, `max abs err=0`) on all anchor routes.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/ZeyuLing/Motius-UniMuMo)
[![HuggingFace][link-huggingface]](https://huggingface.co/ClarenceY/unimumo)
[![GitHub][link-github]](https://github.com/hanyangclarence/UniMuMo)
[![Website][link-website]](https://hanyangclarence.github.io/unimumo_demo/)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2410.04534)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:unimumo.md -->
<!-- MODEL:magenta-realtime-2.md -->
<details id="magenta-realtime-2">
<summary>Magenta RealTime 2</summary>

### Magenta RealTime 2

**Description:** Open music generation model from Google DeepMind built for on-device streaming generation with low-latency control. Follow-up to Magenta RealTime, offering richer control and lower latency across text prompts, audio examples, and MIDI.

**Release Date:** May 28, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | 2.4B (base), 230M (small) |
| **Music Gen** | ✅ |
| **Input Modalities** | text, audio, MIDI |
| **Streaming** | ✅ |
| **Languages** | English (text prompts) |
| **License** | ![Apache 2.0][license-apache-2.0]<br>![CC BY 4.0][license-cc-by-4.0] |
| **Real Time** | ✅ |
| **Text To Music** | ✅ |
| **Audio To Music** | ✅ |
| **Midi Conditioning** | yes |
| **Continuous Generation** | ✅ |
| **Codec** | SpectroStream (stereo 48 kHz discrete tokens) |
| **Embedding** | MusicCoCa (contrastive audio-text) |
| **Architecture** | Decoder-only Transformer LLM with frame-wise autoregression (vs. chunk-wise in RealTime v1) |
| **Vram** | on-device (small config) |

**Features:** Decoder-only Transformer LLM that does frame-wise (not chunk-wise) autoregression over SpectroStream audio tokens, conditioned on MusicCoCa embeddings + MIDI tokens — bringing Gram-style frame-level latency to live music generation with both a `base` (2.4B) and `small` (230M) configuration sized for on-device deployment.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/google/magenta-realtime-2)
[![GitHub][link-github]](https://github.com/magenta/magenta-realtime)
[![Blog][link-blog]](https://magenta.withgoogle.com/magenta-realtime-2)
[![Demo][link-demo]](https://magenta.withgoogle.com/mrt2)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2508.04651)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:magenta-realtime-2.md -->
<!-- MODEL:lmdm.md -->
<details id="lmdm">
<summary>Live Music Diffusion Models (LMDM)</summary>

### Live Music Diffusion Models (LMDM)

**Description:** A framework for efficient fine-tuning and post-training of interactive diffusion music generators. LMDM enables text-to-music generation, live generative-delay interaction (a guitarist/saxophonist/cellist can play into the model and trigger accompaniment in real time), time-varying prompt transitions, and stem-conditioned accompaniment generation across lookahead windows (+2 s / 0 s / −2 s).

**Release Date:** May 21, 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Input Modalities** | text, audio prompt, audio stem, MIDI / sketch conditions |
| **Streaming** | ✅ |
| **License** | ![MIT][license-mit] |
| **Text To Music** | ✅ |
| **Audio To Music** | ✅ |
| **Real Time** | ✅ |
| **Time Varying Prompts** | yes |
| **Accompaniment Lookahead** | +2 s / 0 s / −2 s |
| **Architecture** | Diffusion-based generator + efficient fine-tuning / post-training |
| **Authors** | Novack, Brade, Kim, Flores García, Shikarpur, Talegaonkar, Kim, Chen, McAuley, Berg-Kirkpatrick, Huang |
| **Training Data** | Jamendo + humpback-whale-call (per the supplementary demos) |

**Features:** A training and post-training recipe that turns a base music-diffusion model into an interactive live instrument: efficient fine-tuning plus a generative-delay deployment with controllable accommodation across positive, zero, and negative stem lookahead — shown in production-quality demos with instrumentalists performing alongside the model in real time.

**Links:**
[![Website][link-website]](https://stephenbrade.github.io/lmdm-public/)
[![GitHub][link-github]](https://github.com/ZacharyNovack/live-music-diffusion-models)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2605.22717)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:lmdm.md -->
<!-- MODEL:stable-audio-3.md -->
<details id="stable-audio-3">
<summary>Stable Audio 3</summary>

### Stable Audio 3

**Description:** A state-of-the-art open platform for fast, high-quality audio and music generation built around a diffusion transformer and the SAME (Semantic-Acoustic Music Encoder) autoencoder. Ships in four variants — Small-Music, Small-SFX, Medium, and Large (API only) — covering lightweight CPU inference up to the highest-quality 2.7B parameter model. Supports variable-length generation up to 380 seconds and built-in LoRA fine-tuning.

**Release Date:** May 20, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | 433M (Small) / 1.4B (Medium) / 2.7B (Large, API only) |
| **Music Gen** | ✅ |
| **Input Modalities** | text, audio (audio-to-audio editing + inpainting/continuation) |
| **Streaming** | ❌ |
| **Languages** | English |
| **License** | ![Stability AI][license-stability-ai] |
| **Duration** | up to 380s (Medium / Large), 120s (Small) |
| **Sample Rate** | 44.1 kHz stereo, 256-dim latents |
| **Platforms** | CPU (Small), CUDA / TensorRT (Medium), CoreML / MLX (Apple Silicon) |
| **Text To Audio** | yes |
| **Audio To Audio** | yes (editing + inpainting/continuation) |
| **Lora Training** | yes (built-in `uv sync --extra lora`; MLX LoRA training on Apple Silicon) |
| **Api Only Variant** | large (2.7B) |

**Features:** Open-weight diffusion transformer paired with the SAME (Semantic-Acoustic Music Encoder) autoencoder — a stereo 44.1 kHz model with 256-dimensional latents optimized for both generative tractability and high-quality reconstruction. Variable-length generation avoids wasting inference time on unused latents, and built-in stackable LoRA personalization runs at small, medium, and large scales (plus a pure-MLX LoRA path on Apple Silicon).

**Links:**
[![GitHub][link-github]](https://github.com/Stability-AI/stable-audio-3)
[![HuggingFace][link-huggingface]](https://huggingface.co/collections/stabilityai/stable-audio-3)
[![HuggingFace][link-huggingface]](https://huggingface.co/collections/stabilityai/stable-audio-3-extra)
[![Demo][link-demo]](https://huggingface.co/spaces/stabilityai/stable-audio-3)
[![Blog][link-blog]](https://stability.ai/news-updates/meet-stable-audio-3-the-model-family-built-for-artistic-experimentation-with-open-weight-models)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2605.17991)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:stable-audio-3.md -->
<!-- MODEL:tiny-mozart-v2-85m.md -->
<details id="tiny-mozart-v2-85m">
<summary>TinyMozart v2 85M</summary>

### TinyMozart v2 85M

**Description:** Unconditional MIDI classic piano music generator trained on the Google MAESTRO V3 MIDI dataset. Tiny (85M) and CPU-friendly, designed to make local unconditional piano generation accessible.

**Release Date:** May 3, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | 85M |
| **Music Gen** | ✅ |
| **Input Modalities** | unconditional (no prompt) |
| **Streaming** | ❌ |
| **License** | ![Unknown][license-unknown] |
| **Text To Music** | ❌ |
| **Midi Output** | yes |
| **Architecture** | not specified (small autoregressive model) |
| **Training Data** | Google MAESTRO V3 MIDI dataset |
| **Vram** | CPU-runnable (designed for low-resource local use) |

**Features:** 85M-parameter conditional-free MIDI piano generator trained on MAESTRO V3 — designed to be the smallest viable entry point for unconditional symbolic music generation on commodity hardware, paired with a `use.py` inference script that runs on CPU.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/LH-Tech-AI/TinyMozart_v2_85M)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:tiny-mozart-v2-85m.md -->
<!-- MODEL:ace-step-15.md -->
<details id="ace-step-15">
<summary>ACE-Step 1.5</summary>

### ACE-Step 1.5

**Description:** The most powerful local music generation model outperforming most commercial alternatives. Supports Mac, AMD, Intel, and CUDA devices.

**Release Date:** February 20, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | 0.6B-4B (LM), DiT variants |
| **Music Gen** | ✅ |
| **Input Modalities** | text (lyrics 50+ langs), reference audio |
| **Streaming** | ❌ |
| **Languages** | 50+ |
| **License** | ![MIT][license-mit] |
| **Duration** | 10s - 10min |
| **Vram** | <4GB |
| **Platforms** | CUDA, MPS, ROCm, XPU, CPU |
| **Voice2Bgm** | ✅ |
| **Track Separation** | ✅ |
| **Lyrics Support** | ✅ |
| **Text To Music** | ✅ |
| **Reference Audio** | ✅ |

**Features:** Local-first music generation with broad hardware support (CUDA, MPS, ROCm, XPU, CPU) and a flexible DiT-based LM variant that adapts scale to available compute.

**Links:**
[![GitHub][link-github]](https://github.com/ace-step/ACE-Step-1.5)
[![HuggingFace][link-huggingface]](https://huggingface.co/ACE-Step/Ace-Step1.5)
[![Website][link-website]](https://ace-step.github.io/ace-step-v1.5.github.io/)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2602.00744)


**Additional Tools:**

| Tool | Type | Author |
|------|------|--------|
| Nepali Folk | ![LoRA][tool-type-lora] | [![pradipbasnet68][tool-author-pradipbasnet68]](https://huggingface.co/pradipbasnet68/nepali-folk-acestep-1.5-lora) |
| South India Parai | ![LoRA][tool-type-lora] | [![boobalanit][tool-author-boobalanit]](https://huggingface.co/boobalanit/ACE-Step-1.5-SouthIndiaParaiLoRA) |
| WebGPU Weights | ![Weights][tool-type-weights] | [![FluidInference][tool-author-fluidinference]](https://huggingface.co/FluidInference/ace-step-webgpu-models) |
| Fizgig Model EQ | ![LoRA][tool-type-lora] | [![ShootTheSound][tool-author-shootthesound]](https://huggingface.co/ShootTheSound/Fizgig-ACE-Step-1.5-XL-Model-EQ) |
| Kannaka | ![LoRA][tool-type-lora] | [![flaukowski][tool-author-flaukowski]](https://huggingface.co/flaukowski/kannaka-ace-step-lora) |
| GTSinger Alto2 Clean Pop (Base) | ![LoRA][tool-type-lora] | [![DanielMarius][tool-author-danielmarius]](https://huggingface.co/DanielMarius/dms-gtsinger-en-alto2-clean-pop-ace15-base-200e-20260806) |
| GTSinger Alto2 Natural 100e (Turbo) | ![LoRA][tool-type-lora] | [![DanielMarius][tool-author-danielmarius]](https://huggingface.co/DanielMarius/dms-gtsinger-en-alto2-natural-ace15-100e-20260805) |
| VocalSet F3 Clean Single (Base) | ![LoRA][tool-type-lora] | [![DanielMarius][tool-author-danielmarius]](https://huggingface.co/DanielMarius/dms-vocalset-f3-clean-single-singer-ace15-base-200e-20260806) |
| VocalSet Lyrical Female (Turbo) | ![LoRA][tool-type-lora] | [![DanielMarius][tool-author-danielmarius]](https://huggingface.co/DanielMarius/dms-vocalset-clean-lyrical-female-ace15-100e-adafactor-20260806) |
| VocalSet F3 Clear (Turbo) | ![LoRA][tool-type-lora] | [![DanielMarius][tool-author-danielmarius]](https://huggingface.co/DanielMarius/dms-vocalset-f3-clear-ace15-50e-20260805-r4) |
| GTSinger Alto2 Natural 800e (Turbo) | ![LoRA][tool-type-lora] | [![DanielMarius][tool-author-danielmarius]](https://huggingface.co/DanielMarius/dms-gtsinger-en-alto2-natural-ace15-800e-20260805) |
| Trance / Eurodance | ![LoRA][tool-type-lora] | [![SpaceGhost][tool-author-spaceghost]](https://huggingface.co/SpaceGhost/ace-step-1.5-trance-eurodance-lora) |
| Ambient / Downtempo (XL SFT) | ![LoRA][tool-type-lora] | [![LouisAmas][tool-author-louisamas]](https://huggingface.co/LouisAmas/acestep-1.5-xl-sft-lora-ambient-downtempo) |
| 90s Trance (XL SFT) | ![LoRA][tool-type-lora] | [![LouisAmas][tool-author-louisamas]](https://huggingface.co/LouisAmas/acestep-1.5-xl-sft-lora-90s-trance) |
| Comfy LoRA Archive | ![LoRA][tool-type-lora] | [![annahahn][tool-author-annahahn]](https://huggingface.co/annahahn/ace-step-1.5-comfy-loras) |
| MIDI Singing Pilot (XL 25Hz) | ![LoRA][tool-type-lora] | [![laion][tool-author-laion]](https://huggingface.co/laion/ACE-Step-1.5-XL-25Hz-MIDI-Singing-LoRA-Pilot) |


<p align="center">· · · · · · · · · · · · · ·</p>

---

<details>
<summary><b>Table of Contents</b></summary>

* [Models](#models)
* [Language & Auxiliary Models](#auxiliary)
* [GGUF / Quants & Merges](#finetunes)
* [Tools & Apps](#tools)
* [Finetunes & LoRA](#lora-section)
  * [Merges](#merges)
  * [LoRA (Community)](#lora)

</details>

<a id="models"></a>

## ⣿ Models

| Ver | Regime | Variant | DiT | Download |
| :--- | :--- | :--- | :---: | :--- |
| **v1** | ![Base][badge-base] | — | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/ACE-Step-v1-3.5B) |
| | | | | |
| **1.5** | ![Base][badge-base] | — | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-base) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/diffusion_models/acestep_v1.5_base.safetensors) |
| **1.5** | ![SFT][badge-sft] | — | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-sft) |
| **1.5** | ![Canonical][badge-canonical] | — | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/Ace-Step1.5) |
| **1.5** | ![Turbo][badge-turbo] | ![Continuous][badge-turbo-continuous] | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-turbo-continuous) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/diffusion_models/acestep_v1.5_turbo.safetensors) |
| **1.5** | ![Turbo][badge-turbo] | ![Shift-1][badge-turbo-shift1] | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-turbo-shift1) |
| **1.5** | ![Turbo][badge-turbo] | ![Shift-3][badge-turbo-shift3] | ![3.5B][badge-3.5B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-turbo-shift3) |
| **1.5** | ![Merged][badge-merged] | turbo AIO | ![3.5B][badge-3.5B] | [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/checkpoints/ace_step_1.5_turbo_aio.safetensors) |
| | | | | |
| **1.5 XL** | ![Base][badge-base] | — | ![4B][badge-4B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-xl-base) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/diffusion_models/acestep_v1.5_xl_base_bf16.safetensors) |
| **1.5 XL** | ![SFT][badge-sft] | — | ![4B][badge-4B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-xl-sft) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/diffusion_models/acestep_v1.5_xl_sft_bf16.safetensors) |
| **1.5 XL** | ![Turbo][badge-turbo] | ![Shift-1][badge-turbo-shift1] | ![4B][badge-4B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-v15-xl-turbo) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/diffusion_models/acestep_v1.5_xl_turbo_bf16.safetensors) |


<p align="center">╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍</p>

<a id="auxiliary"></a>

## ⣿ Language & Auxiliary Models

| Ver | Model | Purpose | DiT | Download |
| :--- | :--- | :--- | :---: | :--- |
| **1.5** | `acestep-5Hz-lm-0.6B` | Language model (5 Hz) | ![0.6B][badge-0.6B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-5Hz-lm-0.6B) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/text_encoders/qwen_0.6b_ace15.safetensors) |
| **1.5** | `acestep-5Hz-lm-1.7B` | Language model (5 Hz) | — | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-5Hz-lm-1.7B) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/text_encoders/qwen_1.7b_ace15.safetensors) |
| **1.5** | `acestep-5Hz-lm-4B` | Language model (5 Hz) | ![4B][badge-4B] | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-5Hz-lm-4B) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/text_encoders/qwen_4b_ace15.safetensors) |
| **1.5** | `acestep-captioner` | Music captioner (training data labeling) | — | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/acestep-captioner) |
| **1.5** | `ace-step-v1.5-1d-vae-stable-audio-format` | 1D VAE (latent ↔ StableAudio tokens) | — | [![][gh-ACE-Step]](https://huggingface.co/ACE-Step/ace-step-v1.5-1d-vae-stable-audio-format) ┊ [![][gh-Comfy-Org]](https://huggingface.co/Comfy-Org/ace_step_1.5_ComfyUI_files/resolve/main/split_files/vae/ace_1.5_vae.safetensors) |
| **1.5** | `Ace-Step-1.5-ScragVAE` | Custom VAE (audio-to-audio, alt decoder) | — | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-ScragVAE) |
| **1.5** | `ACEStep-XL-Regrind-V1` | XL Turbo regrind: VAE decoder + DiT LoRA for Oobleck artifact suppression (CC BY-NC-SA 4.0) | ![4B][badge-4B] | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1) |
| **1.5** | `ace-step-v1.5-1d-vae-stable-audio-format` (rAVEUK) | 1D VAE (community mirror) | — | [![][gh-rAVEUK]](https://huggingface.co/rAVEUK/ace-step-v1.5-1d-vae-stable-audio-format) |

<details>
<summary>mdmachine — ACEStep XL Regrind V1 (VAE + DiT + LoRA)</summary>

#### [mdmachine ACEStep-XL-Regrind-V1](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1)

Fine-tuned VAE decoder and DiT LoRA targeting the Oobleck hum artifact series at the weight level. Base: ACE-Step XL Turbo. License: CC BY-NC-SA 4.0.

**VAE** (`vae/`)

| File | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| `acestep_1.5_vae_Regrind_V10b` | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V10b.safetensors) |
| `acestep_1.5_vae_Regrind_V10b` (GGUF) | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V10b-BF16.gguf) |
| `acestep_1.5_vae_Regrind_V10b_blend50` | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V10b_blend50.safetensors) |
| `acestep_1.5_vae_Regrind_V10b_blend50` (GGUF) | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V10b_blend50-BF16.gguf) |
| `acestep_1.5_vae_Regrind_V9b` (GGUF) | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V9b-BF16.gguf) |
| `acestep_1.5_vae_Regrind_V9b_blend50` (GGUF) | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V9b_blend50-BF16.gguf) |
| `acestep_1.5_vae_Regrind_V9b_blend50` | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V9b_blend50.safetensors) |
| `acestep_1.5_vae_Regrind_V7` | ![BF16][badge-BF16] | 337 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/vae/acestep_1.5_vae_Regrind_V7.safetensors) |

**DiT base model** (`dit/`)

| File | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| `acestep_xl_turbo_Regrind_V1` | ![BF16][badge-BF16] | 9.97 GB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/dit/acestep_xl_turbo_Regrind_V1.safetensors) |
| `acestep_1.5_xl_turbo_regrind_v1` | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/dit/acestep_1.5_xl_turbo_regrind_v1-Q4_K_M.gguf) |
| `acestep_1.5_xl_turbo_regrind_v1` | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/dit/acestep_1.5_xl_turbo_regrind_v1-Q6_K.gguf) |
| `acestep_1.5_xl_turbo_regrind_v1` | ![Q8_0][badge-Q8_0] | 5.18 GB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/dit/acestep_1.5_xl_turbo_regrind_v1-Q8_0.gguf) |

**LoRA** (`lora/`)

| File | Size | Download |
| :--- | :---: | :---: |
| `acestep_xl_turbo_lora_LayerRegrind_V7` (strength 0.25–0.50) | 393 MB | [![][gh-mdmachine]](https://huggingface.co/mdmachine/ACEStep-XL-Regrind-V1/resolve/main/lora/acestep_xl_turbo_lora_LayerRegrind_V7.safetensors) |

</details>

<p align="center">╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍</p>

<a id="finetunes"></a>

## ⣿ GGUF / Quants & Merges

### ▣ GGUF Quantized Models

Optimized for lower memory; load as transformer-only in ComfyUI.

<details>
  <summary>Serveurperso — ACE-Step 1.5 GGUF (full set)</summary>

#### ❖ [Serveurperso ACE-Step-1.5-GGUF](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF) — v1.5 (3.5B DiT)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| acestep-v15-base | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-base-BF16.gguf) |
| acestep-v15-base | ![Q4_K_M][badge-Q4_K_M] | 1.45 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-base-Q4_K_M.gguf) |
| acestep-v15-base | ![Q5_K_M][badge-Q5_K_M] | 1.70 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-base-Q5_K_M.gguf) |
| acestep-v15-base | ![Q6_K][badge-Q6_K] | 1.97 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-base-Q6_K.gguf) |
| acestep-v15-base | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-base-Q8_0.gguf) |
| acestep-v15-sft | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sft-BF16.gguf) |
| acestep-v15-sft | ![Q4_K_M][badge-Q4_K_M] | 1.45 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sft-Q4_K_M.gguf) |
| acestep-v15-sft | ![Q5_K_M][badge-Q5_K_M] | 1.70 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sft-Q5_K_M.gguf) |
| acestep-v15-sft | ![Q6_K][badge-Q6_K] | 1.97 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sft-Q6_K.gguf) |
| acestep-v15-sft | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sft-Q8_0.gguf) |
| acestep-v15-turbo | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-BF16.gguf) |
| acestep-v15-turbo | ![Q4_K_M][badge-Q4_K_M] | 1.45 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-Q4_K_M.gguf) |
| acestep-v15-turbo | ![Q5_K_M][badge-Q5_K_M] | 1.70 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-Q5_K_M.gguf) |
| acestep-v15-turbo | ![Q6_K][badge-Q6_K] | 1.97 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-Q6_K.gguf) |
| acestep-v15-turbo | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-Q8_0.gguf) |
| acestep-v15-turbo-continuous | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-continuous-BF16.gguf) |
| acestep-v15-turbo-continuous | ![Q4_K_M][badge-Q4_K_M] | 1.45 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-continuous-Q4_K_M.gguf) |
| acestep-v15-turbo-continuous | ![Q5_K_M][badge-Q5_K_M] | 1.70 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-continuous-Q5_K_M.gguf) |
| acestep-v15-turbo-continuous | ![Q6_K][badge-Q6_K] | 1.97 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-continuous-Q6_K.gguf) |
| acestep-v15-turbo-continuous | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-continuous-Q8_0.gguf) |
| acestep-v15-turbo-shift1 | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift1-BF16.gguf) |
| acestep-v15-turbo-shift1 | ![Q4_K_M][badge-Q4_K_M] | 1.45 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift1-Q4_K_M.gguf) |
| acestep-v15-turbo-shift1 | ![Q5_K_M][badge-Q5_K_M] | 1.70 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift1-Q5_K_M.gguf) |
| acestep-v15-turbo-shift1 | ![Q6_K][badge-Q6_K] | 1.97 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift1-Q6_K.gguf) |
| acestep-v15-turbo-shift1 | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift1-Q8_0.gguf) |
| acestep-v15-turbo-shift3 | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift3-BF16.gguf) |
| acestep-v15-turbo-shift3 | ![Q4_K_M][badge-Q4_K_M] | 1.45 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift3-Q4_K_M.gguf) |
| acestep-v15-turbo-shift3 | ![Q5_K_M][badge-Q5_K_M] | 1.70 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift3-Q5_K_M.gguf) |
| acestep-v15-turbo-shift3 | ![Q6_K][badge-Q6_K] | 1.97 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift3-Q6_K.gguf) |
| acestep-v15-turbo-shift3 | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-turbo-shift3-Q8_0.gguf) |
| acestep-v15-sftturbo50 | ![BF16][badge-BF16] | 4.79 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sftturbo50-BF16.gguf) |
| acestep-v15-sftturbo50 | ![Q8_0][badge-Q8_0] | 2.55 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-sftturbo50-Q8_0.gguf) |

#### ❖ [Serveurperso ACE-Step-1.5-GGUF](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF) — v1.5 XL (4B DiT)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| acestep-v15-xl-base | ![BF16][badge-BF16] | 9.98 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-base-BF16.gguf) |
| acestep-v15-xl-base | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-base-Q4_K_M.gguf) |
| acestep-v15-xl-base | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-base-Q5_K_M.gguf) |
| acestep-v15-xl-base | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-base-Q6_K.gguf) |
| acestep-v15-xl-base | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-base-Q8_0.gguf) |
| acestep-v15-xl-sft | ![BF16][badge-BF16] | 9.98 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sft-BF16.gguf) |
| acestep-v15-xl-sft | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sft-Q4_K_M.gguf) |
| acestep-v15-xl-sft | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sft-Q5_K_M.gguf) |
| acestep-v15-xl-sft | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sft-Q6_K.gguf) |
| acestep-v15-xl-sft | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sft-Q8_0.gguf) |
| acestep-v15-xl-turbo | ![BF16][badge-BF16] | 9.98 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-turbo-BF16.gguf) |
| acestep-v15-xl-turbo | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-turbo-Q4_K_M.gguf) |
| acestep-v15-xl-turbo | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-turbo-Q5_K_M.gguf) |
| acestep-v15-xl-turbo | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-turbo-Q6_K.gguf) |
| acestep-v15-xl-turbo | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-turbo-Q8_0.gguf) |
| acestep-v15-xl-sftturbo50 | ![BF16][badge-BF16] | 9.98 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sftturbo50-BF16.gguf) |
| acestep-v15-xl-sftturbo50 | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sftturbo50-Q4_K_M.gguf) |
| acestep-v15-xl-sftturbo50 | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sftturbo50-Q5_K_M.gguf) |
| acestep-v15-xl-sftturbo50 | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sftturbo50-Q6_K.gguf) |
| acestep-v15-xl-sftturbo50 | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-v15-xl-sftturbo50-Q8_0.gguf) |

#### ❖ [Serveurperso ACE-Step-1.5-GGUF](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF) — Language models / VAE

| Component | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| Qwen3-Embedding-0.6B | ![BF16][badge-BF16] | 1.20 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/Qwen3-Embedding-0.6B-BF16.gguf) |
| Qwen3-Embedding-0.6B | ![Q8_0][badge-Q8_0] | 0.78 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/Qwen3-Embedding-0.6B-Q8_0.gguf) |
| acestep-5Hz-lm-0.6B | ![BF16][badge-BF16] | 1.33 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-0.6B-BF16.gguf) |
| acestep-5Hz-lm-0.6B | ![Q8_0][badge-Q8_0] | 0.71 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-0.6B-Q8_0.gguf) |
| acestep-5Hz-lm-1.7B | ![BF16][badge-BF16] | 3.71 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-1.7B-BF16.gguf) |
| acestep-5Hz-lm-1.7B | ![Q8_0][badge-Q8_0] | 1.98 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-1.7B-Q8_0.gguf) |
| acestep-5Hz-lm-4B | ![BF16][badge-BF16] | 8.38 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-4B-BF16.gguf) |
| acestep-5Hz-lm-4B | ![Q5_K_M][badge-Q5_K_M] | 3.03 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-4B-Q5_K_M.gguf) |
| acestep-5Hz-lm-4B | ![Q6_K][badge-Q6_K] | 3.44 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-4B-Q6_K.gguf) |
| acestep-5Hz-lm-4B | ![Q8_0][badge-Q8_0] | 4.46 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/acestep-5Hz-lm-4B-Q8_0.gguf) |
| vae | ![BF16][badge-BF16] | 0.34 GB | [![][gh-Serveurperso]](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF/resolve/main/vae-BF16.gguf) |

</details>

<details>
  <summary>scragnog — ACE-Step 1.5 MXFP4 Quants</summary>

#### ❖ [scragnog Ace-Step-1.5-MXFP4-Quants](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| acestep-v15-base | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-base-MXFP4.gguf) |
| acestep-v15-sft | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-sft-MXFP4.gguf) |
| acestep-v15-sftturbo50 | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-sftturbo50-MXFP4.gguf) |
| acestep-v15-turbo | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-turbo-MXFP4.gguf) |
| acestep-v15-turbo-continuous | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-turbo-continuous-MXFP4.gguf) |
| acestep-v15-turbo-shift1 | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-turbo-shift1-MXFP4.gguf) |
| acestep-v15-turbo-shift3 | ![MXFP4][badge-nvfp4] | 1.28 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-turbo-shift3-MXFP4.gguf) |
| acestep-v15-xl-base | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-xl-base-MXFP4.gguf) |
| acestep-v15-xl-sft | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-xl-sft-MXFP4.gguf) |
| acestep-v15-xl-sftturbo50 | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-xl-sftturbo50-MXFP4.gguf) |
| acestep-v15-xl-turbo | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-xl-turbo-MXFP4.gguf) |
| acestep-v15-merge-base-turbo-xl-ta-0.5 | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-merge-base-turbo-xl-ta-0.5-MXFP4.gguf) |
| acestep-v15-merge-sft-turbo-xl-ta-0.3 | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.3-MXFP4.gguf) |
| acestep-v15-merge-sft-turbo-xl-ta-0.7 | ![MXFP4][badge-nvfp4] | 2.66 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/Ace-Step-1.5-MXFP4-Quants/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.7-MXFP4.gguf) |

</details>

<details>
  <summary>hrktxz — ACE-Step 1.5 int8 convrot (ComfyUI)</summary>

#### ❖ [hrktxz ACE_Step_1.5_ComfyUI_int8_convrot](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| acestep_v1.5_base | ![int8][badge-int8mixedtensorwise] | 2.40 GB | [![][gh-hrktxz]](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot/resolve/main/acestep_v1.5_base_int8_convrot.safetensors) |
| acestep_v1.5_turbo | ![int8][badge-int8mixedtensorwise] | 2.40 GB | [![][gh-hrktxz]](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot/resolve/main/acestep_v1.5_turbo_int8_convrot.safetensors) |
| acestep_v1.5_xl_base | ![int8][badge-int8mixedtensorwise] | 4.99 GB | [![][gh-hrktxz]](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot/resolve/main/acestep_v1.5_xl_base_int8_convrot.safetensors) |
| acestep_v1.5_xl_sft | ![int8][badge-int8mixedtensorwise] | 4.99 GB | [![][gh-hrktxz]](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot/resolve/main/acestep_v1.5_xl_sft_int8_convrot.safetensors) |
| acestep_v1.5_xl_sft_turbo | ![int8][badge-int8mixedtensorwise] | 4.99 GB | [![][gh-hrktxz]](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot/resolve/main/acestep_v1.5_xl_sft_turbo_int8_convrot.safetensors) |
| acestep_v1.5_xl_turbo | ![int8][badge-int8mixedtensorwise] | 4.99 GB | [![][gh-hrktxz]](https://huggingface.co/hrktxz/ACE_Step_1.5_ComfyUI_int8_convrot/resolve/main/acestep_v1.5_xl_turbo_int8_convrot.safetensors) |

</details>

<details>
  <summary>mingyi456 — ACE-Step 1.5 XL DF11 (ComfyUI)</summary>

#### ❖ [mingyi456 Ace-Step1.5-XL-DF11-ComfyUI](https://huggingface.co/mingyi456/Ace-Step1.5-XL-DF11-ComfyUI)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| acestep_v1.5_xl_base | ![BF16][badge-BF16] | 6.80 GB | [![][gh-mingyi456]](https://huggingface.co/mingyi456/Ace-Step1.5-XL-DF11-ComfyUI/resolve/main/acestep_v1.5_xl_base_bf16-DF11.safetensors) |
| acestep_v1.5_xl_sft | ![BF16][badge-BF16] | 6.80 GB | [![][gh-mingyi456]](https://huggingface.co/mingyi456/Ace-Step1.5-XL-DF11-ComfyUI/resolve/main/acestep_v1.5_xl_sft_bf16-DF11.safetensors) |
| acestep_v1.5_xl_turbo | ![BF16][badge-BF16] | 6.80 GB | [![][gh-mingyi456]](https://huggingface.co/mingyi456/Ace-Step1.5-XL-DF11-ComfyUI/resolve/main/acestep_v1.5_xl_turbo_bf16-DF11.safetensors) |

</details>

<p align="center">╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍</p>

<a id="tools"></a>

## ⣿ Tools & Apps

* [acestep.vst3](https://github.com/ace-step/acestep.vst3) — ACE-Step VST3 plugin for DAWs.
* [acestep.cpp](https://github.com/ServeurpersoCom/acestep.cpp) — C++ inference engine for ACE-Step.
* [ACE-Step Transcriber](https://huggingface.co/ACE-Step/acestep-transcriber) — audio transcription model (audio-text-to-text).

<p align="center">╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍</p>

<a id="lora-section"></a>

## ⣿ Finetunes & LoRA

<a id="merges"></a>

### ▣ Merges

#### ❖ [jeankassio acestep_v1.5_merge_sft_turbo_xl](https://huggingface.co/jeankassio/acestep_v1.5_merge_sft_turbo_xl)

| Model | Quant | Size | Download |
| :--- | :---: | :---: | :---: |
| merge sft+turbo+xl ta-0.5 | ![BF16][badge-BF16] | 19.95 GB | [![][gh-jeankassio]](https://huggingface.co/jeankassio/acestep_v1.5_merge_sft_turbo_xl/resolve/main/acestep_v1.5_merge_sft_turbo_xl_ta_0.5.safetensors) |

#### ❖ [scragnog ace-step-1.5-gguf-merge-models](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models)

| Merge | Variant | Quant | Size | Download |
| :--- | :--- | :---: | :---: | :---: |
| Base SFT | XL ta 0.5 | ![BF16][badge-BF16] | 9.98 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-sft-xl-ta-0.5-BF16.gguf) |
| Base SFT | XL ta 0.5 | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-sft-xl-ta-0.5-Q4_K_M.gguf) |
| Base SFT | XL ta 0.5 | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-sft-xl-ta-0.5-Q5_K_M.gguf) |
| Base SFT | XL ta 0.5 | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-sft-xl-ta-0.5-Q6_K.gguf) |
| Base SFT | XL ta 0.5 | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-sft-xl-ta-0.5-Q8_0.gguf) |
| Base Turbo | XL ta 0.5 | ![BF16][badge-BF16] | 9.98 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-turbo-xl-ta-0.5-BF16.gguf) |
| Base Turbo | XL ta 0.5 | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-turbo-xl-ta-0.5-Q4_K_M.gguf) |
| Base Turbo | XL ta 0.5 | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-turbo-xl-ta-0.5-Q5_K_M.gguf) |
| Base Turbo | XL ta 0.5 | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-turbo-xl-ta-0.5-Q6_K.gguf) |
| Base Turbo | XL ta 0.5 | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-base-turbo-xl-ta-0.5-Q8_0.gguf) |
| SFT Turbo | XL ta 0.3 | ![BF16][badge-BF16] | 9.98 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.3-BF16.gguf) |
| SFT Turbo | XL ta 0.3 | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.3-Q4_K_M.gguf) |
| SFT Turbo | XL ta 0.3 | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.3-Q5_K_M.gguf) |
| SFT Turbo | XL ta 0.3 | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.3-Q6_K.gguf) |
| SFT Turbo | XL ta 0.3 | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.3-Q8_0.gguf) |
| SFT Turbo | XL ta 0.7 | ![BF16][badge-BF16] | 9.98 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.7-BF16.gguf) |
| SFT Turbo | XL ta 0.7 | ![Q4_K_M][badge-Q4_K_M] | 2.99 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.7-Q4_K_M.gguf) |
| SFT Turbo | XL ta 0.7 | ![Q5_K_M][badge-Q5_K_M] | 3.53 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.7-Q5_K_M.gguf) |
| SFT Turbo | XL ta 0.7 | ![Q6_K][badge-Q6_K] | 4.10 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.7-Q6_K.gguf) |
| SFT Turbo | XL ta 0.7 | ![Q8_0][badge-Q8_0] | 5.31 GB | [![][gh-scragnog]](https://huggingface.co/scragnog/ace-step-1.5-gguf-merge-models/resolve/main/acestep-v15-merge-sft-turbo-xl-ta-0.7-Q8_0.gguf) |

<p align="center">╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍</p>

<a id="lora"></a>

### ▣ LoRA (Community)

#### ❖ HuggingFace

| Name | Desc | Link |
| :--- | :--- | :--- |
| `aworldofhate_adarkerworld` | Darker / aggressive aesthetic style (ACE-Step 1.5) | [![][gh-DeadSoulInside]](https://huggingface.co/DeadSoulInside/aworldofhate_adarkerworld) |
| `ACE-Step-v1-chinese-rap-LoRA` | Chinese rap style (ACE-Step v1) | [![][gh-Tuananh20015]](https://huggingface.co/Tuananh20015/ACE-Step-v1-chinese-rap-LoRA) |
| `ACE-Step Audio Steering Suite` | Audio steering / control suite (collection) | [![][gh-lukasz]](https://huggingface.co/collections/lukasz-staniszewski/ace-step-audio-steering-suite) |
| `Ace-Step-1.5-XL-Concept-Sliders` | Concept sliders for XL (style/strength control) | [![][gh-Xanthius]](https://huggingface.co/Xanthius/Ace-Step-1.5-XL-Concept-Sliders) |
| `ACE-Step-xl-base-pop-electro-lora` | Pop / electro (XL Base) | [![][gh-Nekochu]](https://huggingface.co/Nekochu/ACE-Step-xl-base-pop-electro-lora) |
| `russian-pop-lora` | Russian pop | [![][gh-kemendev]](https://huggingface.co/kemendev/russian-pop-lora) |
| `ACE-Step-v1.5-Kawaii_Future_Bass-LoRA` | Kawaii future bass | [![][gh-NoyzeAI]](https://huggingface.co/NoyzeAI/ACE-Step-v1.5-Kawaii_Future_Bass-LoRA) |
| `ACE-Step-v1.5-raspy-vocal-and-instrumental-5-LoRAs` | Raspy vocal + instrumental set (5 LoRAs) | [![][gh-DisturbingTheField]](https://huggingface.co/DisturbingTheField/ACE-Step-v1.5-raspy-vocal-and-instrumental-5-LoRAs) |
| `ACE-Step-v1.5-ambient_dream1-LoRA` | Ambient dream | [![][gh-DisturbingTheField]](https://huggingface.co/DisturbingTheField/ACE-Step-v1.5-ambient_dream1-LoRA) |
| `davesnow1/Loras` | Mixed LoRA collection (folder) | [![][gh-davesnow1]](https://huggingface.co/davesnow1/Loras/tree/main) |
| `ACE-Step-1.5-Naija-Legacy-Rhythms-LoRA-v1` | Nigerian legacy rhythms | [![][gh-David-A-Amoo]](https://huggingface.co/David-A-Amoo/ACE-Step-1.5-Naija-Legacy-Rhythms-LoRA-v1) |
| `ACE-Step-v1.5-acoustic-guitar-and-a-merge-LoRA` | Acoustic guitar + merge | [![][gh-DisturbingTheField]](https://huggingface.co/DisturbingTheField/ACE-Step-v1.5-acoustic-guitar-and-a-merge-LoRA) |
| `Acestep1.5-qinglong-lokr` | Qinglong LoKR (Chinese dragon style) | [![][gh-bdsqlsz]](https://huggingface.co/bdsqlsz/Acestep1.5-qinglong-lokr) |
| `ACE-STEP-1.5v-rain-techno-lora` | Rain techno | [![][gh-tarn59]](https://huggingface.co/tarn59/ACE-STEP-1.5v-rain-techno-lora) |
| `Afrobeat_Urban_v1_ACESTEP_V1.5SFT` | Afrobeat / urban (v1.5 SFT) | [![][gh-walkis]](https://huggingface.co/walkis/Afrobeat_Urban_v1_ACESTEP_V1.5SFT) |
| `acestep-lora-cryda` | Cryda style | [![][gh-duckdbot]](https://huggingface.co/duckdbot/acestep-lora-cryda) |
| `RagaLoRA-indian-music-ace-step` | Indian raga music | [![][gh-veeceey]](https://huggingface.co/veeceey/RagaLoRA-indian-music-ace-step) |
| `russianrap-v3-lora` | Russian rap (v3) | [![][gh-ruslanmusinrusmus]](https://huggingface.co/ruslanmusinrusmus/russianrap-v3-lora) |
| `ACE-Step1.5-Zulu-Finteuned` | Zulu music finetune | [![][gh-Gyimah3]](https://huggingface.co/Gyimah3/ACE-Step1.5-Zulu-Finteuned) |
| `AceStep_Refine_Redmond` | Refine / polish | [![][gh-artificialguybr]](https://huggingface.co/artificialguybr/AceStep_Refine_Redmond) |
| `macan-lora-v6-acestep-v15` | Macan style (v6) | [![][gh-ruslanmusinrusmus]](https://huggingface.co/ruslanmusinrusmus/macan-lora-v6-acestep-v15) |
| `acestep-cinematic-soundtrack` | Cinematic soundtrack | [![][gh-Notid]](https://huggingface.co/Notid/acestep-cinematic-soundtrack) |
| `acestep-lofi-lora` | Lo-fi | [![][gh-pedroapfilho]](https://huggingface.co/pedroapfilho/acestep-lofi-lora) |
| `smoki-lofi-acestep1.5` | Lo-fi | [![][gh-smoki9999]](https://huggingface.co/smoki9999/smoki-lofi-acestep1.5) |
| `super_eurobeats_ACE_STEP-1.5-lora` | Eurobeat (Initial D style) | [![][gh-tarn59]](https://huggingface.co/tarn59/super_eurobeats_ACE_STEP-1.5-lora) |
| `Totally-Generic-LoFi-Hip-Hop-LoKr` | Lo-fi hip-hop; analog sound, trigger: Portishead | [![][gh-Urabewe]](https://huggingface.co/Urabewe/Totally-Generic-LoFi-Hip-Hop-LoKr) |
| `daft-punk-adapter` | Daft Punk style (multi-epoch checkpoints available) | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/daft-punk/daft-punk-adapter.safetensors) |
| `french-rap-iam` | French rap (IAM group) | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/french-rap-iam/french-rap-iam.safetensors) |
| `hip-hop-anti-bleed-turbo` | Hip-hop anti-bleed (Turbo) | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/hip-hop-anti-bleed-turbo/hip-hop-anti-bleed-turbo.safetensors) |
| `m3l0dysh33p-epoch500` | MelodySheep style (WIP, epoch 500) | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/m3l0dysh33p/m3l0dysh33p-epoch500.safetensors) |
| `monstercat-edm-adapter` | Monstercat-style EDM; trigger: `mstrct` | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/monstercat-edm/monstercat-edm-adapter.safetensors) |
| `nevermind` | Nirvana Nevermind album; trigger: `nevermind` | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/nevermind/nevermind.safetensors) |
| `prodigy` | The Prodigy style | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/prodigy/prodigy.safetensors) |
| `progressive-techno-ag-xl-turbo-best` | Progressive techno; trigger: `JVS` | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/progressive-techno/progressive-techno-ag-xl-turbo-best.safetensors) |
| `riddim-dnb-underground` | Riddim / DnB / Underground | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/riddim-dnb-underground/riddim-dnb-underground.safetensors) |
| `snail-house` | Snail's House style (chiptune / 8-bit / electronic) | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/snail-house/snail-house.safetensors) |
| `synth-funk-new-jack-swing` | Synth-funk pop / New Jack Swing (Turbo) | [![][gh-Wildminder]](https://huggingface.co/Wildminder/ace-step-loras/resolve/main/synth-funk-new-jack-swing/synth-funk-new-jack-swing.pt) |

<p align="center">╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍ ╍</p>

#### ❖ Civitai

Part of [ACEStep LoRAs](https://civitai.com/models/2416425/acestep-loras) — genre DoRA set for ACE-Step 1.5 Base (prompt-driven, no trigger token).

| Name | Desc | Link |
| :--- | :--- | :--- |
| `DEATHSTEP` | Experimental deathstep (ComfyUI-FL-AceStep training) | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2716799) |
| `FUNK_A2B` | Funk | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2981735) |
| `AMBIENT_A` | Ambient | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2981749) |
| `DEEPHOUSE_A` | Deep house | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2981752) |
| `PHONK_A` | Phonk | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2982033) |
| `DEATHCORE_C` | Deathcore | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2998842) |
| `ALTPOP_A` | Alt-pop | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2999417) |
| `BLUES_A` | Blues | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=2999441) |
| `ALTERNATIVEMETAL_A` | Alternative metal | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002467) |
| `ALTERNATIVEROCK_B` | Alternative rock | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002472) |
| `AMBIENT_B` | Ambient | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002473) |
| `AMERICANA_A` | Americana | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002475) |
| `ARTPOP_A` | Art pop | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002476) |
| `BREAKBEAT_A` | Breakbeat | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002479) |
| `BREAKCORE_A` | Breakcore | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002480) |
| `CHILLWAVE_A` | Chillwave | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002482) |
| `CHILL_A` | Chill | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002484) |
| `CHIPTUNE_A` | Chiptune | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002485) |
| `CINEMATICPOP_A` | Cinematic pop | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002487) |
| `CLASSICAL_A` | Classical | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002490) |
| `COMEDY_A` | Comedy | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002491) |
| `COUNTRY_A` | Country | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3002493) |
| `FUNK_A` | Funk | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3004478) |
| `ACOUSTIC_A` | Acoustic | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3024410) |
| `ALTERNATIVEROCK_A` | Alternative rock | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3024450) |
| `ALTERNATIVE_A` | Alternative | [![][civitai]](https://civitai.com/models/2416425/acestep-loras?modelVersionId=3024451) |
| `Deep House Vocal` | Deep house vocal (ACE-Step 1.5 XL Base V2) | [![][civitai]](https://civitai.com/models/2648802/deep-house-vocal-acestep-v15-xl-base-v2?modelVersionId=2974219) |
| `Minimal Techno Overdrive` | Minimal techno (ACE-Step 1.5 XL Base) | [![][civitai]](https://civitai.com/models/2642635/minimal-techno-overdrive-lora-ace-step-v15-xl-base?modelVersionId=2967308) |
| `AceStep TranceDance` | Trance dance | [![][civitai]](https://civitai.com/models/2637950/acesteptrancedancev1?modelVersionId=2961844) |
| `Dark Techno Sub-Bass Rumble` | Dark techno sub-bass (ACE-Step 1.5 XL) | [![][civitai]](https://civitai.com/models/2631092/dark-techno-sub-bass-rumble-ace-step-15-xl?modelVersionId=2954080) |
| `ACE-Step 1.5 Psytrance` | Psytrance (v2.0) | [![][civitai]](https://civitai.com/models/2624128/ace-step-15-psytrance-lora-ver-20?modelVersionId=2946188) |
| `AceStep 8-bit` | 8-bit chiptune | [![][civitai]](https://civitai.com/models/2611058/acestep8bitv1?modelVersionId=2931802) |
| `1951-1964` | Vintage 1951-1964 (ACE-Step 1.5 Base) | [![][civitai]](https://civitai.com/models/2585761/1951-1964-ace-step-15-base-lora?modelVersionId=2931399) |
| `ACE-STEP 80's Citypop` | 80s citypop | [![][civitai]](https://civitai.com/models/1646967/ace-step-80s-citypop-lora?modelVersionId=1864132) |
| `Super Eurobeats (ACEStep 1.5 XL)` | 90s Eurobeat, Initial D style (XL Base) | [![][civitai]](https://civitai.com/models/2702491/super-eurobeats-acestep-15-xl?modelVersionId=3034855) |

<!-- NOTE: badge reference defs below are hand-maintained and MUST stay in sync
     with config/format.yaml (license_badges / link_badges). If those config
     keys change, adjust the defs here, or run scripts/build_readme.py which
     builds the README badge block from config. -->
<!-- MARKDOWN LINKS & IMAGES -->
[gh-ACE-Step]: https://img.shields.io/badge/ACE--Step-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-scragnog]: https://img.shields.io/badge/scragnog-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-mdmachine]: https://img.shields.io/badge/mdmachine-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-rAVEUK]: https://img.shields.io/badge/rAVEUK-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-hrktxz]: https://img.shields.io/badge/hrktxz-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Serveurperso]: https://img.shields.io/badge/Serveurperso-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-mingyi456]: https://img.shields.io/badge/mingyi456-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-jeankassio]: https://img.shields.io/badge/jeankassio-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Comfy-Org]: https://img.shields.io/badge/Comfy--Org-lightgrey?style=flat-square&logo=huggingface&logoColor=white

[badge-0.6B]: https://img.shields.io/badge/0.6B-0077cc?style=flat-square
[badge-3.5B]: https://img.shields.io/badge/3.5B-0077cc?style=flat-square
[badge-4B]: https://img.shields.io/badge/4B-e05d44?style=flat-square

[badge-base]: https://img.shields.io/badge/Base-0077cc?style=flat-square
[badge-sft]: https://img.shields.io/badge/SFT-28a745?style=flat-square
[badge-canonical]: https://img.shields.io/badge/Canonical-dfb317?style=flat-square
[badge-turbo]: https://img.shields.io/badge/Turbo-e05d44?style=flat-square
[badge-turbo-continuous]: https://img.shields.io/badge/Continuous-e05d44?style=flat-square
[badge-turbo-shift1]: https://img.shields.io/badge/Shift--1-17a2b8?style=flat-square
[badge-turbo-shift3]: https://img.shields.io/badge/Shift--3-97c00f?style=flat-square
[badge-merged]: https://img.shields.io/badge/Merged-6f42c1?style=flat-square

[badge-BF16]: https://img.shields.io/badge/BF16-0077cc?style=flat-square
[badge-Q4_K_M]: https://img.shields.io/badge/Q4__K__M-dfb317?style=flat-square
[badge-Q5_K_M]: https://img.shields.io/badge/Q5__K__M-97c00f?style=flat-square
[badge-Q6_K]: https://img.shields.io/badge/Q6__K-0077cc?style=flat-square
[badge-Q8_0]: https://img.shields.io/badge/Q8__0-28a745?style=flat-square
[badge-nvfp4]: https://img.shields.io/badge/MXFP4-6f42c1?style=flat-square
[badge-int8mixedtensorwise]: https://img.shields.io/badge/int8-17a2b8?style=flat-square

[gh-DeadSoulInside]: https://img.shields.io/badge/DeadSoulInside-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Tuananh20015]: https://img.shields.io/badge/Tuananh20015-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-lukasz]: https://img.shields.io/badge/lukasz--staniszewski-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Xanthius]: https://img.shields.io/badge/Xanthius-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Nekochu]: https://img.shields.io/badge/Nekochu-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-kemendev]: https://img.shields.io/badge/kemendev-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-NoyzeAI]: https://img.shields.io/badge/NoyzeAI-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-DisturbingTheField]: https://img.shields.io/badge/DisturbingTheField-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-davesnow1]: https://img.shields.io/badge/davesnow1-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-David-A-Amoo]: https://img.shields.io/badge/David--A--Amoo-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-bdsqlsz]: https://img.shields.io/badge/bdsqlsz-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-tarn59]: https://img.shields.io/badge/tarn59-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-walkis]: https://img.shields.io/badge/walkis-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-duckdbot]: https://img.shields.io/badge/duckdbot-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-veeceey]: https://img.shields.io/badge/veeceey-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-ruslanmusinrusmus]: https://img.shields.io/badge/ruslanmusinrusmus-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Gyimah3]: https://img.shields.io/badge/Gyimah3-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-artificialguybr]: https://img.shields.io/badge/artificialguybr-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Notid]: https://img.shields.io/badge/Notid-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-pedroapfilho]: https://img.shields.io/badge/pedroapfilho-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-smoki9999]: https://img.shields.io/badge/smoki9999-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Urabewe]: https://img.shields.io/badge/Urabewe-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[gh-Wildminder]: https://img.shields.io/badge/Wildminder-lightgrey?style=flat-square&logo=huggingface&logoColor=white
[civitai]: https://img.shields.io/badge/Civitai-ea2d6f?style=flat-square
</details>
<!-- /MODEL:ace-step-15.md -->
<!-- MODEL:heartmula.md -->
<details id="heartmula">
<summary>HeartMuLa</summary>

### HeartMuLa

**Description:** A family of open-source music foundation models from HeartMuLa, comprising HeartMuLa (a 3B-param lyrics+tags music language model with multilingual support covering Chinese, English, Japanese, Korean, and Spanish), HeartCodec (a 12.5 Hz music codec for high-fidelity reconstruction), HeartTranscriptor (a Whisper-tuned ASR model for lyrics transcription), and HeartCLAP (audio-text alignment for music description and cross-modal retrieval). The current recommended pre-trained checkpoint is `HeartMuLa-oss-3B-happy-new-year` (Feb 13, 2026), tuned for lyrics controllability; an RL-refined variant `HeartMuLa-RL-oss-3B-20260123` is also published for tighter style/tag control. Reference-audio conditioning, fine-grained control, and a 7B variant are listed as TODO.

**Release Date:** February 13, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | 3B (HeartMuLa LM) + HeartCodec decoder |
| **Music Gen** | ✅ |
| **Input Modalities** | text (lyrics + comma-separated style tags) |
| **Streaming** | ❌ |
| **Languages** | Chinese, English, Japanese, Korean, Spanish |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Duration** | up to 4 min (default `max_audio_length_ms=240000`) |
| **Architectures** | language model (LM) + codec decoder |
| **Text To Music** | ✅ |
| **Lyrics Support** | ✅ |
| **Family Components** | HeartMuLa (LM), HeartCodec (12.5 Hz), HeartTranscriptor (ASR), HeartCLAP (audio-text) |
| **Recommended Checkpoint** | HeartMuLa-oss-3B-happy-new-year |
| **Rl Variant** | HeartMuLa-RL-oss-3B-20260123 (tighter style/tag control) |

**Features:** A single open-source stack for end-to-end music generation: a 3B multilingual lyrics+tags LM that autoregressively emits HeartCodec's 12.5 Hz tokens, paired with a high-fidelity codec decoder — released alongside the rest of the pipeline (HeartTranscriptor for lyrics ASR, HeartCLAP for audio-text alignment) and a benchmark (HeartBeats). Apache 2.0 across repo and all model weights.

**Links:**
[![GitHub][link-github]](https://github.com/HeartMuLa/heartlib)
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa)
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa/HeartMuLa-oss-3B-happy-new-year)
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa/HeartMuLa-oss-3B)
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa/HeartMuLa-RL-oss-3B-20260123)
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa/HeartCodec-oss-20260123)
[![HuggingFace][link-huggingface]](https://huggingface.co/HeartMuLa/HeartTranscriptor-oss)
[![Demo][link-demo]](https://huggingface.co/spaces/HeartMuLa/heartmula)
[![Website][link-website]](https://heartmula.github.io/)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2601.10547)


**Additional Tools:**

| Tool | Type | Author |
|------|------|--------|
| heartlib | ![Toolkit][tool-type-toolkit] | [![HeartMuLa][tool-author-heartmula]](https://github.com/HeartMuLa/heartlib) |
| HeartMuLa ComfyUI | ![ComfyUI node][tool-type-comfyui-node] | [![benjiyaya][tool-author-benjiyaya]](https://github.com/benjiyaya/HeartMuLa_ComfyUI) |
| HeartCodec Encoder | ![Encoder][tool-type-encoder] | [![HeartMuLa][tool-author-heartmula]](https://huggingface.co/HeartMuLa/HeartCodec-oss-encoder) |


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:heartmula.md -->
<!-- MODEL:vibe-svc2.md -->
<details id="vibe-svc2">
<summary>VibE-SVC2</summary>

### VibE-SVC2

**Description:** VibE-SVC2 is a singing voice conversion framework from Korea University that changes *how* a sung line is performed while preserving its lyrics and melody. It offers two independently controlled style families: pitch styles (straight versus vibrato) and timbre styles (straight, belt, breathy and vocal fry). Building on VibE-SVC at Interspeech 2025, it adds an energy style converter that removes residual target-style information from the energy contour, and a zero-shot pitch-style converter called ZSP that mimics the style of a reference audio clip instead of a fixed style ID. Vibrato rate becomes an independent inference-time control, separate from the vibrato-extent scaling already available in VibE-SVC, and a Subharmonic Correction algorithm repairs F0 contours so vocal-fry samples can be converted into other timbres. The pipeline uses HuBERT-soft content features, RMVPE F0 extraction, a diffusion decoder and BigVGAN v2 at 24 kHz; pretrained pitch and timbre models are trained on VocalSet and the zero-shot converters on GTSinger English. The official implementation is MIT-licensed; reference checkpoints are hosted on a gated Hugging Face repository and also on Google Drive. This is a different project from the video-to-music model named VIBE.

**Release Date:** 2026

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Singing Generation** | ✅ |
| **Voice Conversion** | ✅ |
| **Input Modalities** | singing audio, target style ID or reference audio |
| **Streaming** | ❌ |
| **Languages** | English |
| **License** | ![MIT][license-mit] |
| **Architecture** | HuBERT-soft + RMVPE F0 + diffusion SVC decoder + BigVGAN v2 |
| **Pitch Styles** | straight, vibrato |
| **Timbre Styles** | straight, belt, breathy, vocal fry |
| **Zero Shot Style** | yes (ZSP pitch-style converter) |
| **Vibrato Control** | independent rate and extent scaling |
| **Sample Rate** | 24 kHz |
| **Training Data** | VocalSet, GTSinger English subset |
| **Paper** | IEEE TASLP 2026, under review at time of release |

**Features:** Fine-grained, independent control of pitch style and timbre style in singing voice conversion: an energy style converter and zero-shot ZSP converter improve style transfer, vibrato rate can be scaled separately from extent at inference time, and Subharmonic Correction makes vocal-fry sources convertible — combining these into a single framework that outperforms prior methods on objective and subjective evaluations.

**Links:**
[![GitHub][link-github]](https://github.com/castlechoi/VibE-SVC2)
[![Demo][link-demo]](https://castlechoi.github.io/VibE-SVC2-demo/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:vibe-svc2.md -->
<!-- MODEL:zen-musician.md -->
<details id="zen-musician">
<summary>Zen Musician</summary>

### Zen Musician

**Description:** A 7B-param LLaMA-based lyrics-to-song model repackaged by Zen (Hanzo AI / Zoo Labs Foundation) from M-A-P's YuE stage-1 model. It generates the lyric+prompt-conditioned token stream that the YuE pipeline feeds into a stage-2 audio decoder. Designed for in-process use via HuggingFace Transformers (`transformers.AutoModelForCausalLM`) rather than a diffusion/Gradio UI, so it drops cleanly into scripts and notebooks. Full song generation also requires the YuE stage-2 model ([m-a-p/YuE-s2-1B-general](https://huggingface.co/m-a-p/YuE-s2-1B-general)).

**Release Date:** November 13, 2025

| Feature | Value |
|---------|-------|
| **Parameters** | 6.2B BF16 (7B-class LLaMA) |
| **Music Gen** | ✅ |
| **Input Modalities** | text (lyrics + style prompt) |
| **Streaming** | ❌ |
| **Languages** | English |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Architecture** | LlamaForCausalLM |
| **Base Model** | m-a-p/YuE-s1-7B-anneal-en-cot |
| **Library** | transformers (AutoModelForCausalLM + AutoTokenizer) |
| **Pipeline Tag** | text-to-audio |
| **Stage** | 1 of 2 (lyrics → latent tokens; full song requires YuE stage-2 decoder) |
| **Text To Music** | ✅ |
| **Lyrics Support** | ✅ |

**Features:** A consumer-friendly, Transformers-native repackage of the open YuE lyrics-to-song pipeline: the stage-1 model that translates lyrics and a style prompt into the token stream consumed by YuE's stage-2 audio decoder. Released under Apache 2.0 with full attribution to the original M-A-P YuE authors, designed to drop into any `transformers.AutoModelForCausalLM` workflow.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/zenlm/zen-musician)
[![HuggingFace][link-huggingface]](https://huggingface.co/m-a-p/YuE-s1-7B-anneal-en-cot)
[![HuggingFace][link-huggingface]](https://huggingface.co/m-a-p/YuE-s2-1B-general)
[![GitHub][link-github]](https://github.com/multimodal-art-projection/YuE)
[![Website][link-website]](https://hanzo.ai)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:zen-musician.md -->
<!-- MODEL:uni-moe-audio.md -->
<details id="uni-moe-audio">
<summary>Uni-MoE (Audio)</summary>

### Uni-MoE (Audio)

**Description:** MoE-based omnimodal model with voice cloning, TTS, T2M (text-to-music), and V2M (video-to-music).

**Release Date:** October 16, 2025

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Voice Cloning** | ✅ |
| **Input Modalities** | text, video |
| **Streaming** | ❌ |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Tts** | ✅ |
| **Text To Music** | ✅ |
| **Video To Music** | ✅ |
| **Dynamic Routing** | ✅ |

**Features:** Mixture-of-experts omnimodal architecture with dynamic routing across voice cloning, TTS, text-to-music, and video-to-music — a single model that dispatches on input modality.

**Links:**
[![GitHub][link-github]](https://github.com/HITsz-TMG/Uni-MoE)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2510.13344)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:uni-moe-audio.md -->
<!-- MODEL:magenta-realtime.md -->
<details id="magenta-realtime">
<summary>Magenta Realtime</summary>

### Magenta Realtime

**Description:** Open music generation model from Google DeepMind enabling continuous generation of musical audio steered by text prompts or audio examples.

**Release Date:** August 2025

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Input Modalities** | text, reference audio |
| **Streaming** | ✅ |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Text To Music** | ✅ |
| **Audio To Music** | ✅ |
| **Reference Audio** | ✅ |
| **Continuous Generation** | ✅ |
| **Real Time** | ✅ |
| **Context** | 10 seconds |
| **Training Data** | ~190k hours |

**Features:** Continuous streaming music generation with style-prompt latency around 2 seconds — built on the Magenta line from Google DeepMind and trained on roughly 190k hours of audio.

**Links:**
[![GitHub][link-github]](https://github.com/magenta/magenta-realtime)
[![HuggingFace][link-huggingface]](https://huggingface.co/google/magenta-realtime)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2508.04651)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:magenta-realtime.md -->
<!-- MODEL:foundation-1.md -->
<details id="foundation-1">
<summary>Foundation-1</summary>

### Foundation-1

**Description:** Structured text-to-sample generation model for music production workflows. Generates tempo-synced, key-aware, bar-aware sample generation with support for instrument identity, timbre control, and FX processing.

**Release Date:** 2025

| Feature | Value |
|---------|-------|
| **Type** | Text-to-Sample (Music) |
| **Base Model** | stabilityai/stable-audio-open-1.0 |
| **Music Gen** | ✅ |
| **Input Modalities** | text |
| **Streaming** | ❌ |
| **License** | ![Stability AI][license-stability-ai] |
| **Instrument Control** | ✅ |
| **Timbre Descriptors** | ✅ |
| **Fx Tags** | ✅ |
| **Musical Notation** | ✅ |
| **Text To Music** | ✅ |
| **Vram** | ~8GB |

**Features:** Production-grade structured sample generation with tempo/key/bar awareness plus fine-grained instrument-identity, timbre, and FX descriptors — built on top of Stable Audio Open.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/RoyalCities/Foundation-1)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:foundation-1.md -->
<!-- MODEL:levo-2.md -->
<details id="levo-2">
<summary>LeVo 2 (SongGeneration 2)</summary>

### LeVo 2 (SongGeneration 2)

**Description:** Open-source foundation model for commercial-grade music generation by Tencent AI Lab. It outperforms open-source baselines and rivals commercial systems in Overall Quality, Melody, Arrangement, Sound Quality, and Structure.

**Release Date:** 2025

| Feature | Value |
|---------|-------|
| **Architecture** | Hybrid LLM-Diffusion |
| **Music Gen** | ✅ |
| **Input Modalities** | text (lyrics, multilingual), audio prompt |
| **Streaming** | ❌ |
| **Languages** | Zh, En |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Lyrics Support** | ✅ |
| **Multilingual** | ✅ |
| **Text Audio Prompts** | ✅ |
| **Text To Music** | ✅ |
| **Vram** | 12GB-22GB |

**Features:** Hybrid LLM-Diffusion approach that combines autoregressive language modeling with diffusion-based audio synthesis, enabling commercial-grade full-song generation with both Chinese and English lyrics.

**Links:**
[![GitHub][link-github]](https://github.com/tencent-ailab/songgeneration)
[![HuggingFace][link-huggingface]](https://huggingface.co/tencent/SongGeneration)
[![Demo][link-demo]](https://huggingface.co/spaces/tencent/SongGeneration)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:levo-2.md -->
<!-- MODEL:music-flamingo.md -->
<details id="music-flamingo">
<summary>Music Flamingo</summary>

### Music Flamingo

**Description:** Large audio-language model designed to advance music (including song) understanding. Achieves SOTA on 10+ music benchmarks.

**Release Date:** 2025

| Feature | Value |
|---------|-------|
| **Music Gen** | ❌ |
| **Music Understanding** | ✅ |
| **Input Modalities** | audio |
| **Streaming** | ❌ |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Rich Captions** | ✅ |
| **Music Qa** | ✅ |
| **Reasoning** | ✅ |
| **Long Form** | ✅ |

**Features:** Flamingo-style few-shot audio-language architecture adapted for music — chain-of-thought reasoning over rich captions, long-form audio QA, and SOTA on 10+ music-understanding benchmarks.

**Links:**
[![Website][link-website]](https://musicflamingo.github.io/)
[![HuggingFace][link-huggingface]](https://huggingface.co/google/music-flamingo)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:music-flamingo.md -->
<!-- MODEL:soulx-singer-music.md -->
<details id="soulx-singer-music">
<summary>SoulX-Singer</summary>

### SoulX-Singer

**Description:** Mandarin / English / Cantonese singing voice synthesis model with explicit melody control via F0 and MIDI conditioning.

**Release Date:** 2025

| Feature | Value |
|---------|-------|
| **Music Gen** | ✅ |
| **Singing Generation** | ✅ |
| **Input Modalities** | text (lyrics), melody (F0/MIDI) |
| **Streaming** | ❌ |
| **Languages** | Mandarin, English, Cantonese |
| **Voice Cloning** | ✅ |
| **License** | ![Apache 2.0][license-apache-2.0] |
| **Melody Control** | ✅ |

**Features:** Multilingual singing voice synthesis (Mandarin / English / Cantonese) with explicit F0 and MIDI melody conditioning, paired with zero-shot voice cloning for singer identity.



<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:soulx-singer-music.md -->

<p align="center">≋≋≋≋≋≋≋≋≋≋≋≋≋≋</p>

## ░ Audio-Language Models (Audio Understanding)

Audio-language models (ALMs) — large audio-language and audio-reasoning specialists that do not generate audio. They caption audio, answer audio questions, transcribe speech, and reason over short or long audio inputs. Examples include NVIDIA's Audio Flamingo series, Qwen2-Audio, Xiaomi's MiDashengLM, Mellow, and music-specialised ALMs like TinyMU.

### Quick Comparison

| Model | Use Case | Input | Audio Length | Base Model | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [LvW-DeCrackle](#lvw-decrackle) | vinyl and tape restoration | stereo audio | streaming | custom | ![Apache 2.0][license-apache-2.0] |
| [Stem Fission](#stem-fission) | 4-stem source separation | stereo audio | full songs | PupuM2D | ![MIT][license-mit] |
| [DeFormer](#deformer) | 12-stem source separation | stereo audio | full songs | custom DeFormer | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |
| [MuScriptor](#muscriptor) | multi-instrument music transcription | full-mix audio | long | custom Mirelo + Kyutai + IRCAM | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |
| [TinyMU](#tinymu) | music caption + QA | audio + text | short | from-scratch 229M | ![Unknown][license-unknown] |
| [MuQ-Eval (A3a LoRA)](#muq-eval) | quality scoring | audio waveform | 10 s | MuQ-310M | ![MIT][license-mit] |
| [Audio Flamingo 3](#audio-flamingo-3) | chat + reasoning | audio + text | long | Audio Flamingo 2 | ![NVIDIA NC][license-nvidia-noncommercial] |
| [MiDashengLM-7B-0804](#midashenglm) | caption + AQA | audio + text | short-medium | Qwen2.5-Omni-7B | ![Apache 2.0][license-apache-2.0] |
| [Mellow](#mellow) | AQA + captioning | audio + text | short | from-scratch 167M | ![MIT][license-mit] |
| [Audio Flamingo 2](#audio-flamingo-2) | reasoning | audio + text | 5 min | Qwen-2.5 | ![NVIDIA NC][license-nvidia-noncommercial] |
| [Qwen2-Audio-7B-Instruct](#qwen2-audio) | voice chat + analysis | audio + text | short-medium | Qwen2-Audio | ![Apache 2.0][license-apache-2.0] |
| [MusiLingo](#musilingo) | captioning + AQA | audio + text | short to long | Vicuna 7B + MERT | ![Unknown][license-unknown] |
| [MU-LLaMA](#mu-llama) | music QA + captioning | audio + text | short | LLaMA-2 + MERT | ![MIT][license-mit] |

<!-- MODEL:lvw-decrackle.md -->
<details id="lvw-decrackle">
<summary>LvW-DeCrackle</summary>

### LvW-DeCrackle

**Description:** LvW-DeCrackle is a small streaming audio-restoration model that removes clicks, crackle, surface noise, rumble and hiss from digitized records and tapes. At 313,505 parameters it is built for browsers rather than GPUs: it runs inside a Web Audio AudioWorklet from one JavaScript file with embedded fp16 weights and a hand-written WebAssembly SIMD kernel, adding 10.7 ms of latency at 48 kHz and using about 1.55% of one M4 core. The model is an STFT network — a 512-sample window with 256-sample hop at 48 kHz, 32 ERB band gains, a 3-tap complex deep filter on bins 0–63 and an optional 30 Hz rumble filter — feeding a causal convolution and two 128-unit GRUs; ONNX exports (fp32, fp16, int8) and a PyTorch reference are also provided. It powers the "Clean my rip" feature in the author's vinyl-player and cassette-deck projects. The author reports honestly that the release **failed its gate**: it beats a tuned median-filter declicker on real 78 rpm transfers (20.2 vs 86.7 clicks/min; input 29.7) and lowers the hiss floor, but misses the +6 dB synthetic SI-SDR target at +5.35 dB, and on 8 of 60 clean clips it alters the music more than allowed by taking quiet treble for hiss. The blind listening test has not been run yet. Trained on a 16 GB M4 Mac from CC-licensed music, CC0 vinyl noise and Freesound tape hiss; Apache-2.0.

**Release Date:** December 17, 2026

| Feature | Value |
|---------|-------|
| **Use Case** | vinyl and tape restoration — declick, crackle, surface noise, hiss and rumble removal |
| **Input** | stereo 48 kHz audio |
| **Output** | cleaned audio |
| **Audio Length** | streaming, any length |
| **Base Model** | custom lightweight STFT network |
| **Parameters** | 313,505 |
| **Architecture** | 512-sample STFT, 32 ERB band gains, 3-tap complex deep filter on bins 0-63, causal conv plus two 128-unit GRUs, optional 30 Hz rumble filter |
| **Latency** | 10.7 ms at 48 kHz |
| **Formats** | ONNX fp32 / fp16 / int8, AudioWorklet WebAssembly, PyTorch reference |
| **Runtime** | 1.55% of one M4 core in Chromium AudioWorklet |
| **Benchmark** | real 78 rpm clicks 29.7 to 20.2 per minute; synthetic SI-SDR gain +5.35 dB against a 6 dB gate |
| **Training Data** | CC-licensed music, CC0 vinyl noise, Freesound tape hiss, synthetic damage |
| **Weights License** | Apache-2.0 |
| **Music Gen** | ❌ |
| **Music Understanding** | ❌ |
| **Streaming** | ✅ |
| **Real Time** | ✅ |
| **License** | ![Apache 2.0][license-apache-2.0] |

**Features:** Fits a complete vinyl/tape restoration front-end into a 313K-parameter STFT network that runs in a browser AudioWorklet with WebAssembly SIMD at 10.7 ms latency and 1.55% of one CPU core — no server, no GPU, and a single JavaScript file with embedded weights.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/Lucasgitguy-co/LvW-DeCrackle)
[![GitHub][link-github]](https://github.com/Gitguy268/lvw-decrackle)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:lvw-decrackle.md -->
<!-- MODEL:stem-fission.md -->
<details id="stem-fission">
<summary>Stem Fission</summary>

### Stem Fission

**Description:** Stem Fission is Meta FAIR's music source separation model. Rather than training a separator purely on mixtures paired with isolated stems — a scarce resource — it conditions the separator on features extracted from **PupuM2D**, a self-supervised music foundation model pre-trained on millions of songs without access to isolated stems, and bridges the gap between stem-labelled datasets and large-scale unlabeled music. The paper runs single-variable ablations across conditioning backbones, encoder scale, spectral front ends, band counts, transformer geometry and temporal context to isolate the design choices that govern separation quality. On the standard MUSDB18-HQ four-stem benchmark it reaches **14.97 dB average cSDR** (15.30 vocals, 16.84 drums, 15.68 bass, 12.05 other; 14.48 dB under the strictest joint museval protocol), state of the art on every stem at release, and human listeners rate the outputs as highly as ground-truth stems on average. Three checkpoints ship: `v1-Large` (1034M parameters, 4.1 GB, 7 GB bf16 VRAM, the default), `v1-Small` (444M, 1.8 GB, 4 GB VRAM, roughly 40× faster for on-device use) and `dereverb-v1-Large` (909M, takes isolated vocals and returns vocals plus reverb). Songs are processed in 8-second overlapping chunks with a quality setting (`medium` / `high` / `highest`) trading passes and overlap for speed; `v1-Large` runs one network per stem so separating only vocals, bass or drums costs a third of the time, while `v1-Small` separates everything jointly. Code and weights are MIT-licensed; the audio encoders derive from PupuM2D, also MIT.

**Release Date:** December 17, 2026

| Feature | Value |
|---------|-------|
| **Use Case** | 4-stem music source separation and vocal dereverb |
| **Input** | mono or stereo audio at any sample rate |
| **Output** | vocals, drums, bass, other (v1); vocals, reverb (dereverb-v1-Large) |
| **Audio Length** | full songs, 8-second overlapping chunks |
| **Base Model** | PupuM2D self-supervised music encoder |
| **Parameters** | 1034M v1-Large / 444M v1-Small / 909M dereverb-v1-Large |
| **Vram** | 7 GB at bf16 for Large, 4 GB for Small |
| **Storage** | 4.1 GB Large / 1.8 GB Small / 3.6 GB dereverb |
| **Quality Presets** | medium, high, highest (1, 3, 3 passes; 2, 2, 4 chunks per sample) |
| **Benchmark** | 14.97 dB mean cSDR on MUSDB18-HQ, 14.48 dB under joint museval |
| **Music Gen** | ❌ |
| **Music Understanding** | ✅ |
| **Track Separation** | ✅ |
| **Publication** | arXiv 2612.27694, 2026 |
| **Code License** | MIT |
| **Weights License** | MIT |

**Features:** Conditions a separator on embeddings from a self-supervised music foundation model trained on millions of songs without isolated stems, turning the vast corpus of mixed audio into separation supervision and, after systematic single-variable ablations, setting a new state of the art on every MUSDB18-HQ stem.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/facebook/stem-fission)
[![GitHub][link-github]](https://github.com/facebookresearch/stem-fission)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2612.27694)
[![Website][link-website]](https://stemfission.com/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:stem-fission.md -->
<!-- MODEL:deformer.md -->
<details id="deformer">
<summary>DeFormer</summary>

### DeFormer

**Description:** DeFormer is Meta FAIR's music source separation model that goes beyond the usual four-stem convention. Instead of isolating only drums, bass, vocals and a residual "other", it decomposes a stereo music recording into **12 instrument-family stems** — `drums`, `bass`, `vocals`, `piano`, `ac_guitar`, `e_guitar`, `wind`, `pitched_perc`, `keys`, `sitar`, `sfx` and `strings` — in one pass. It separates inside a shared latent space where the per-stem streams interact through time-frequency attention, and decodes every stem with a single shared decoder. Moving from 4 to 12 targets demands finer discrimination of sparse and timbrally entangled sources, which the paper addresses with extended cross-source interaction plus a training recipe adapted to sparse and skewed supervision. On the internal held-out set the paper model reaches 6.59 dB mean cSDR over 12 targets, 1.06 dB ahead of the closest of four retrained baselines, and a human study with domain-expert annotators reports a clear subjective gap in audio quality and adjacent-source bleeding. Four checkpoints are released: the paper model (155.8M), an adversarially fine-tuned paper model (155.8M), DeFormer-S (46.0M) and DeFormer-M (152.5M, 7.88 dB cSDR). Weights are gated on Hugging Face under CC BY-NC 4.0; the models run on 44.1 kHz stereo audio in 4-second windows with overlap-add for full songs.

**Release Date:** December 16, 2026

| Feature | Value |
|---------|-------|
| **Use Case** | 12-stem music source separation |
| **Input** | stereo 44.1 kHz audio, 4-second windows |
| **Output** | 12 instrument-family stems — drums, bass, vocals, piano, ac_guitar, e_guitar, wind, pitched_perc, keys, sitar, sfx, strings |
| **Audio Length** | full songs via overlap-add |
| **Base Model** | custom DeFormer latent separation model |
| **Parameters** | 155.8M paper / 46.0M DeFormer-S / 152.5M DeFormer-M |
| **Architecture** | shared latent space with time-frequency cross-stem attention and one shared decoder |
| **Benchmark** | 6.59 dB mean cSDR on 12 stems, internal held-out; 7.88 dB DeFormer-M |
| **Training Data** | artist-disjoint internal held-out set; MoisesDB evaluation |
| **Weights License** | CC-BY-NC-4.0, gated on Hugging Face |
| **Code License** | CC BY-NC 4.0 |
| **Access** | gated |
| **Music Gen** | ❌ |
| **Music Understanding** | ✅ |
| **Track Separation** | ✅ |
| **Publication** | arXiv 2612.27220, ICLR 2027 |
| **License** | ![CC BY-NC 4.0][license-cc-by-nc-4.0] |

**Features:** Scales music source separation from the four-stem convention to 12 instrument-family stems in a single pass by separating in a shared latent space with time-frequency cross-stem attention, backed by a training recipe for sparse, skewed supervision and released as four checkpoints from 46M to 155.8M parameters.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/facebook/DeFormer)
[![GitHub][link-github]](https://github.com/facebookresearch/DeFormer)
[![Paper][link-paper]](https://arxiv.org/abs/2612.27220)
[![Website][link-website]](https://facebookresearch.github.io/DeFormer)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:deformer.md -->
<!-- MODEL:muscriptor.md -->
<details id="muscriptor">
<summary>MuScriptor</summary>

### MuScriptor

**Description:** MuScriptor is the first open-source multi-instrument music transcription model trained at scale — co-developed by Mirelo AI, Kyutai, and IRCAM. Trained on 170k songs spanning classical to heavy metal.

**Release Date:** July 9, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | small / medium / large (multi-size release) |
| **Use Case** | multi-instrument music transcription to MIDI |
| **Input** | full-mix audio (wav + mp3 streamed via CLI / web UI) |
| **Output Format** | multi-track MIDI |
| **Audio Length** | long (full songs, classical to heavy metal) |
| **Training Scale** | 170k songs |
| **Upstream Application** | Mirelo Studio Audio-to-MIDI tool (chord / key / tempo detection on top) |
| **Library** | torch + transformers (served via uvx) |
| **Model Size Variants** | muscriptor-small, muscriptor-medium, muscriptor-large |
| **Weights License** | cc-by-nc-4.0 (gated, requires HF ack) |
| **Code License** | MIT (GitHub repo) |
| **Audio Language Task** | yes |
| **Music Understanding** | ✅ |
| **Music Gen** | ❌ |
| **Continuous Monitoring** | no |
| **Streaming Input** | yes (uvx transcribe) |
| **Benchmark** | Mirelo internal + Mirelo Studio tool |

**Features:** First open-source music transcription model trained at scale — 170k songs including classical to heavy metal. Co-built by Mirelo AI, Kyutai, and IRCAM. The Mirelo Studio Audio-to-MIDI tool layers chord / key / tempo detection on top, giving users the full harmonic picture from raw audio input.

**Links:**
[![Blog][link-blog]](https://www.mirelo.ai/blog/turning-audio-to-midi)
[![HuggingFace][link-huggingface]](https://huggingface.co/MuScriptor)
[![HFModelPage][link-hfmodelpage]](https://huggingface.co/MuScriptor/muscriptor-medium)
[![GitHub][link-github]](https://github.com/muscriptor/muscriptor)
[![Demo][link-demo]](https://muscriptor.kyutai.org)
[![Paper][link-paper]](https://arxiv.org/abs/2607.08168)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:muscriptor.md -->
<!-- MODEL:tinymu.md -->
<details id="tinymu">
<summary>TinyMU</summary>

### TinyMU

**Description:** TinyMU: A Compact Audio-Language Model for Music Understanding (paper: arXiv 2604.15849). A 229M-parameter music-specialised audio-language model that reaches 82% of SOTA LALM performance on the MuChoMusic benchmark while being 35× smaller than the SOTA system. Trained on the released MusicSkills-3.5M music-understanding dataset (captioning, QA, reasoning tasks across MusicCaps and other sources).

**Release Date:** April 17, 2026

| Feature | Value |
|---------|-------|
| **Parameters** | 229M |
| **Use Case** | music captioning, music QA, music reasoning |
| **Input** | audio + text |
| **Audio Length** | short music clips (~10 s) |
| **Base Model** | from-scratch 229M music-language model |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Music Understanding** | ✅ |
| **Reasoning** | ✅ |
| **Architecture** | compact music-language model |
| **Training Data** | MusicSkills-3.5M (captioning, QA, reasoning tasks over MusicCaps etc.) |
| **Benchmark** | MuChoMusic |
| **License** | ![Unknown][license-unknown] |

**Features:** Compact music-specialised audio-language model trained on the released **MusicSkills-3.5M** dataset — listed as hitting 82% of SOTA LALM performance on MuChoMusic at 35× smaller scale, balancing captioning, QA, and reasoning skills specifically for music.

**Links:**
[![GitHub][link-github]](https://github.com/xiquan-li/TinyMU)
[![HuggingFace][link-huggingface]](https://huggingface.co/AndreasXi/TinyMU)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2604.15849)
[![HuggingFace][link-huggingface]](https://huggingface.co/datasets/AndreasXi/MusicSkills-3.5M)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:tinymu.md -->
<!-- MODEL:muq-eval.md -->
<details id="muq-eval">
<summary>MuQ-Eval (A3a LoRA)</summary>

### MuQ-Eval (A3a LoRA)

**Description:** MuQ-Eval is an open-source, per-sample quality metric for AI-generated music. Distributional measures such as Fréchet Audio Distance can only compare sets of clips and correlate poorly with human judgments; MuQ-Eval scores a single clip directly, predicting Musical Impression (MI) and Technical Artifacts (TA) on a 1–5 scale. It attaches lightweight prediction heads to MuQ-310M representations (`OpenMuQ/MuQ-large-msd-iter`) with attention-weighted mean pooling and trains them on MusicEval — 2,748 generated clips from 31 text-to-music systems with 13,740 expert ratings. The checkpoint published here is the **A3a** ablation variant: LoRA r=16 adapts the encoder and an ordinal cross-entropy loss with 5 bins replaces plain MSE; the project's recommended checkpoint remains the simpler frozen-encoder A1 model at `zhudi2825/MuQ-Eval-A1`. Under 5-fold cross-validation stratified by TTM system, A3a reaches system-level SRCC 0.960 and utterance-level SRCC 0.835 — statistically indistinguishable from A1's 0.957 / 0.838, which the paper reads as evidence that frozen MuQ features already carry quality-relevant information and that encoder choice dominates over head design or adaptation. The authors also report LoRA-adapted models trained on as few as 150 clips remain usable, enabling personalized quality evaluators from individual listener annotations, and a controlled degradation analysis showing sensitivity to signal-level artifacts but not musical-structural distortions. The A1 baseline scores a 10-second clip in ~35 ms on a single consumer GPU; A3a needs ~4 GB VRAM. MIT-licensed, with code, weights and evaluation scripts public.

**Release Date:** March 23, 2026

| Feature | Value |
|---------|-------|
| **Use Case** | per-sample music quality assessment, MOS prediction |
| **Input** | mono audio waveform at 24 kHz |
| **Audio Length** | 10 s max, 240,000 samples |
| **Base Model** | OpenMuQ/MuQ-large-msd-iter, MuQ-310M |
| **Parameters** | ~2M trainable on a 310M encoder |
| **Architecture** | MuQ-310M encoder + attention-weighted mean pooling + two MLP heads |
| **Loss** | ordinal cross-entropy, 5 bins |
| **Output** | MI and TA quality scores |
| **Training Data** | MusicEval, 2,748 clips, 31 TTM systems, 13,740 expert ratings |
| **Evaluation** | 5-fold CV, system SRCC 0.960, utterance SRCC 0.835 |
| **Music Gen** | ❌ |
| **Music Understanding** | ✅ |
| **Vram** | ~4 GB |
| **Speed** | real time on a single consumer GPU |
| **Publication** | arXiv 2603.22677, 2026 |
| **License** | ![MIT][license-mit] |

**Features:** Replaces distributional FAD-style evaluation with an open, per-sample learned metric: frozen MuQ-310M music representations plus ~1–2M-parameter heads predict human MOS for individual clips at SRCC 0.957 system-level / 0.838 utterance-level, while an ablation sweep shows no architectural or objective addition meaningfully beats the frozen baseline — making encoder selection, not model engineering, the decisive design factor. Runs in real time on one consumer GPU and is fully open, unlike the previous high-correlation closed-source metric.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/zhudi2825/MuQ-Eval)
[![GitHub][link-github]](https://github.com/dgtql/MuQ-Eval)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2603.22677)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:muq-eval.md -->
<!-- MODEL:audio-flamingo-3.md -->
<details id="audio-flamingo-3">
<summary>Audio Flamingo 3</summary>

### Audio Flamingo 3

**Description:** NVIDIA's Audio Flamingo 3 — a fully open audio-language model that extends Audio Flamingo 2 with multi-turn chat, transcription shortcuts, and a chain-of-thought PEFT adapter (`AF-Think`) for audio reasoning. Integrated into HuggingFace Transformers.

**Release Date:** July 10, 2025

| Feature | Value |
|---------|-------|
| **Parameters** | not specified (8B-class) |
| **Use Case** | multi-turn chat, transcription, audio reasoning (chain-of-thought) |
| **Input** | audio + text (text-only and audio-only modes also supported) |
| **Audio Length** | long (multi-turn, long-audio reasoning) |
| **Base Model** | Audio Flamingo 2 continuation (audio encoder + LLM backbone) |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Reasoning** | ✅ |
| **Chat** | yes (multi-turn chat templating) |
| **Transcription** | yes (with strip_prefix option) |
| **Architecture** | Audio-language model with PEFT-based AF-Think reasoning adapter |
| **Training Data** | nvidia/AudioSkills, nvidia/AF-Chat, nvidia/AF-Think, nvidia/LongAudio |
| **License** | ![NVIDIA NC][license-nvidia-noncommercial] |

**Features:** Fully open continuation of Audio Flamingo 2 — adds a unified `apply_chat_template` API for multi-turn chat, a one-call `apply_transcription_request` shortcut with strip-prefix cleanup, and a PEFT-based **AF-Think** chain-of-thought reasoning adapter over the same checkpoints.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/nvidia/audio-flamingo-3)
[![HuggingFace][link-huggingface]](https://huggingface.co/nvidia/audio-flamingo-3-hf)
[![GitHub][link-github]](https://github.com/NVIDIA/audio-flamingo)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2507.08128)
[![Demo][link-demo]](https://research.nvidia.com/labs/adlr/AF3/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:audio-flamingo-3.md -->
<!-- MODEL:midashenglm.md -->
<details id="midashenglm">
<summary>MiDashengLM-7B-0804</summary>

### MiDashengLM-7B-0804

**Description:** Xiaomi Research's MiDashengLM-7B-0804 — a 7B audio-language generalist captioner that pairs the Dasheng-0.6B audio encoder with Qwen2.5-Omni-7B as the language backbone, training on caption-based alignment. Reports 3.2x throughput speedup over comparable ALMs at the same accuracy and supports batch sizes up to 512.

**Release Date:** June 26, 2025

| Feature | Value |
|---------|-------|
| **Parameters** | 7B (audio encoder 0.6B + LLM 7B) |
| **Use Case** | holistic audio captioning, audio question answering |
| **Input** | audio + text |
| **Audio Length** | short-to-medium (caption-based; full-clip captions) |
| **Base Model** | dasheng-0.6B + Qwen2.5-Omni-7B (finetune) |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Reasoning** | ✅ |
| **Batching** | up to 512 |
| **Inference Speedup** | 3.2x over peer ALMs |
| **Architecture** | caption-aligned audio-language model |
| **Languages** | en, zh, th, id, vi |
| **License** | ![Apache 2.0][license-apache-2.0] |

**Features:** Caption-based audio-language alignment that combines Dasheng audio encoder with Qwen2.5-Omni-7B at 7B scale — SOTA-level holistic audio understanding with up to 512 batch size and 3.2× throughput vs. comparable ALMs, making captioning pipelines much cheaper to deploy at scale.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/mispeech/midashenglm-7b-0804-fp32)
[![GitHub][link-github]](https://github.com/xiaomi-research/dasheng-lm)
[![HuggingFace][link-huggingface]](https://huggingface.co/mispeech/midashenglm-7b-0804-bf16)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:midashenglm.md -->
<!-- MODEL:mellow.md -->
<details id="mellow">
<summary>Mellow</summary>

### Mellow

**Description:** A 167M-parameter audio-language model that takes **two audios plus a text prompt** and produces free-form text outputs. Trained on ~155 hours of audio (AudioCaps + Clotho), claims SoTA-class performance on audio-QA tasks with 50× fewer parameters than peer ALMs.

**Release Date:** March 10, 2025

| Feature | Value |
|---------|-------|
| **Parameters** | 167M |
| **Use Case** | audio question answering, audio captioning, audio reasoning, zero-shot |
| **Input** | two audios + text |
| **Audio Length** | short clips (~10 s) |
| **Base Model** | from-scratch 167M audio-language model |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Reasoning** | ✅ |
| **Zero Shot** | yes |
| **Architecture** | small audio-language model |
| **Training Data** | AudioCaps, Clotho (~155 hours) |
| **License** | ![MIT][license-mit] |

**Features:** A two-audio plus text-conditioned small audio-language model (167M) that shows you can get SOTA-class AQA behaviour with **50× fewer parameters** than competitive models — and trains on a lean ~155-hour corpus of AudioCaps + Clotho.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/soham97/mellow)
[![GitHub][link-github]](https://github.com/soham97/Mellow)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2503.08540)
[![Demo][link-demo]](https://tinyurl.com/mellowredirect)
[![Paper][link-paper]](https://zenodo.org/records/15036628)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:mellow.md -->
<!-- MODEL:audio-flamingo-2.md -->
<details id="audio-flamingo-2">
<summary>Audio Flamingo 2</summary>

### Audio Flamingo 2

**Description:** NVIDIA's PyTorch implementation of Audio Flamingo 2 (paper: arXiv 2503.03983). A 3B parameter cross-attention audio-language model built on a Qwen-2.5 backbone. Adds two new datasets (AudioSkills for expert reasoning and LongAudio for long-audio understanding) and reports SOTA across 20+ audio-understanding and reasoning benchmarks while being smaller and trained on public data.

**Release Date:** March 4, 2025

| Feature | Value |
|---------|-------|
| **Parameters** | 3B |
| **Use Case** | audio understanding, reasoning, captioning, transcription, multi-turn chat |
| **Input** | audio + text |
| **Audio Length** | up to 5 minutes |
| **Base Model** | Qwen-2.5 (audio encoder + cross-attention) |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Reasoning** | ✅ |
| **Long Audio** | yes (5 minutes) |
| **Architecture** | cross-attention audio-language model |
| **Training Data** | nvidia/AudioSkills + nvidia/LongAudio |
| **License** | ![NVIDIA NC][license-nvidia-noncommercial]<br>![MIT][license-mit] |

**Features:** Cross-attention audio-language model that builds Flamingo-style few-shot learning on top of Qwen-2.5, taught on AudioSkills and LongAudio — SOTA-class audio reasoning despite being only 3B parameters and trained exclusively on public data.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/nvidia/audio-flamingo-2)
[![GitHub][link-github]](https://github.com/NVIDIA/audio-flamingo)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2503.03983)
[![Demo][link-demo]](https://research.nvidia.com/labs/adlr/AF2/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:audio-flamingo-2.md -->
<!-- MODEL:qwen2-audio.md -->
<details id="qwen2-audio">
<summary>Qwen2-Audio-7B-Instruct</summary>

### Qwen2-Audio-7B-Instruct

**Description:** Alibaba's Qwen2-Audio-7B-Instruct — a large audio-language model that supports two interaction modes: voice chat (audio-in, audio+text-out without user-typed text) and audio analysis (audio+text-in, text-out). Released alongside the Qwen2-Audio-7B pretrained variant.

**Release Date:** August 9, 2024

| Feature | Value |
|---------|-------|
| **Parameters** | 7B |
| **Use Case** | voice chat, audio analysis (ASR + audio captioning + audio QA) |
| **Input** | audio (+ optional text) |
| **Audio Length** | short to medium (one-shot speech / audio analysis) |
| **Base Model** | Qwen2-Audio-7B (pretrained) |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Reasoning** | ❌ |
| **Voice Chat** | yes (no text input required) |
| **Audio Analysis** | yes |
| **Asr** | yes |
| **Architecture** | Qwen2 audio-language model |
| **License** | ![Apache 2.0][license-apache-2.0] |

**Features:** Qwen-style audio-language architecture that supports **two distinct interaction modes** in one model — pure voice chat (audio in, free-form text out without user-typed prompts) and structured audio analysis (audio + text instruction in, text-only analysis out) — both served by the same instruct-tuned checkpoint.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/Qwen/Qwen2-Audio-7B-Instruct)
[![GitHub][link-github]](https://github.com/QwenLM/Qwen2-Audio)
[![Blog][link-blog]](https://qwenlm.github.io/blog/qwen2-audio/)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2407.10759)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:qwen2-audio.md -->
<!-- MODEL:musilingo.md -->
<details id="musilingo">
<summary>MusiLingo</summary>

### MusiLingo

**Description:** MusiLingo (NAACL 2024): "Bridging Music and Text with Pre-trained Language Models for Music Captioning and Query Response". Two-stage model — pretrained on a long-form music captioning dataset (LP-MusicCaps-MSD) and instruction-tuned on MusicInstruct for short/long music QA and on MusicQA. Built on MERT-v1-330M (music encoder) + Vicuna 7B v0 (text backbone).

**Release Date:** September 15, 2023

| Feature | Value |
|---------|-------|
| **Parameters** | 7B (Vicuna 7B v0) + 330M MERT-v1 (music encoder) |
| **Use Case** | music captioning, music QA (short + long + MusicQA) |
| **Input** | audio + text |
| **Audio Length** | short to long (variable; model trained to handle both) |
| **Base Model** | MERT-v1-330M + Vicuna 7B v0 |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Music Understanding** | ✅ |
| **Captioning** | yes |
| **Question Answering** | yes (short + long) |
| **Architecture** | encoder (MERT) + instruction-tuned LLM (Vicuna) |
| **Training Data** | LP-MusicCaps-MSD (pretrain), MusicCaps, MusicInstruct, MusicQA (instruction-finetune) |
| **Publication** | NAACL 2024 |
| **License** | ![Unknown][license-unknown] |

**Features:** Two-stage music-language training recipe that pairs MERT-v1 with Vicuna 7B — first pretrains on a long-caption corpus (LP-MusicCaps-MSD), then instruction-tunes on MusicInstruct for short/long music QA, releasing the data and weights as a standard MERT-based music-understanding baseline at NAACL 2024.

**Links:**
[![HuggingFace][link-huggingface]](https://huggingface.co/collections/m-a-p/musilingo)
[![GitHub][link-github]](https://github.com/zihaod/MusiLingo)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2309.08730)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:musilingo.md -->
<!-- MODEL:mu-llama.md -->
<details id="mu-llama">
<summary>MU-LLaMA</summary>

### MU-LLaMA

**Description:** MU-LLaMA (Music Understanding Large Language Model) — an audio-language model that answers questions about music and captions music files. Built on a MERT music encoder + LLaMA-2 (7B) text backbone with an adapter that incorporates music context. Used in the paper to generate MusicQA from MusicCaps and MagnaTagATune, providing training data for downstream text-to-music generation models.

**Release Date:** August 22, 2023

| Feature | Value |
|---------|-------|
| **Parameters** | 7B (LLaMA-2 base) + ~95M MERT (music encoder) |
| **Use Case** | music QA, music captioning, music understanding |
| **Input** | audio + text |
| **Audio Length** | short clips (MusicCaps-style) |
| **Base Model** | MERT (music encoder) + LLaMA-2 7B (text backbone) via adapter |
| **Music Gen** | ❌ |
| **Audio Generation** | no |
| **Music Understanding** | ✅ |
| **Captioning** | yes |
| **Question Answering** | yes |
| **Architecture** | cross-modal audio-language model (encoder + LLM + adapter) |
| **Training Data** | MusicCaps, MagnaTagATune (used to build MusicQA) |
| **Evaluation** | MTG-Jamendo |
| **License** | ![MIT][license-mit] |

**Features:** One of the earliest MERT + LLaMA-2 music-language models for music QA/captioning — its **MusicQA** dataset (built from MusicCaps and MagnaTagATune) became a standard component of music-AQA pipelines, and the MERT backbone became the de-facto music encoder for downstream music-language work that followed (e.g. MusiLingo, LP-MusicCaps-MSD).

**Links:**
[![GitHub][link-github]](https://github.com/shansongliu/MU-LLaMA)
[![HuggingFace][link-huggingface]](https://huggingface.co/mu-llama/MU-LLaMA)
[![arXiv][link-arxiv]](https://arxiv.org/abs/2308.11276)
[![Demo][link-demo]](https://crypto-code.github.io/MU-LLaMA-Demo/)


<p align="center">· · · · · · · · · · · · · ·</p>
</details>
<!-- /MODEL:mu-llama.md -->

<p align="center">≋≋≋≋≋≋≋≋≋≋≋≋≋≋</p>

## ░ Additional Resources

Community-maintained leaderboards for tracking and comparing music generation models.

- [Artificial Analysis — Music Leaderboard](https://artificialanalysis.ai/music/leaderboard) — Elo-based arena for music generation systems, ranking models on prompt fidelity, audio quality, and genre coverage.

<p align="center">≋≋≋≋≋≋≋≋≋≋≋≋≋≋</p>

## ░ Contributing

This list is continuously evolving. If you have any models to add or updates to suggest, please feel free to contribute! See [CONTRIBUTING.md](./CONTRIBUTING.md) for the template-driven workflow.

*Last Updated: December 2026*

<!-- MARKDOWN LINKS & IMAGES -->
[license-mit]: https://img.shields.io/badge/MIT-green?style=flat-square&logo=openldap "MIT"
[license-ace-music-flash]: https://img.shields.io/badge/ACE_Music_Flash-orange?style=flat-square "ACE Music Flash"
[license-apache-2.0]: https://img.shields.io/badge/Apache_2.0-green?style=flat-square&logo=apache "Apache 2.0"
[license-cc-by-4.0]: https://img.shields.io/badge/CC_BY_4.0-green?style=flat-square&logo=creativecommons "CC BY 4.0"
[license-cc-by-nc-sa-4.0]: https://img.shields.io/badge/CC_BY--NC--SA_4.0-orange?style=flat-square&logo=creativecommons "CC BY-NC-SA 4.0"
[license-cc-by-nc-4.0]: https://img.shields.io/badge/CC_BY--NC_4.0-orange?style=flat-square&logo=creativecommons "CC BY-NC 4.0"
[license-minimax-community]: https://img.shields.io/badge/MiniMax_Comm-orange?style=flat-square "MiniMax Comm"
[license-stability-ai]: https://img.shields.io/badge/Stability_AI-informational?style=flat-square&logo=stability "Stability AI"
[license-unknown]: https://img.shields.io/badge/Unknown-lightgrey?style=flat-square "Unknown"
[license-nvidia-noncommercial]: https://img.shields.io/badge/NVIDIA_NC-yellow?style=flat-square&logo=nvidia "NVIDIA NC"

[link-blog]: https://img.shields.io/badge/Blog-post-blue?style=flat-square "Blog post"
[link-demo]: https://img.shields.io/badge/Demo-live-blue?style=flat-square "Demo live"
[link-github]: https://img.shields.io/badge/GitHub-code-black?style=flat-square&logo=github "GitHub code"
[link-hfmodelpage]: https://img.shields.io/badge/HFModelPage-models-yellow?style=flat-square&logo=huggingface "HFModelPage models"
[link-hfspaces]: https://img.shields.io/badge/HFSpaces-demo-yellow?style=flat-square&logo=huggingface "HFSpaces demo"
[link-huggingface]: https://img.shields.io/badge/HuggingFace-models-yellow?style=flat-square&logo=huggingface "HuggingFace models"
[link-paper]: https://img.shields.io/badge/Paper-paper-red?style=flat-square "Paper paper"
[link-website]: https://img.shields.io/badge/Website-site-blue?style=flat-square "Website site"
[link-arxiv]: https://img.shields.io/badge/arXiv-paper-red?style=flat-square "arXiv paper"

[tool-type-lora]: https://img.shields.io/badge/LoRA-brightgreen?style=flat-square "LoRA"
[tool-type-comfyui-node]: https://img.shields.io/badge/ComfyUI_node-teal?style=flat-square "ComfyUI node"
[tool-type-gguf]: https://img.shields.io/badge/GGUF-orange?style=flat-square "GGUF"
[tool-type-refiner]: https://img.shields.io/badge/Refiner-purple?style=flat-square "Refiner"
[tool-type-quant]: https://img.shields.io/badge/Quant-yellow?style=flat-square "Quant"
[tool-type-vae]: https://img.shields.io/badge/VAE-green?style=flat-square "VAE"
[tool-type-encoder]: https://img.shields.io/badge/Encoder-blueviolet?style=flat-square "Encoder"
[tool-type-tokenizer]: https://img.shields.io/badge/Tokenizer-cyan?style=flat-square "Tokenizer"
[tool-type-concept-slider]: https://img.shields.io/badge/Concept_slider-magenta?style=flat-square "Concept slider"
[tool-type-web-ui]: https://img.shields.io/badge/Web_UI-success?style=flat-square "Web UI"
[tool-type-trainer]: https://img.shields.io/badge/Trainer-yellowgreen?style=flat-square "Trainer"
[tool-type-guide]: https://img.shields.io/badge/Guide-lightgrey?style=flat-square "Guide"
[tool-type-weights]: https://img.shields.io/badge/Weights-informational?style=flat-square "Weights"
[tool-type-toolkit]: https://img.shields.io/badge/Toolkit-inactive?style=flat-square "Toolkit"
[tool-author-behailut]: https://img.shields.io/badge/Behailut-blue?style=flat-square "Behailut"
[tool-author-comfy-org]: https://img.shields.io/badge/Comfy--Org-blue?style=flat-square "Comfy-Org"
[tool-author-danielmarius]: https://img.shields.io/badge/DanielMarius-blue?style=flat-square "DanielMarius"
[tool-author-fluidinference]: https://img.shields.io/badge/FluidInference-blue?style=flat-square "FluidInference"
[tool-author-haileystorm]: https://img.shields.io/badge/HaileyStorm-blue?style=flat-square "HaileyStorm"
[tool-author-heartmula]: https://img.shields.io/badge/HeartMuLa-blue?style=flat-square "HeartMuLa"
[tool-author-louisamas]: https://img.shields.io/badge/LouisAmas-blue?style=flat-square "LouisAmas"
[tool-author-mothersuperior]: https://img.shields.io/badge/Mothersuperior-blue?style=flat-square "Mothersuperior"
[tool-author-shootthesound]: https://img.shields.io/badge/ShootTheSound-blue?style=flat-square "ShootTheSound"
[tool-author-simpletuner]: https://img.shields.io/badge/SimpleTuner-blue?style=flat-square "SimpleTuner"
[tool-author-spaceghost]: https://img.shields.io/badge/SpaceGhost-blue?style=flat-square "SpaceGhost"
[tool-author-starnodes2024]: https://img.shields.io/badge/Starnodes2024-blue?style=flat-square "Starnodes2024"
[tool-author-t8mars]: https://img.shields.io/badge/T8mars-blue?style=flat-square "T8mars"
[tool-author-themindexpansionnetwork]: https://img.shields.io/badge/TheMindExpansionNetwork-blue?style=flat-square "TheMindExpansionNetwork"
[tool-author-akbargherbal]: https://img.shields.io/badge/akbargherbal-blue?style=flat-square "akbargherbal"
[tool-author-annahahn]: https://img.shields.io/badge/annahahn-blue?style=flat-square "annahahn"
[tool-author-atomtanstudio]: https://img.shields.io/badge/atomtanstudio-blue?style=flat-square "atomtanstudio"
[tool-author-audio-cpp]: https://img.shields.io/badge/audio--cpp-blue?style=flat-square "audio-cpp"
[tool-author-becausereasons]: https://img.shields.io/badge/becausereasons-blue?style=flat-square "becausereasons"
[tool-author-benjiyaya]: https://img.shields.io/badge/benjiyaya-blue?style=flat-square "benjiyaya"
[tool-author-bghira]: https://img.shields.io/badge/bghira-blue?style=flat-square "bghira"
[tool-author-boobalanit]: https://img.shields.io/badge/boobalanit-blue?style=flat-square "boobalanit"
[tool-author-coolpoodle]: https://img.shields.io/badge/coolpoodle-blue?style=flat-square "coolpoodle"
[tool-author-drbaph]: https://img.shields.io/badge/drbaph-blue?style=flat-square "drbaph"
[tool-author-dummy9996]: https://img.shields.io/badge/dummy9996-blue?style=flat-square "dummy9996"
[tool-author-dynamohum]: https://img.shields.io/badge/dynamohum-blue?style=flat-square "dynamohum"
[tool-author-echomom]: https://img.shields.io/badge/echomom-blue?style=flat-square "echomom"
[tool-author-filliptm]: https://img.shields.io/badge/filliptm-blue?style=flat-square "filliptm"
[tool-author-flaukowski]: https://img.shields.io/badge/flaukowski-blue?style=flat-square "flaukowski"
[tool-author-goldhub]: https://img.shields.io/badge/goldhub-blue?style=flat-square "goldhub"
[tool-author-guey-khala-mari]: https://img.shields.io/badge/guey--khala--mari-blue?style=flat-square "guey-khala-mari"
[tool-author-jamespetts]: https://img.shields.io/badge/jamespetts-blue?style=flat-square "jamespetts"
[tool-author-laion]: https://img.shields.io/badge/laion-blue?style=flat-square "laion"
[tool-author-m-a-p]: https://img.shields.io/badge/m--a--p-blue?style=flat-square "m-a-p"
[tool-author-mcnameface]: https://img.shields.io/badge/mcnameface-blue?style=flat-square "mcnameface"
[tool-author-mikkel]: https://img.shields.io/badge/mikkel-blue?style=flat-square "mikkel"
[tool-author-molbal]: https://img.shields.io/badge/molbal-blue?style=flat-square "molbal"
[tool-author-monsterovich]: https://img.shields.io/badge/monsterovich-blue?style=flat-square "monsterovich"
[tool-author-ntc-ai]: https://img.shields.io/badge/ntc--ai-blue?style=flat-square "ntc-ai"
[tool-author-pduncan]: https://img.shields.io/badge/pduncan-blue?style=flat-square "pduncan"
[tool-author-piscesbody]: https://img.shields.io/badge/piscesbody-blue?style=flat-square "piscesbody"
[tool-author-polinom100]: https://img.shields.io/badge/polinom100-blue?style=flat-square "polinom100"
[tool-author-pradipbasnet68]: https://img.shields.io/badge/pradipbasnet68-blue?style=flat-square "pradipbasnet68"
[tool-author-realrebelai]: https://img.shields.io/badge/realrebelai-blue?style=flat-square "realrebelai"
[tool-author-rzgar]: https://img.shields.io/badge/rzgar-blue?style=flat-square "rzgar"
[tool-author-scragnog]: https://img.shields.io/badge/scragnog-blue?style=flat-square "scragnog"
[tool-author-stevensu]: https://img.shields.io/badge/stevensu-blue?style=flat-square "stevensu"
[tool-author-storagejuju]: https://img.shields.io/badge/storagejuju-blue?style=flat-square "storagejuju"
[tool-author-supermind]: https://img.shields.io/badge/supermind-blue?style=flat-square "supermind"
[tool-author-terminusresearch]: https://img.shields.io/badge/terminusresearch-blue?style=flat-square "terminusresearch"
