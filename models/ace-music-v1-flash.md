---
release_date: "December 11, 2026"
model_name: "ACE Music V1 Flash"
category: "music"
summary: "ACE Music's local 2B-class looped-transformer song generator: streams whole 48 kHz stereo songs up to 10 minutes in 30 languages with an editable ABC score, with a custom community license."
slug: "ace-music-v1-flash"
---

# ACE Music V1 Flash

ACE Music V1 Flash is the local-inference edition of ACE Music v1, built from Qwen3.5-2B-Base restructured into a looped transformer: its 24 original layers are used as 32 in a prelude–recurrent block–coda layout, with the middle eight layers run twice per token by default. A plan, optional score in ABC notation and 25 music tokens per second come from the looped language model; a five-layer DSpark draft model proposes several tokens at once for speculative decoding; and a 2B DiT plus a convolutional decoder turn tokens into audio in overlapping 30.72-second windows, streaming the song while it is still being written. It produces up to ten minutes of 48 kHz stereo audio, sung in thirty languages or instrumental, from a description and optional lyrics, and can write an editable score first, follow user edits to that score, and cover a supplied song. First audio arrives in 4.4 s on an RTX 5090 and a 3:40 song finishes in 55 s; configurations exist for Apple silicon, NVIDIA, AMD, Vulkan and CPU down to an 8 GB GPU. Weights use the ACE Music v1 Flash Community License Agreement while the code and the Qwen-derived language model are Apache-2.0. The card reports the highest WildSongBench quality and prompt-adherence scores among open-weight systems at release.

## Links

- HuggingFace: https://huggingface.co/ACE-Music/ACE-Music-V1-Flash
- GitHub: https://github.com/ACE-Music/ACE-Music-V1-Flash
- HFSpaces: https://huggingface.co/spaces/ACE-Music/ACE-Music-V1-Flash
- Website: https://acemusic.ai/acemusic-v1-flash/

## Tools

- Hissyfilter | Refiner | https://huggingface.co/mcnameface/ACE-Music-v1-Flash-hissyfilter
- MS2 Latent Encoder | Encoder | https://huggingface.co/mcnameface/ACE-Music-v1-Flash-MS2-Latent-Encoder

## Features

- music_gen: yes
- text_to_music: yes
- input_modalities: text description, lyrics, optional ABC score, reference song for covers
- streaming: yes (audio arrives while the song is generated)
- languages: 30
- license: ACE Music v1 Flash Community License
- architecture: looped Qwen3.5-2B language model + DSpark draft model + 2B DiT + convolutional decoder
- sample_rate: 48 kHz stereo
- duration: up to 10 minutes
- time_to_first_audio: 4.4 s on RTX 5090
- editable_score: yes (ABC notation)
- cover_songs: yes
- hardware: 8 GB GPU minimum, Apple silicon / NVIDIA / AMD / Vulkan / CPU
- code_license: Apache-2.0

## Comparison

- music_gen: ✅
- input_modalities: text, lyrics
- streaming: ✅
- languages: 30
- license: ACE Music Flash

## Innovation

A looped transformer reuses eight middle layers twice so a 2B-class checkpoint has the effective depth of a larger model while still fitting on a laptop, paired with speculative drafting and a streaming DiT/decoder that starts audio within seconds and lets the score stay editable throughout generation.
