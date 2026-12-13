---
release_date: "November 18, 2026"
model_name: "Humaneness Singing Voice 0.1 Alpha"
category: "music"
summary: "LAION's open-weight 4.13B a cappella singing generator with optional MIDI melody conditioning and voice-reference prompts; CC BY 4.0."
slug: "humaneness-singing-voice"
---

# Humaneness Singing Voice 0.1 Alpha

An open-weight model for unaccompanied solo singing from lyrics and performance directions, with an optional flattened note score and a short voice reference. Released by LAION on 18 November 2026 as the final full fine-tune of Humaneness Voice Large 1.7 Singing Experimental after three epochs and 4,776 updates; it loads on its own with no adapter or separate base checkpoint. The architecture is a MOSS Local Transformer with 4.13B trainable parameters and the MOSS Audio Tokenizer v2 with twelve codebooks per acoustic frame, trained on 203,767 recordings totaling 1,481 hours from LAION Synthetic Singing Voice. It sings in English, German, Dutch, French and Spanish, or wordlessly on syllables via `zxx`. Score conditioning is explicitly experimental: on a small paired evaluation strict frame-level pitch-and-time agreement was 7.73% with MIDI versus 6.72% without, and the model often sings a different tune, so outputs should not be treated as faithful renderings of a supplied score. Weights and documentation are CC BY 4.0; the bundled annotation code and external codec retain their own terms. Speech quality after this continuation was not measured — this release is focused on singing.

## Links

- HuggingFace: https://huggingface.co/laion/Humaneness-Singing-Voice-0.1-Alpha

## Features

- music_gen: yes (a cappella singing)
- singing_generation: yes
- input_modalities: text (lyrics, performance directions), optional MIDI score, optional voice reference
- streaming: no
- languages: English, German, Dutch, French, Spanish, wordless
- license: CC BY 4.0
- parameters: 4.13B trainable
- architecture: MOSS Local Transformer + MOSS Audio Tokenizer v2, 12 codebooks per frame
- base_model: laion/Humaneness-Voice-Large-1.7-Singing-Experimental
- training_data: LAION Synthetic Singing Voice, 203,767 clips / 1,481 hours
- melody_control: yes (experimental MIDI score)
- reference_audio: yes (voice identity)
- accompaniment: no (unaccompanied solo singing)

## Comparison

- music_gen: ✅
- input_modalities: text, MIDI, voice reference
- streaming: ❌
- languages: 5 plus wordless
- license: CC BY 4.0

## Innovation

Full fine-tune of a speech-derived MOSS Transformer into a standalone a cappella singing generator that accepts lyrics, delivery instructions, an optional voice-identity sample and an optional flat MIDI score in one prompt — paired with an unusually candid evaluation showing that score following is still experimental.
