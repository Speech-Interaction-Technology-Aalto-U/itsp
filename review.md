# Review of `speech-synthesis-update`

## Summary of review comments

Reviewer: LJ, 2026-12-11. The comments were written as `Review (LJ)` boxes in the pages (15 boxes in 5 files). Their full text is now in [Synthesis/review_comments.md](Synthesis/review_comments.md), and the boxes have been removed from the pages. This is an overview, grouped by theme. Page names refer to the files in `Synthesis/` unless marked otherwise.

Status (2026-12-22): all 15 comments have been handled. How each was handled is noted under it in `review_comments.md`. Comment 5 (human-likeness) was done by Tom on 2026-12-18. Comments 6, 9, 14 and 15 (sound examples) were done twice in parallel, by Tom and by LJ. The merge kept LJ's version (a column in each table and a dropdown with the code) and took over Tom's note on `pace`.

### Structure and coverage

1. **Organise the acoustic models by type, not by date.** The split between *Neural acoustic models* and *Large-scale and zero-shot synthesis* looks chronological (before and after about 2023). Diffusion and flow-matching acoustic models (Grad-TTS, Matcha-TTS, and F5-TTS / E2 TTS as an architecture) belong on *Neural acoustic models*; the large-scale page could focus on data scale, voice prompts and in-context learning. (*Neural acoustic models*, after "Non-autoregressive models with explicit durations")
2. **Two-stage acoustic models as a general idea.** A first stage gives a coarse, averaged or discrete representation, and a second (often generative) stage adds the detail: Tacotron 2 postnet, Grad-TTS, VALL-E (AR then NAR), Chatterbox, MELLE. Also explain how the stages are trained: separately with teacher forcing (VALL-E, Chatterbox, CosyVoice) or jointly (Grad-TTS, Tacotron 2, MELLE). (*Large-scale…*, after "Hybrid and masked models")
3. **Attention could have its own section.** Tacotron-style single-head cross-attention shows the alignment problem and explains attention itself. Depends on the aims and scope discussion below. (*Neural acoustic models*, "From hidden Markov models to neural networks")
4. **Add conversational AI and LLM speech interfaces** to the applications, as a variant of voice assistants; people use voice interfaces for coding agents. (`Speech_Synthesis.md`, introduction)

### Technical corrections

5. **VALL-E cannot stream.** Its NAR model runs only after the AR model has generated the first codebook for the whole utterance. Qualify the streaming claim (with a delay-pattern, depth-transformer or single-codebook model as the example) or remove it from the VALL-E row of the comparison table. (*Large-scale…*, "Neural codec language models")
6. **Semantic tokens** come from masked token prediction in speech SSL models, not from acoustic decoding; they are "semantic" because context defines meaning, as in statistical NLP. (*Large-scale…*, "Speech as tokens")
7. **Text analysis:** prosody prediction has mostly moved to neural models, but G2P and text normalisation are still useful. (`Speech_Synthesis.md`, "Text analysis")
8. **Evaluation:** modern evaluation tends to ask about human-likeness rather than naturalness. (`Speech_Synthesis.md`, "What makes a good synthesiser?")

### Figures and writing

9. **TTS structure figure:** the codec language model has a voice prompt in the grey box, but no speech as input. (`Speech_Synthesis.md`, "The structure of a TTS system")
10. **History timeline:** consider a warped time axis, as there are more events recently; Tacotron 2 should be centred on its tick. (`Speech_Synthesis.md`, "A short history")
11. **Style:** the first paragraph of *Large-scale and zero-shot synthesis* reads like an AI-written blog post; use more neutral scientific writing.

### Sound examples

12. **Show which model and code made each example**, visibly in the tables: Hugging Face model id (linked), library call (mostly SpeechBrain and Transformers, plus Vocos, pyworld, librosa, Chatterbox), and a link to the function in `generate_sound_examples.py`. This gives students a pointer to runnable code. At the moment the details are only in `sounds/README.md`, whose link downloads the raw Markdown file, and the script is not linked from the pages. (All four pages with sound examples)

### To check before the meeting

- [x] The details on VALL-E, MELLE, Chatterbox and CosyVoice in comments 2 and 5 were written from memory; check them against the papers. MELLE is not yet in `references.bib`. Done: checked against the papers and the Chatterbox code during the revision. Claims about how CosyVoice and Chatterbox are trained were left out, as the sources do not state them. MELLE was added as `meng2024melle`.

# To do

## Review of `speech-synthesis-update` (started 2026-12-11)

- [x] Read the branch in the browser (`jupyter-book start`, http://localhost:3000) and add comments as visible boxes (templates below).

### Comment templates

In a Markdown file (`.md`):

````markdown
```{admonition} Review (LJ)
:class: warning
Comment here.
```
````

In a Markdown cell of a notebook (`.ipynb`), using colon fences:

```markdown
:::{admonition} Review (LJ)
:class: warning
Comment here.
:::
```

The `:class:` line must come straight after the opening line, and the box must be closed with `:::`. Separate the box from the text around it with blank lines. A comment can also go in a new Markdown cell of its own, which is easy to delete later.

### Checklist

- [x] Before meeting the author, list the comments:
  `grep -rn "Review (LJ)" --include="*.md" --include="*.ipynb" .`
- [x] Go through the comments with the author in person.
- [x] Remove all `Review (LJ)` boxes before the branch is merged (the grep above should find nothing). Done: the grep now finds only `review.md` and `Synthesis/review_comments.md`, which quote the template.

## Aims and scope: discuss with Tom

The synthesis chapter (and the book in general) names and places the deep learning methods (attention, GANs, normalising flows, diffusion and flow matching), but it doesn't explain them in depth. The short "Background" boxes say what each method does, not how it works. Readers are pointed to the original papers for the details. As a result, the book works more as an index of methods than as an implementation guide: it would not be possible to implement any of the TTS models from the book alone.

This is not specific to synthesis (checked 2026-12-11), so it is **not** to be fixed in the current speech synthesis update:

- `Modelling/Neural_networks.ipynb` covers MLPs, activations, CNNs and RNNs/LSTMs, but not attention, transformers, GANs, normalising flows or diffusion.
- `Recognition/Speech_Recognition.md` describes end-to-end ASR (CTC, RNN-T, attention-based) in a few paragraphs, without the CTC loss, decoding or the attention mechanism in detail.
- Enhancement mentions deep learning only briefly: the "Machine learning methods" section of `Enhancement/Noise_attenuation.ipynb` and a short GAN section in `Enhancement/Bandwidth_extension_BWE.ipynb`.
- The exception is `Modelling/Self_supervised_learning.md`, which goes into more depth (prediction- and masking-based SSL, wav2vec).

Questions to settle:

- [ ] Is "index with references to the original papers" the intended level, or should the book also teach the methods?
- [ ] If the methods should be taught: in the synthesis chapter, or once in the Modelling chapter (`Modelling/`), with links from the synthesis pages? Attention, GANs and diffusion/flows are also used in enhancement, recognition and coding.
- [ ] Should there be runnable code (small notebooks) for the core ideas, e.g. attention alignment, a toy flow-matching model?
- [ ] Depending on the answer, revisit the review comments on attention (`Synthesis/Neural_acoustic_models.ipynb`) and on the split between the acoustic models and large-scale pages.

## Later revision: human-likeness in the evaluation of synthetic speech

Deferred from the current speech synthesis update (decided 2026-12-16; review comment 5 in `Synthesis/review_comments.md`), but then done by Tom on 2026-12-18 on the same branch.

Human-likeness and naturalness are mostly meant to measure the same thing, but "human-likeness" is the more precise phrasing; the definition of naturalness is vague.

- [x] Search the literature on recent work on evaluating speech synthesis, including the work of Jens Edlund (KTH) and our Nordic Parliament TTS collaboration. Done 2026-12-16: see [review_evaluation_survey.md](review_evaluation_survey.md). Note: the Nord-Parl-TTS preprint is arXiv:2509.17988; it uses a human-likeness CMOS.
- [x] Then revise "What makes a good synthesiser?" and "Evaluating synthetic speech" in `Speech_Synthesis.md`, and possibly `Evaluation/Subjective_quality_evaluation.ipynb`. Done by Tom (commits `3ab40db`, `14876b3`, `eddfe0d`) in `Speech_Synthesis.md`, with new references `girard2026human` and Wagner et al. (SSW10, 2019). `Evaluation/Subjective_quality_evaluation.ipynb` was not changed.
- [x] Should Nord-Parl-TTS be cited in the evaluation section? Decided by LJ, 2026-12-22: no. Its listening test is an example of doing listening tests properly in the way Jens Edlund recommends (human-likeness CMOS against recordings), but evaluation is not the main point of the paper. Citing it alone would add nothing to the present short treatment.
- [ ] Future revision: treat the evaluation of synthetic speech in more depth (e.g. human-likeness tests without rating scales, CMOS against recordings, the practices recommended by Edlund and colleagues). Nord-Parl-TTS can then be cited as an example of a well-designed listening test. Starting point: [review_evaluation_survey.md](review_evaluation_survey.md).

## Wrong labels on the previous/next buttons (fixed on `speech-synthesis-update`, 2026-12-22)

Since the move to Jupyter Book 2 (commit `45c10ea`), the previous/next buttons show the title of the most recent external link in the table of contents as their label, for example "Videokymography (Wikipedia)" on every page from Speech analysis onwards. The theme treats `url:` entries in the `myst.yml` table of contents as section headings.

- [x] Move the 8 external `url:` entries out of the table of contents in `myst.yml` and into "Further reading" lists on their chapter pages. Done: there were 9 entries, as the Crest factor entry has no title, and all of them were removed. The pages `Introduction.md`, `Representations/Representations.md` and `Pre-processing.md` already link to theirs in the text. New "Further reading" sections were added to `Speech_analysis.md` (Voice and speech analysis) and `Analysis/Measurements_for_medical_applications.md` (Electroglottography, Videokymography). The fix was made on this branch, not on a separate branch from `main`.
- [x] Rebuild and check that the labels show the right section names. Done: the navigation has no external entries any more, and the buttons show the neighbouring pages (e.g. "Statistical parametric speech synthesis" and "Neural acoustic models" on *Neural vocoders*). The group label above the buttons is now the book title.

## Build documentation in `Preface/developers.md`

- [ ] Replace `jupyter-book build .`, which looks like the Jupyter Book 1 command, with the Jupyter Book 2 commands: `jupyter-book start` (live preview) and `jupyter-book build --html` (static build into `_build/html`).
- [ ] Say that Node.js is required, and that a plain build does not execute notebooks (`--execute` does).
- [ ] Suggest a minimal environment for building, e.g.
  `conda create -n itsp-book -c conda-forge python=3.12 nodejs`, then `pip install "jupyter-book>=2"`.
