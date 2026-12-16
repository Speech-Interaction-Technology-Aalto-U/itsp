# Literature survey: naturalness vs human-likeness in evaluating synthetic speech

Made on 2026-12-16 by a Claude Code research agent, as background for a later revision of "Evaluating synthetic speech" in `Speech_Synthesis.md` (see the to-do item in [review.md](review.md)). Bibliographic details marked [V] were checked on the primary source (ISCA Archive, arXiv, ITU, Crossref or the paper's first page). Everything else, and all summaries of what papers argue, should be checked before use in the book.

## Summary

- **Naturalness has never been properly defined.** MOS comes from ITU-T P.800, a standard for telephony transmission quality. TTS replaced "quality" with "naturalness" without a definition. The Blizzard Challenges anchored the scale only with "1: Completely Unnatural" to "5: Completely Natural" (Blizzard 2008). Dall et al. (2014) call naturalness "a less defined concept". Kirkland et al. (2023) surveyed 133 Interspeech and SSW papers from 2021–2022: 50.4% said they measured naturalness, 22.6% quality and 16.5% were unclear, and only 2 gave the question put to listeners. Changing only the instruction (quality vs naturalness) changed the scores for some systems.
- **Human-likeness as the precise term goes back to Edlund et al. (2008)**, on spoken dialogue systems: "the term natural is somewhat problematic and rarely defined, but is generally taken to mean something like 'more like human–human interaction'". Wagner et al. (2019, SSW) write "'natural'-sounding, or rather human-like", and Edlund et al. (2024) use "naturalness/human-likeness" as one dimension. Shirali-Shahreza & Penn (2018) call for a reappraisal of "naturalness" as a stand-in for human-like speech.
- **Human-likeness can be tested without a rating scale**: human-vs-machine forced choice (Pandey, Edlund et al. 2023), fooling rates (Varadhan et al. 2025: human-parity claims based on CMOS "often fail under deception testing"), "Audio Turing Test" (Wang et al. 2025), Turing tests of spoken dialogue (Li et al., ICLR 2026), or human-likeness CMOS against recordings (Nord-Parl-TTS, below).
- **Nuance: context and expectations.** Naturalness ratings depend on speaking style and instructions (Dall et al. 2014) and on the framing of the use case; unframed MOS hits a ceiling for modern voices (Edlund et al. 2024). "Like which human, in which situation?" remains open for human-likeness too.
- **Nuance: human-likeness is necessary but not sufficient.** Pandey, Le Maguer & Harte (2025, "What is Naturalness?") place naturalness within human-likeness but argue for *appropriateness* to the context. Woszczyk et al. (2026) find appropriateness varies by domain independently of naturalness.
- **MOS is relative and saturates.** Le Maguer, King & Harte (2024): MOS depends on the other systems in the test. Cooper & Yamagishi (2023): range-equalizing bias. Blizzard 2023 rated *quality* instead of naturalness, added MUSHRA, and warned that no significant MOS difference from natural speech does not mean "indistinguishable". MUSHRA is also biased near the human reference (Varadhan et al., TMLR 2025).
- **Automatic MOS predictors** (UTMOS, VoiceMOS Challenge models) inherit these problems and generalise poorly to unseen systems and domains.

**Verdict (inferred by the agent):** the literature broadly supports the view that naturalness and human-likeness are meant to measure the same thing and that human-likeness is the more precise phrasing, with the nuances above.

## Nord-Parl-TTS (arXiv:2509.17988) [V]

Li, Edlund, Gu, Phan, Juvela, Kurimo: "Nord-Parl-TTS: Finnish and Swedish TTS Dataset from Parliament Speech" (submitted 22 Sep 2025, v2 7 Feb 2026, no venue listed). An open TTS dataset from Nordic parliamentary recordings (about 900 h Finnish, 5 090 h Swedish), built with an adapted Emilia pipeline, with unified evaluation sets. Matcha-TTS and F5-TTS-Base were evaluated with CER, WavLM speaker similarity, a **human-likeness CMOS** ("whether sample A or sample B is more human-like", −3 to +3, against a ground-truth recording) and a speaker-similarity SMOS, with about 20–22 Prolific listeners per language. The paper uses CMOS instead of standard MOS "to avoid perpetuating problematic practices", citing Le Maguer et al. (2024).

## Suggested outline for a revised passage

- **Origins:** MOS comes from telephony (ITU-T P.800); TTS swapped "quality" for an undefined "naturalness".
- **Same goal, more precise term:** naturalness in practice means "sounds like a human"; human-likeness says so and can be tested directly (forced choice, fooling rate, human-likeness CMOS against recordings).
- **Caveats:** style, instructions and framing change ratings; MOS is relative and saturates; "no significant difference" is not "indistinguishable".
- **Beyond human-likeness:** appropriateness to the context.
- **Practice:** report the exact question and scale; prefer comparison or human-vs-machine tests near the ceiling; evaluate in context; treat automatic MOS predictors as approximations.

## Key references

1. ITU-T Rec. P.800 (1996), Methods for subjective determination of transmission quality. https://www.itu.int/rec/T-REC-P.800-199608-I/en [V]
2. Karaiskos, King, Clark & Mayo (2008), The Blizzard Challenge 2008. doi:10.21437/Blizzard.2008-1 [V; pages unverified]
3. Edlund, Gustafson, Heldner & Hjalmarsson (2008), Towards human-like spoken dialogue systems. Speech Communication 50(8–9):630–645. doi:10.1016/j.specom.2008.04.002 [DOI from search result]
4. Dall, Yamagishi & King (2014), Rating naturalness in speech synthesis: the effect of style and expectation. Speech Prosody 2014, 1012–1016. doi:10.21437/SpeechProsody.2014-192 [V]
5. Shirali-Shahreza & Penn (2018), MOS naturalness and the quest for human-like speech. IEEE SLT 2018, 346–352. doi:10.1109/SLT.2018.8639599 [V via Crossref]
6. Wagner, Beskow, Betz, Edlund, Gustafson, Henter, Le Maguer, Malisz, Székely, Tånnander & Voße (2019), Speech synthesis evaluation — state-of-the-art assessment and suggestion for a novel research program. SSW 10, 105–110. doi:10.21437/SSW.2019-19 [V]
7. Kirkland, Mehta, Lameris, Henter, Székely & Gustafson (2023), Stuck in the MOS pit: A critical analysis of MOS test methodology in TTS evaluation. SSW 12, 41–47. doi:10.21437/SSW.2023-7 [V]
8. Pandey, Edlund, Le Maguer & Harte (2023), Listener sensitivity to deviating obstruents in WaveNet. Interspeech 2023, 1080–1084. doi:10.21437/Interspeech.2023-1843 [V]
9. Perrotin, Stephenson, Gerber & Bailly (2023), The Blizzard Challenge 2023. doi:10.21437/Blizzard.2023-1 [V]
10. Le Maguer, King & Harte (2024), The limits of the Mean Opinion Score for speech synthesis evaluation. Computer Speech & Language 84:101577. doi:10.1016/j.csl.2023.101577 [V]
11. Edlund, Tånnander, Le Maguer & Wagner (2024), Assessing the impact of contextual framing on subjective TTS quality. Interspeech 2024, 1205–1209. doi:10.21437/Interspeech.2024-781 [V]
12. Pandey, Le Maguer & Harte (2025), What is Naturalness? SSW 13, 215–221. doi:10.21437/SSW.2025-33 [V]
13. Varadhan, Thomas, M. S., Bhooshan & Khapra (2025), The State Of TTS: A Case Study with Human Fooling Rates. arXiv:2508.04179 (Interspeech 2025 per arXiv; proceedings unverified)
14. Wang et al. (2025), Audio Turing Test: Benchmarking the Human-likeness of Large Language Model-based Text-to-Speech Systems in Chinese. arXiv:2505.11200
15. Woszczyk, Triantafyllopoulos, Miniota, Székely & Schuller (2026), Is Natural Always Appropriate? Investigating Naturalness and Appropriateness Across Different Domains for TTS Evaluation. arXiv:2606.31729 (Interspeech 2026 per arXiv)

Further: Cooper & Yamagishi (2023), range-equalizing bias in MOS, doi:10.21437/Interspeech.2023-1076; Chiang, Huang & Lee (2023), reporting details of subjective TTS evaluation, doi:10.21437/Interspeech.2023-416; VoiceMOS Challenge 2022, arXiv:2203.11389; UTMOS, arXiv:2204.02152; Varadhan et al., Rethinking MUSHRA, arXiv:2411.12719; Cooper, Le Maguer, Klabbers & Yamagishi (2025), Good practices for evaluation of synthesized speech, arXiv:2503.03250; Yang et al., Position: Towards responsible evaluation for text-to-speech, arXiv:2510.06927; Li et al., Human or Machine? A preliminary Turing test for speech-to-speech interaction, arXiv:2602.24080; Székely, Henter, Beskow & Gustafson (2019), Spontaneous conversational speech synthesis from found data, doi:10.21437/Interspeech.2019-2836.

## Caveats from the agent

- The Shirali-Shahreza & Penn abstract wording was seen only on an aggregator page.
- No Gustafson/Székely/Henter paper proposing a human-likeness rating scale was found; their conversational TTS work rates appropriateness and speaker authenticity instead.
- No paper using the exact phrase "TTS is solved" was found; the closest is Woszczyk et al. (2026).
