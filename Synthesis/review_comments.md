# Review comments on the speech synthesis chapter

Review of the branch `speech-synthesis-update` by Lauri Juvela (LJ), December 2026, discussed with the author.
The comments were first written as `Review (LJ)` boxes in the pages. They were moved here, word for word, before the chapter was revised.
The summary point numbers refer to the summary at the top of [review.md](../review.md).

Status: all comments handled. How each comment was handled is given below it.

## 1. `Speech_Synthesis.md`, section "Speech Synthesis" (summary point 4)

> Add conversational AI and speech interfaces with LLMs; this is a variant of the voice assistant line; people are using voice interfaces for coding agents

**Handled:** Added conversational AI with LLMs, including voice interfaces to coding agents, to the list of applications in `Speech_Synthesis.md`, next to voice assistants, with a link to the outlook on speech language models.

## 2. `Speech_Synthesis.md`, section "The structure of a TTS system" (summary point 9)

> Codec language model has a voice prompt in the gray box, but no speech as input.

**Handled:** `generate_synthesis_figures.py` / `synthesis_pipelines.svg`: the input of the codec language model row is now "Text + speech prompt".

## 3. `Speech_Synthesis.md`, section "Text analysis" (summary point 7)

> Prosody prediction has mostly moved to neural models, but G2P and normalisation are still useful

**Handled:** Rewrote the last paragraph of "Text analysis" in `Speech_Synthesis.md`: prosody prediction has mostly moved into the acoustic model, while text normalisation and grapheme-to-phoneme conversion are still useful as separate steps.

## 4. `Speech_Synthesis.md`, section "A short history" (summary point 10)

> Would a warped timeline work here? There are more events in recent history. Tacotron 2 should be centered on the tick

**Handled:** `generate_synthesis_figures.py` / `synthesis_timeline.svg`: warped time axis (compressed before 2015), more recent milestones (FastSpeech, HiFi-GAN, Voicebox, F5-TTS), all labels centred on their ticks. The caption in `Speech_Synthesis.md` mentions the warped axis.

## 5. `Speech_Synthesis.md`, section "What makes a good synthesiser?" (summary point 8)

> Modern evaluation tends to ask about human-likeness instead of naturalness.

**Handled:** `Speech_Synthesis.md`, section "What makes a good synthesiser?" and "Evaluating synthetic speech": the goal is now called *natural*, or *human-like*, and the evaluation section explains that naturalness is usually measured as human-likeness and that human-likeness and preference can diverge (Girard et al., arXiv:2611.16051, new bibliography entry `girard2026human`). A related review is Wagner, Beskow, Edlund et al., "Speech Synthesis Evaluation: State-of-the-Art Assessment and Suggestion for a Novel Research Program" (SSW10, 2019, doi:10.21437/SSW.2019-19), which surveys TTS evaluation and proposes a user-centred research program. It is not a human-likeness experiment. It is cited in the evaluation section for its argument that there is no stable gold standard for speech quality. The Nord-Parl-TTS paper (ICASSP 2026; arXiv:2509.17988) is a dataset paper. Besides objective measures (CER, speaker similarity), it reports a human-likeness CMOS against ground-truth recordings (see [review_evaluation_survey.md](../review_evaluation_survey.md)). This is an example of a well-designed listening test, but evaluation is not the main point of the paper, so it is not cited in the present short treatment (decided by LJ, 2026-12-22). A more detailed treatment of evaluation is left for a future revision (see `review.md`).

## 6. `Synthesis/Neural_vocoders.ipynb`, section "Sound examples" (summary point 12)

> Annotate each example, visibly in the table, with the model and code that made it: the Hugging Face model id as a link and the library call, e.g. `speechbrain.inference.vocoders.HIFIGAN` with `speechbrain/tts-hifigan-libritts-22050Hz`, `vocos.Vocos` with `charactr/vocos-mel-24khz`, `pyworld.wav2world` / `pyworld.synthesize`, `librosa.griffinlim`. Also link to the function in `generate_sound_examples.py` that made the files (`vocoders()`).
>
> This would give students a pointer to runnable code for each model. At the moment the details are only in `sounds/README.md` and `generate_sound_examples.py`. The README link on the page downloads the raw Markdown file, and the script is not linked from the pages at all.

**Handled:** `Neural_vocoders.ipynb`: new column "Model and code" with the library call and the linked Hugging Face model id (`librosa.griffinlim`, `pyworld.wav2world` / `pyworld.synthesize`, `speechbrain.inference.vocoders.HIFIGAN` with `speechbrain/tts-hifigan-libritts-22050Hz`, `vocos.Vocos` with `charactr/vocos-mel-24khz`) and a link to the VCTK corpus for the recording; dropdown with `vocoders()`. The licence link now points to `sounds/README.md` on GitHub (branch `main`), where it is shown as a page instead of downloading. A new Markdown cell after the table links to `generate_sound_examples.py` on GitHub, gives the command for the step, and shows the code of the function in a dropdown (`literalinclude` with `start-at`/`end-before`, so it follows the script). The table outputs were re-executed. The GitHub links only work after the branch is merged into `main`.

## 7. `Synthesis/Neural_acoustic_models.ipynb`, section "From hidden Markov models to neural networks" (summary point 3)

> Explaining attention could have its own section. Tacotron-style single-head global cross attention illustrates the alignment problem and also helps understand attention itself.

**Handled:** `Neural_acoustic_models.ipynb`: new subsection "Attention and alignment" under the sequence-to-sequence models, explaining Tacotron-style cross-attention (weights, context vector, query/key/value), the alignment matrix and how its failures cause skipped and repeated words, and location-sensitive and monotonic attention. The background box now only introduces encoders, decoders and transformers. Tacotron 2's postnet is also described there. (The broader question of how deeply the book should teach deep learning methods remains for the aims and scope discussion in `review.md`.)

## 8. `Synthesis/Neural_acoustic_models.ipynb`, section "Non-autoregressive models with explicit durations" (summary point 1)

> Diffusion and flow-matching acoustic models are missing from this page. Grad-TTS and Matcha-TTS are acoustic models of the same kind as FastSpeech and Glow-TTS (phonemes in, mel spectrogram out, one or a few speakers, tens of hours of data), so they belong here, perhaps in their own section after this one. F5-TTS (and E2 TTS) could also be introduced here as an architecture: padded characters, no aligner or duration model.
>
> At the moment they are all on the page Large-scale and zero-shot synthesis. The split between the two pages looks chronological (before and after about 2023) rather than topical. Consider organising by model type: all acoustic model architectures here, including diffusion and flow matching, and the large-scale page about data scale, voice prompts and in-context learning, with links between the two.

**Handled:** `Neural_acoustic_models.ipynb`: new section "Diffusion and flow-matching models" after the duration models, with the background box moved from the large-scale page, Grad-TTS and Matcha-TTS, and E2 TTS / F5-TTS as an architecture without a duration model. The page introduction now covers the whole range of architectures. On the large-scale page, the diffusion section now refers back to it and keeps NaturalSpeech 2 and 3, Voicebox, E2 TTS and F5-TTS. A full reorganisation of the large-scale page by data scale and prompting was not done.

## 9. `Synthesis/Neural_acoustic_models.ipynb`, section "Sound examples" (summary point 12)

> Annotate each example, visibly in the table, with the model and code that made it: the Hugging Face model id as a link and the library call, e.g. SpeechBrain `Tacotron2` / `FastSpeech2` (`speechbrain/tts-tacotron2-ljspeech`, `speechbrain/tts-fastspeech2-ljspeech`) with the `speechbrain/tts-hifigan-ljspeech` vocoder, and `transformers.VitsModel` with `kakao-enterprise/vits-ljs`. Also link to the function in `generate_sound_examples.py` that made the files (`acoustic()`).
>
> This would give students a pointer to runnable code for each model. At the moment the details are only in `sounds/README.md` and `generate_sound_examples.py`. The README link on the page downloads the raw Markdown file, and the script is not linked from the pages at all.

**Handled:** `Neural_acoustic_models.ipynb`: new column "Model and code" (SpeechBrain `Tacotron2` / `FastSpeech2` with the `speechbrain/tts-hifigan-ljspeech` vocoder, `transformers.VitsModel` with `kakao-enterprise/vits-ljs`); dropdown with `acoustic()` and its helper functions. The licence link now points to `sounds/README.md` on GitHub (branch `main`), where it is shown as a page instead of downloading. A new Markdown cell after the table links to `generate_sound_examples.py` on GitHub, gives the command for the step, and shows the code of the function in a dropdown (`literalinclude` with `start-at`/`end-before`, so it follows the script). The table outputs were re-executed. The GitHub links only work after the branch is merged into `main`.

## 10. `Synthesis/Large-scale_and_zero-shot_synthesis.ipynb`, section "Large-scale and zero-shot synthesis" (summary point 11)

> First paragraph is a bit AI-written blog post style. Switch to more neutral scientific writing.

**Handled:** `Large-scale_and_zero-shot_synthesis.ipynb`: rewrote the first paragraph in a more neutral style; "change" became "difference" in the following paragraphs.

## 11. `Synthesis/Large-scale_and_zero-shot_synthesis.ipynb`, section "Speech as tokens" (summary point 6)

> Semantic tokens are based on masked token prediction in speech SSL model, not audio (acoustic) decoding. Context of a word defines its meaning, this is a fundamental concept in statistical natural language processing. Meaning is semantics and this is why the tokens are called semantic.

**Handled:** `Large-scale_and_zero-shot_synthesis.ipynb`, "Speech as tokens": semantic tokens are now explained as clusters of SSL representations learned by masked prediction, with the name explained by the distributional view of meaning in statistical NLP, and a note that they are closer to phonetic units than to meanings.

## 12. `Synthesis/Large-scale_and_zero-shot_synthesis.ipynb`, section "Neural codec language models" (summary point 5)

> Streaming is listed as a strength of codec language models here and in the comparison table, with VALL-E as the example. But in VALL-E the non-autoregressive model runs only after the autoregressive model has generated the first codebook for the *whole* utterance (until the end-of-sequence token). Each of its 7 passes then predicts one codebook for all frames, attending over the whole sequence in both directions, and the codec decoder needs all codebooks. So VALL-E as published cannot stream (VALL-E 2 has the same structure).
>
> Streaming needs all codebooks of a frame to be generated before the next frame, e.g. with a delay pattern (MusicGen), a per-frame depth transformer (Moshi) or a single-codebook codec. Either qualify the claim and name such a model, or remove streaming from the VALL-E row of the table.

**Handled:** `Large-scale_and_zero-shot_synthesis.ipynb`: the VALL-E paragraph now says that the NAR model runs one codebook per pass over the whole utterance and that the two models are trained separately. The strengths paragraph explains why VALL-E cannot stream and how streaming codec language models generate all codebooks of a frame first (MusicGen delay pattern, Moshi depth transformer; new references `copet2023musicgen`, `defossez2024moshi`). The comparison table is corrected. Facts checked against the VALL-E paper.

## 13. `Synthesis/Large-scale_and_zero-shot_synthesis.ipynb`, section "Hybrid and masked models" (summary point 2)

> Two-stage acoustic models, including generative postnets and decoders, deserve to be covered as a general idea, across the acoustic models and the large-scale pages. A first model produces a coarse, averaged or discrete representation, and a second model (often generative: diffusion, flow matching, VAE-style sampling) adds the fine detail. This is one answer to the one-to-many / over-smoothing problem described on the page Expressive and controllable synthesis. Examples:
>
> - Tacotron 2: deterministic postnet that refines the mel spectrogram (the predecessor of the idea; "postnet" is not mentioned in the book yet).
> - Grad-TTS: the text encoder predicts an average mel spectrogram, and a diffusion decoder generates the final mel spectrogram, starting from noise around that average.
> - VALL-E: the autoregressive model generates the coarse first codebook, and the non-autoregressive model adds the remaining codebooks on top of it.
> - Chatterbox: a language model generates speech tokens, a flow-matching decoder turns them into a mel spectrogram, and HiFi-GAN produces the waveform. It is already used for the sound examples, so it would be a natural example to explain.
> - MELLE: an autoregressive language model over continuous mel-spectrogram frames, without a codec. A VAE-style sampling module draws each frame from a predicted Gaussian, and a postnet refines the result. (Not yet in `references.bib`.)
>
> The hybrid systems in this section (Seed-TTS, CosyVoice 2) follow the same pattern.
>
> How the stages are trained is worth explaining too. In VALL-E (and, as far as I know, Chatterbox and CosyVoice) the stages are trained separately, with teacher forcing: the second stage is trained on the ground-truth first-stage representation (true lower codebooks, true speech tokens), not on the output of the first stage. This is simple, but at generation time the second stage gets imperfect input that it never saw in training. Grad-TTS, Tacotron 2 and MELLE are instead trained jointly.

**Handled:** `Large-scale_and_zero-shot_synthesis.ipynb`: "Hybrid and masked models" was split into a new section "Two-stage models" (label `content:twostagemodels`) and "Masked generative models". The new section covers the Tacotron 2 postnet, Grad-TTS, VALL-E, language model + flow matching (Seed-TTS, CosyVoice 2, Chatterbox), MELLE (new reference `meng2024melle`), and joint versus separate training. Facts checked against the papers and the Chatterbox code; claims about the training of CosyVoice and Chatterbox were left out because the sources do not state them. `Neural_acoustic_models.ipynb` links to the new section.

## 14. `Synthesis/Large-scale_and_zero-shot_synthesis.ipynb`, section "Sound examples" (summary point 12)

> Annotate the examples, visibly on the page, with the model and code that made them: `chatterbox.tts.ChatterboxTTS` (`ResembleAI/chatterbox`, chatterbox-tts 0.1.7) with the generation settings (`exaggeration=0.5`, `cfg_weight=0.5`). Also link to the function in `generate_sound_examples.py` that made the files (`zeroshot()`).
>
> This would give students a pointer to runnable code for each model. At the moment the details are only in `sounds/README.md` and `generate_sound_examples.py`. The README link on the page downloads the raw Markdown file, and the script is not linked from the pages at all.

**Handled:** `Large-scale_and_zero-shot_synthesis.ipynb`: new column "Model and code" with `chatterbox.tts.ChatterboxTTS`, `ResembleAI/chatterbox` and `exaggeration=0.5, cfg_weight=0.5`; the text gives the version chatterbox-tts 0.1.7; dropdown with `zeroshot()`. The licence link now points to `sounds/README.md` on GitHub (branch `main`), where it is shown as a page instead of downloading. A new Markdown cell after the table links to `generate_sound_examples.py` on GitHub, gives the command for the step, and shows the code of the function in a dropdown (`literalinclude` with `start-at`/`end-before`, so it follows the script). The table outputs were re-executed. The GitHub links only work after the branch is merged into `main`.

## 15. `Synthesis/Expressive_and_controllable_synthesis.ipynb`, section "Control by reference audio" (summary point 12)

> Annotate the examples on this page, visibly in the tables, with the model and code that made them, e.g. SpeechBrain `FastSpeech2` with its `pace` and `pitch_rate` arguments (`speechbrain/tts-fastspeech2-ljspeech`), and Chatterbox with `exaggeration=1.0`. Also link to the functions in `generate_sound_examples.py` that made the files (`control()`, `zeroshot()`).
>
> This would give students a pointer to runnable code for each model. At the moment the details are only in `sounds/README.md` and `generate_sound_examples.py`. The README link on the page downloads the raw Markdown file, and the script is not linked from the pages at all.

**Handled:** `Expressive_and_controllable_synthesis.ipynb`: the Chatterbox table has a column "Model and code" with the settings; the expressive example also used `cfg_weight=0.3`, which the page and `sounds/README.md` did not say before, so both now give it. The FastSpeech 2 table has a column "Code" with the `encode_text` call (`pace`, `pitch_rate`), and the text above it names the SpeechBrain class and models. One dropdown with `control()`; the text says the Chatterbox examples come from `zeroshot()`. The licence link now points to `sounds/README.md` on GitHub (branch `main`), where it is shown as a page instead of downloading. A new Markdown cell after the table links to `generate_sound_examples.py` on GitHub, gives the command for the step, and shows the code of the function in a dropdown (`literalinclude` with `start-at`/`end-before`, so it follows the script). The table outputs were re-executed. The GitHub links only work after the branch is merged into `main`.
