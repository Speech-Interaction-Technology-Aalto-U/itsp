# Glossary

```{glossary}
A/B test
: A test in which two versions of a product are given to different groups of users, and the users' ratings or behaviour are compared. It shows how a change works in real use. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Absolute category rating (ACR)
: A listening test in which listeners hear one sample at a time and rate it on a five-point scale from "bad" (1) to "excellent" (5). The average rating is the mean opinion score. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Acoustic model
: In speech recognition, the part of the system that estimates how likely the acoustic features are for each speech sound. In speech synthesis, the part that predicts acoustic features from text. See also [Speech recognition](#content:asr).

Activation function
: A non-linear function applied to the output of each unit in a neural network, such as the sigmoid, tanh or ReLU. Without it, a network of many layers would be no more powerful than a single linear layer. See also [Neural networks](#content:nn).

Adaptive codebook
: In CELP coding, a codebook built from the past excitation signal. Copying a segment from one pitch period ago models the periodic part of voiced speech. This is the same as long-term prediction. See also [Code-excited linear prediction](#content:CELP).

Adaptive differential pulse-code modulation (ADPCM)
: A waveform coding method that predicts each sample from the previous ones and quantizes only the prediction error. The step size of the quantizer adapts to the signal level. See also [Waveform](Representations/Waveform.ipynb).

Adaptive filter
: A filter whose coefficients are updated continuously so that its output follows a changing target. Echo cancellers use adaptive filters to follow the changing echo path. See also [Echo cancellation](Enhancement/Echo_cancellation.ipynb).

Algebraic codebook
: In CELP coding, a codebook whose entries consist of a few pulses with amplitude +1 or −1. It models the noise-like part of the excitation, and it can be searched and coded efficiently without storing the codebook. See also [Code-excited linear prediction](#content:CELP).

Algorithmic delay
: The delay that a method causes by its design, for example because it must wait for a full frame of input before it can produce output. It does not include delays caused by computation or transmission. See also [Short-time processing](Representations/Short-time_processing.ipynb) and [Design goals](Transmission/Design_goals.md).

Aliasing
: Distortion that occurs when a signal contains frequencies above half the sampling rate. These frequencies are folded back and appear as lower frequencies. A low-pass filter before sampling prevents aliasing. More generally, aliasing is any overlap of signal components caused by sampling or downsampling. The MDCT, for example, causes aliasing in time, which overlapping frames then cancel. See also [Waveform](#content:samplingrate) and [MDCT](Transmission/MDCT.ipynb).

Allophone
: One of the different phones that realise the same phoneme. Replacing one allophone with another does not change the meaning of a word. See also [Phonemes](#content:phonemes).

Analysis of variance (ANOVA)
: A statistical test of whether the means of three or more groups differ. It generalises the t-test to more than two groups. See also [Analysis of evaluation results](#content:analysisofresults).

Analysis-by-synthesis
: A coding approach in which the encoder tries different parameter values, synthesises the output signal for each, and chooses the values that give the output closest to the original. CELP codecs use this approach. See also [Code-excited linear prediction](#content:CELP).

Anchor
: In a listening test, a sample with known, usually low, quality that is mixed in with the test samples. Anchors help listeners to use the rating scale consistently, and they help to detect unreliable listeners. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Anonymization
: Processing that removes the link between data and the person it describes, such that the person cannot be identified, even when the data is combined with other information. For speech, this usually means changing the voice so that the speaker cannot be recognised. See also [Security and privacy](Security_and_privacy.ipynb).

Arithmetic coding
: An entropy coding method that codes a whole sequence of symbols as a single number in the interval from 0 to 1. It gets closer to the entropy than Huffman coding, because it does not need a whole number of bits per symbol. See also [Entropy coding](Transmission/Entropy_coding.md).

Autocorrelation
: A measure of how similar a signal is to a time-shifted copy of itself, as a function of the shift. Periodic signals have autocorrelation peaks at multiples of the period, which is used to estimate the fundamental frequency. See also [Autocorrelation and autocovariance](#content:xcorr).

Autocovariance
: The autocorrelation of a signal after its mean has been removed. In speech processing, the two terms are often used for the same quantity. See also [Autocorrelation and autocovariance](#content:xcorr).

Automatic speech recognition (ASR)
: The task of converting speech into text. Also called speech-to-text. See also [Speech recognition](#content:asr).

Backchannel
: Speech is an *interaction*, where parties are in a constant communication. Though speakers generally take turns such that only one speaker 'has the turn' and speaks at a time, the other, listening participants actively participate in the interaction by nodding or shaking their heads in agreement or disagreement, or by corresponding interjection such as '*Uh-oh*', '*Yeah*', and '*Huh?*'. See also [Backchannel (linguistics) / Wikipedia](https://en.wikipedia.org/wiki/Backchannel_(linguistics)).

Backpropagation
: The standard method for computing the gradients needed to train a neural network. The error at the output is propagated backwards through the layers with the chain rule. See also [Neural networks](#content:nn).

Bandwidth extension (BWE)
: Methods that estimate the missing high-frequency content of a band-limited signal, for example to turn narrowband telephone speech into wideband speech. In *blind* bandwidth extension, no side information about the missing band is transmitted. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Beamforming
: Combining the signals of several microphones such that sound from a chosen direction is amplified and sound from other directions is attenuated. See also [Multi-channel speech enhancement and beamforming](Enhancement/Multi-channel_speech_enhancement_and_beamforming.ipynb).

Big-O notation
: A notation for how the computation time or memory of an algorithm grows with the size of the input. For example, $O(N^2)$ means that doubling the input size roughly quadruples the time. See also [Other performance measures](#content:otherperformance).

Bitrate
: The number of bits used per second to represent a signal, for example in a codec. Measured in bits per second (b/s or kb/s). See also [Design goals](Transmission/Design_goals.md).

Cepstral mean subtraction (CMS)
: Subtracting the long-term mean of each cepstral coefficient. A fixed linear channel, such as a microphone, adds a constant to the cepstrum, so this removes much of the effect of the channel. *Cepstral mean and variance normalization* (CMVN) also scales each coefficient to unit variance. See also [Speaker recognition and verification](#content:sid).

Cepstrum
: The inverse Fourier transform of the logarithm of the magnitude spectrum. In the cepstrum, the slowly varying spectral envelope and the fine harmonic structure of speech appear in separate places, so they are easy to separate. See also [Mel-frequency cepstral coefficients](#content:melcepstrum).

Coarticulation
: The overlap of articulatory movements of neighbouring speech sounds. Because of coarticulation, every phone is affected by the sounds before and after it. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Codebook
: A set of vectors used in vector quantization. Each input vector is replaced by the index of the nearest codebook vector, and only the index is stored or transmitted. See also [Vector quantization](#content:vq).

Codec
: Short for coder–decoder: a pair of algorithms that compresses a signal into a bitstream (the encoder) and reconstructs the signal from the bitstream (the decoder). See also [Transmission, storage and telecommunication](#content:telecom) and [Code-excited linear prediction](#content:CELP).

Code-excited linear prediction (CELP)
: The basis of most speech codecs. A linear predictor models the spectral envelope, and the excitation is coded with codebooks, chosen by analysis-by-synthesis. Codecs such as AMR, EVS and G.718 are based on CELP. See also [Code-excited linear prediction](#content:CELP).

Comparison category rating (CCR)
: A listening test in which listeners hear two samples and rate how much better or worse the second is, on a scale from −3 to +3. The average rating is the comparison mean opinion score (CMOS). See also [Subjective quality evaluation](#content:subjectiveevaluation).

Computational complexity
: The amount of computation, and sometimes memory, that an algorithm needs. It is often described with Big-O notation, or measured in operations per second. See also [Other performance measures](#content:otherperformance).

Concatenation cost
: In unit-selection synthesis, a measure of how well two units fit together at the point where they are joined, for example how much the pitch and spectrum jump. See also [Concatenative speech synthesis](Synthesis/Concatenative_speech_synthesis.md).

Concatenative speech synthesis
: Speech synthesis in which short pieces of recorded speech, such as diphones or longer units, are selected from a database and joined together. See also [Concatenative speech synthesis](Synthesis/Concatenative_speech_synthesis.md).

Conformance test
: A test that checks that an implementation of a standardised method, such as a speech codec, gives exactly the result required by the standard. It uses fixed test vectors. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Confusion matrix
: A table that shows, for each true class, how often a classifier chose each class. The diagonal shows the correct decisions, and the other entries show which classes are mixed up. See also [Analysis of evaluation results](#content:analysisofresults).

Connectionist temporal classification (CTC)
: A training criterion for sequence models whose output, such as a sequence of letters, is shorter than the input and not aligned with it. The model may output a "blank" symbol, and all alignments that give the correct output are summed. It is widely used in end-to-end speech recognition. See also [Speech recognition](#content:asr).

Consonant
: A speech sound produced with a narrow or complete constriction somewhere in the vocal tract. Consonants are described by their place of articulation, their manner of articulation, and whether they are voiced. See also [Speech production](#content:speechproduction).

Contrastive loss
: A training objective that pushes the representation of a sample towards a related "positive" sample, and away from unrelated "negative" samples. It is used in self-supervised learning, for example in wav2vec 2.0. See also [Self-supervised learning](Modelling/Self_supervised_learning.md).

Convolutional neural network (CNN)
: A neural network whose layers apply the same small filters at every position of the input. CNNs are efficient for inputs with local structure, such as waveforms and spectrograms. See also [Neural networks](#content:nn).

Corpus
: A collection of speech recordings, usually with transcriptions or other annotations, used to train and evaluate methods. Plural: corpora. See also [Speech data](#content:data).

Critically sampled
: A transform is critically sampled if it gives exactly as many coefficients as there are input samples. The MDCT is critically sampled even though its windows overlap, while the STFT with overlapping windows is not. See also [MDCT](Transmission/MDCT.ipynb).

Crowdsourced listening test
: A listening test run online, with listeners recruited through a crowdsourcing platform instead of in a listening laboratory. ITU-T Recommendation P.808 describes how to run such tests. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Data augmentation
: Making a training set larger and more varied by modifying the existing data, for example by adding noise or reverberation, or by changing the speed of the speech. See also [Speech data](#content:data).

Data minimization
: The principle that a system should collect and keep only the data it needs for its purpose. See also [Security and privacy](Security_and_privacy.ipynb).

dBFS
: Decibels relative to full scale: the level of a digital signal relative to the largest value that the digital format can represent. Levels in dBFS are 0 or negative. See also [Signal energy, loudness and decibel](Representations/Signal_energy_loudness_and_decibel.md).

dBov
: Decibels relative to the overload point: the energy of a signal relative to the energy of a square wave with the largest amplitude that the digital format can represent. It is used, for example, to normalise the level of speech in quality tests. See also [Signal energy, loudness and decibel](Representations/Signal_energy_loudness_and_decibel.md).

Decibel (dB)
: A logarithmic unit for ratios of energy or power: $10\log_{10}(P_1/P_0)$. Decibels make large ranges of levels easy to handle, and they are closer to how humans perceive loudness than linear energy. See also [Signal energy, loudness and decibel](Representations/Signal_energy_loudness_and_decibel.md).

Deep neural network (DNN)
: A neural network with several hidden layers. See also [Neural networks](#content:nn).

Degradation category rating (DCR)
: A listening test in which listeners first hear a reference and then the processed sample, and rate how much the sample is degraded on a five-point scale. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Delay-and-sum beamformer
: The simplest beamformer. Each microphone signal is delayed such that sound from the chosen direction arrives at the same time in all channels, and the delayed signals are then added. See also [Multi-channel speech enhancement and beamforming](Enhancement/Multi-channel_speech_enhancement_and_beamforming.ipynb).

Deltas and delta-deltas
: The first and second differences of a feature over time, such as the change of each MFCC from frame to frame. They add information about how the features change to features that describe only a single frame. See also [Deltas and delta-deltas](Representations/Deltas_and_Delta-deltas.md).

Dereverberation
: Speech enhancement that removes or reduces reverberation. See also [Speech enhancement](#content:enhancement).

Diarization error rate (DER)
: The main evaluation measure of speaker diarization: the sum of the durations of missed speech, false alarms and speaker errors, divided by the total duration of speech. See also [Speaker diarization](Recognition/Speaker_Diarization.md).

Differential privacy
: A mathematical definition of privacy. A method is differentially private if its output changes only a little when the data of any one person is added or removed. This is usually achieved by adding carefully chosen noise. See also [Security and privacy](Security_and_privacy.ipynb).

Diphone
: A speech unit that extends from the middle of one phone to the middle of the next. Diphones contain the transition between two sounds, which is hard to model, and are therefore used as units in concatenative synthesis. See also [Concatenative speech synthesis](Synthesis/Concatenative_speech_synthesis.md).

Direction of arrival (DoA)
: The direction from which a sound reaches a microphone array. It can be estimated from the time differences of arrival between microphones. See also [Time-delay of arrival](Enhancement/tdoa.ipynb).

Discrete cosine transform (DCT)
: A transform similar to the discrete Fourier transform, but with real cosine basis functions only. It is used, for example, in the last step of computing MFCCs, and its modified form, the MDCT, is used in audio coding. See also [Short-time processing](Representations/Short-time_processing.ipynb).

Discrete Fourier transform (DFT)
: A transform that represents a finite sequence of samples as a sum of complex sinusoids at equally spaced frequencies. It is usually computed with the fast Fourier transform (FFT). See also [Short-time processing](Representations/Short-time_processing.ipynb).

Disentanglement
: Separating the different kinds of information in speech, such as the content, the speaker identity and the emotion, into separate parts of a representation. It can be used, for example, to remove the speaker identity while keeping the content. See also [Security and privacy](Security_and_privacy.ipynb).

Double-talk
: In echo cancellation, a situation where both the near-end and the far-end speaker talk at the same time. The near-end speech disturbs the estimation of the echo path, so the adaptive filter must be updated with care during double-talk. See also [Echo cancellation](Enhancement/Echo_cancellation.ipynb).

Duration model
: In speech synthesis, a model that predicts how long each speech sound lasts. See also [Statistical parametric speech synthesis](Synthesis/Statistical_parametric_speech_synthesis.md).

Echo cancellation
: Removing the echo that occurs when the sound from a loudspeaker is picked up by a microphone, for example in a hands-free phone call. The echo is estimated with an adaptive filter and subtracted from the microphone signal. See also [Echo cancellation](Enhancement/Echo_cancellation.ipynb).

Echo return loss enhancement (ERLE)
: A measure of how much an echo canceller attenuates the echo: the ratio of the echo energy before and after cancellation, in decibels. See also [Echo cancellation](Enhancement/Echo_cancellation.ipynb).

Electroglottography (EGG)
: A method for measuring the contact of the vocal folds. A weak current is passed between two electrodes on the neck, and the electrical impedance changes as the vocal folds open and close. See also [Measurements for medical applications](Analysis/Measurements_for_medical_applications.md).

End-to-end model
: A model that maps the input directly to the final output with a single neural network, without separately designed parts. For example, an end-to-end speech recogniser maps acoustic features directly to letters or words. See also [Speech recognition](#content:asr).

Enrolment
: The step in which a user's voice is recorded and a model or embedding of their voice is stored, so that the speaker can later be recognised or verified. See also [Speaker recognition and verification](#content:sid).

Entropy
: The smallest average number of bits per symbol with which a source can be coded without loss. It depends on the probabilities of the symbols. See also [Entropy coding](Transmission/Entropy_coding.md).

Entropy coding
: Lossless coding that uses shorter codes for more probable symbols, such that the average number of bits gets close to the entropy. Huffman coding and arithmetic coding are examples. See also [Entropy coding](Transmission/Entropy_coding.md).

Equal error rate (EER)
: The error rate of a detection system, such as speaker verification, at the threshold where the false acceptance rate and the false rejection rate are equal. A lower value is better. See also [Speaker recognition and verification](#content:sid) and [Objective quality evaluation](#content:objectiveevaluation).

Equivalent rectangular bandwidth (ERB)
: A measure of the bandwidth of the auditory filters of the human ear. The ERB scale is a frequency scale in which each step corresponds to one such bandwidth. Like the mel scale, it is approximately linear at low frequencies and logarithmic at high frequencies. See also [Mel-scale](#content:melscale).

Expectation maximization (EM)
: An iterative algorithm for estimating the parameters of models with hidden variables, such as Gaussian mixture models. Each iteration first estimates the hidden variables (expectation) and then updates the parameters (maximization). See also [Vector quantization](#content:vq) and [Gaussian mixture model](#content:gmm).

Expert listener
: A listener trained to detect and describe small differences in quality. Expert listeners are used, for example, in MUSHRA tests. See also [Subjective quality evaluation](#content:subjectiveevaluation).

False acceptance and false rejection
: The two types of error in verification. A false acceptance accepts an impostor, and a false rejection rejects the true user. Moving the decision threshold reduces one type of error and increases the other. See also [Speaker recognition and verification](#content:sid).

Federated learning
: A way of training a model on data that stays on the users' devices. The devices send only updates of the model to a server, not the data itself. See also [Security and privacy](Security_and_privacy.ipynb).

Filled pause
: A hesitation sound such as "uhm" or "er", with which a speaker fills a pause while planning what to say. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Filterbank
: A set of band-pass filters that splits a signal into frequency bands. In feature extraction, a mel filterbank combines the bins of a spectrum into bands spaced on the mel scale. See also [Mel-frequency cepstral coefficients](#content:mfcc).

Forced alignment
: Finding the time boundaries of the words and phones in a recording when the transcription is known, usually with a speech recogniser. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Forensic speaker recognition
: Comparing voice recordings for use in criminal investigations and as evidence in court, for example to assess whether a recording of an unknown speaker comes from a suspect. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb).

Formants
: The vocal tract has acoustic resonances, which emphasise some frequency ranges while attenuating others. Such high-energy regions of the spectrum are known as formants. They are important in speech since their location in frequency (and amplitude) uniquely identify vowels. By changing the shape of the vocal tract, we can change the location of those resonances and formants, to choose the vowel we want to utter. See also [Acoustic properties of speech signals](#content:acoustic-properties) and [Formant / Wikipedia](https://en.wikipedia.org/wiki/Formant).

Frame
: A short segment of a signal, typically 20 to 30 ms long, that is analysed or processed as one unit. Within a frame, speech is assumed to be approximately stationary. Consecutive frames usually overlap. See also [Windowing](#content:windowing) and [Short-time analysis](Representations/Short-time_analysis.ipynb).

Frequency masking
: The effect that a loud sound makes quieter sounds at nearby frequencies inaudible. Codecs use masking to hide quantization noise where it cannot be heard. See also [Perceptual modelling in speech and audio coding](Transmission/Perceptual_modelling_in_speech_and_audio_coding.md).

Fricative
: A consonant produced by forcing air through a narrow constriction, which creates turbulent, noise-like sound, such as /s/, /f/ and /ʃ/. See also [Speech production](#content:speechproduction).

Fullband
: Audio that covers the whole range of human hearing, up to about 20 kHz, usually sampled at 48 kHz. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Functionals
: Statistics, such as the mean, variance, minimum and maximum, computed over the values of a low-level descriptor within an utterance. They turn a sequence of frame-wise features into a fixed-length feature vector. See also [Paralinguistic speech processing](Recognition/Paralinguistic_speech_processing.md).

Fundamental frequency (F0)
: The vocal folds can oscillate when air flows through them and when they are appropriately tensioned. The frequency of such oscillation is known as the fundamental frequency, often abbreviated as $F_0$, and it is perceived as the pitch of a speech sound. See also [Fundamental frequency](#content:f0), [Acoustic properties of speech signals](#content:acoustic-properties) and [Voice frequency / Wikipedia](https://en.wikipedia.org/wiki/Voice_frequency).

Gated recurrent unit (GRU)
: A type of recurrent neural network unit, similar to but simpler than the LSTM. Gates control how much of the previous state is kept. See also [Neural networks](#content:nn).

Gaussian mixture model (GMM)
: A probability distribution modelled as a weighted sum of Gaussian (normal) distributions. With enough components, it can approximate almost any distribution. See also [Gaussian mixture model](#content:gmm).

Generalized cross-correlation (GCC)
: A method for estimating the time delay between two microphone signals from the peak of their weighted cross-correlation. With phase transform weighting (GCC-PHAT), only the phase of the cross-spectrum is used, which makes the peak sharper. See also [Time-delay of arrival](Enhancement/tdoa.ipynb).

Generative adversarial network (GAN)
: A pair of neural networks trained against each other. A generator produces samples, and a discriminator tries to tell them apart from real data. GANs are used, for example, in vocoders and bandwidth extension. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Glottal excitation
: The airflow through the glottis, which is the source of voiced speech. The vocal tract then shapes the spectrum of this excitation. See also [Speech production](#content:speechproduction).

Glottal inverse filtering (GIF)
: Estimating the glottal excitation from a speech recording by removing the effects of the vocal tract and the lip radiation. See also [Measurements for medical applications](Analysis/Measurements_for_medical_applications.md) and [Linear prediction](#content:linearprediction).

Glottis
: The opening between the vocal folds. See also [Speech production](#content:speechproduction).

Goodhart's law
: "When a measure becomes a target, it stops being a good measure." In speech processing, a method tuned for a long time against one objective metric can learn to please the metric instead of the listener. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Griffin–Lim algorithm
: An iterative algorithm that estimates a phase for a magnitude spectrogram, so that a waveform can be reconstructed when only the magnitude is known. See also [Griffin–Lim](Modelling/griffinlim.ipynb).

Harmonics
: The frequency components of a periodic signal at integer multiples of its fundamental frequency. In the spectrum of voiced speech, they appear as a comb of equally spaced peaks. See also [Short-time analysis](Representations/Short-time_analysis.ipynb).

Hidden Markov model (HMM)
: A statistical model of a sequence, in which a hidden state changes over time according to transition probabilities, and each state produces observations from its own distribution. HMMs were the main model in speech recognition and parametric synthesis before neural networks. See also [Speech recognition](#content:asr).

Hidden reference
: In a listening test, a copy of the reference signal that is mixed in with the test samples without the listener knowing. A good listener should rate it as having the best quality. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Homomorphic encryption
: Encryption that allows computations on encrypted data. A server can, for example, process encrypted speech without being able to hear it. See also [Security and privacy](Security_and_privacy.ipynb).

Huffman coding
: An entropy coding method that gives each symbol a code word of a whole number of bits, with shorter code words for more probable symbols. See also [Entropy coding](Transmission/Entropy_coding.md).

Hysteresis
: In voice activity detection, a rule that keeps the decision "speech" for a while after the speech seems to have ended, so that quiet word endings are not cut off. See also [Voice activity detection](#content:vad).

Intelligibility
: How well a listener can understand what is said, usually measured as the proportion of words or sounds that listeners identify correctly. Speech can be intelligible but have poor quality. See also [Subjective quality evaluation](#content:subjectiveevaluation).

International Phonetic Alphabet (IPA)
: A standard set of symbols for writing down the sounds of all spoken languages, one symbol for each distinct sound. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Intonation
: The variation of pitch over a phrase or sentence. It signals, for example, whether a sentence is a question, which words are important, and the attitude of the speaker. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

i-vector
: A fixed-length vector that describes the speaker and channel of an utterance. It is estimated with a factor analysis model built on a GMM universal background model. i-vectors were the standard speaker representation before neural speaker embeddings. See also [Speaker recognition and verification](#content:sid).

Jitter
: Small cycle-to-cycle variation in the length of the fundamental period of voiced speech. Large jitter can be a sign of a voice disorder. See also [Jitter and shimmer](Representations/Jitter_and_shimmer.md).

Keyword spotting
: Detecting when given words or phrases are spoken in a stream of speech, without recognising everything else that is said. See also [Wake-word and keyword spotting](Recognition/Wake-word_and_keyword_spotting.md).

k-means
: A clustering algorithm that alternates between assigning each data point to the nearest cluster centre and moving each centre to the mean of its points. It is the standard way to train a vector quantization codebook. See also [Vector quantization](#content:vq).

Language model
: A model that gives the probability of a sequence of words, or predicts the next word. In speech recognition, it helps to choose between word sequences that sound alike. See also [Speech recognition](#content:asr).

Levinson–Durbin recursion
: An efficient algorithm for solving the normal equations of linear prediction. It uses the Toeplitz structure of the autocorrelation matrix and needs $O(M^2)$ operations for a predictor of order $M$. See also [Linear prediction](#content:linearprediction).

Likelihood ratio (LR)
: In forensic speaker recognition, the ratio of the probability of the evidence if the two recordings come from the same speaker, to its probability if they come from different speakers. A value above one supports the same-speaker hypothesis. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb).

Liljencrants–Fant (LF) model
: A widely used model of the shape of the glottal airflow derivative during one period, described by a few parameters. See also [Speech production](#content:speechproduction).

Line spectral frequencies (LSF)
: An alternative representation of the coefficients of a linear predictor, as a set of frequencies. LSFs are robust to quantization and are therefore used to transmit the predictor in speech codecs. See also [Linear prediction](#content:linearprediction) and [Vector quantization](#content:vq).

Linear prediction (LP)
: A model that predicts each sample of a signal as a weighted sum of the previous samples. For speech, the predictor describes the spectral envelope, which is mostly due to the vocal tract. Also called linear predictive coding (LPC). See also [Linear prediction](#content:linearprediction).

Linear regression
: Estimating a linear relationship between input and output variables, usually by minimising the mean square error. See also [Linear regression](Modelling/Linear_regression.ipynb).

Listening effort
: How much mental effort it takes a listener to understand speech. Effort can be high even when the speech is fully intelligible, for example in noise. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Log-likelihood-ratio cost (Cllr)
: An evaluation measure for systems that output likelihood ratios. It penalises both poor separation of same-speaker and different-speaker comparisons and badly calibrated values. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb).

Log-spectral distance (LSD)
: An objective measure of the difference between two spectra: the root mean square difference of their logarithmic magnitudes, averaged over frames. It is used, for example, to evaluate bandwidth extension. See also [Objective quality evaluation](#content:objectiveevaluation).

Long short-term memory (LSTM)
: A type of recurrent neural network unit with gates that control what is stored, forgotten and output. It can learn dependencies over long time spans, which simple recurrent networks cannot because of vanishing gradients. See also [Neural networks](#content:nn).

Long-term prediction (LTP)
: Predicting the current part of a signal from the part one pitch period earlier. It models the periodicity of voiced speech, while short-term linear prediction models the spectral envelope. See also [Code-excited linear prediction](#content:CELP).

Low-level descriptor (LLD)
: A feature computed for each short frame of speech, such as energy, F0 or MFCCs. In paralinguistic analysis, functionals are then computed over the LLDs of an utterance. See also [Paralinguistic speech processing](Recognition/Paralinguistic_speech_processing.md).

Mean opinion score (MOS)
: The average of the ratings that listeners give in a listening test, usually on a scale from 1 (bad) to 5 (excellent). It is the most common measure of perceived quality. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Mel scale
: A perceptual frequency scale on which equal distances sound like equal differences in pitch. It is approximately linear below 1 kHz and logarithmic above. See also [Mel-scale](#content:melscale).

Mel-frequency cepstral coefficients (MFCC)
: A widely used feature representation of speech. The power spectrum is combined into bands on the mel scale, the logarithm is taken, and a discrete cosine transform is applied. The first coefficients describe the spectral envelope. See also [Mel-frequency cepstral coefficients](#content:mfcc).

Microphone array
: A set of microphones at known positions, whose signals are processed together, for example for beamforming or to locate a sound source. See also [Multi-channel speech enhancement and beamforming](Enhancement/Multi-channel_speech_enhancement_and_beamforming.ipynb).

Minimal pair
: Two words that differ in only one sound, such as "cat" and "bat". Minimal pairs show that the two sounds are different phonemes. See also [Phonemes](#content:phonemes).

Minimum mean square error (MMSE)
: An estimate that minimises the expected squared difference between the estimate and the true value. Many classical estimators, such as the Wiener filter, are MMSE estimators. See also [Linear regression](Modelling/Linear_regression.ipynb).

Minimum statistics
: A method for estimating the noise spectrum from noisy speech. In each frequency band, the minimum of the smoothed power over a window of about a second or more is used as the noise estimate, because even during speech, each band contains pauses with noise only. See also [Noise attenuation](#content:noiseattenuation).

Mode collapse
: A failure of GAN training in which the generator produces only a few kinds of output, instead of the full variety of the training data. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Modified discrete cosine transform (MDCT)
: A lapped transform with 50 % overlapping windows that is still critically sampled. The aliasing of each frame is cancelled by the neighbouring frames (time-domain aliasing cancellation, TDAC). It is the main transform in audio codecs. See also [MDCT](Transmission/MDCT.ipynb).

Morpheme
: The smallest unit of language that carries meaning, such as "cat", or the plural ending "-s" in "cats". See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Mu-law (µ-law)
: A logarithmic quantization rule used in telephony, for example in the G.711 standard. It gives small amplitudes finer quantization steps than large ones, which matches the level distribution of speech and human hearing. See also [Waveform](Representations/Waveform.ipynb).

MUSHRA
: MUltiple Stimuli with Hidden Reference and Anchor (ITU-R BS.1534): a listening test for expert listeners in which several versions of the same sample are rated side by side on a scale from 0 to 100, together with a hidden reference and anchors. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Musical noise
: An artefact of noise attenuation that sounds like random, short tones. It arises when spectral components of the residual noise are switched on and off at random from frame to frame. See also [Noise attenuation](#content:noiseattenuation).

Naïve listener
: A listener without special training in evaluating sound quality. Tests with naïve listeners describe how ordinary users perceive the quality. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Narrowband
: Speech limited to roughly 300 to 3400 Hz, sampled at 8 kHz, as in traditional telephone networks. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Nasal
: A speech sound produced with the velum lowered, so that air flows through the nose, such as /m/ and /n/. The nasal cavity adds resonances and anti-resonances to the spectrum. See also [Speech production](#content:speechproduction).

Naturalness
: How much synthetic or processed speech sounds like natural human speech. It is a common criterion in the evaluation of speech synthesis. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Neural audio codec
: A codec in which neural networks encode the signal into a sequence of discrete codes, usually with residual vector quantization, and decode it back into a waveform. Examples are SoundStream, EnCodec and Lyra. See also [Code-excited linear prediction](#content:CELP).

Neural network
: A model built from many simple units arranged in layers. Each unit computes a weighted sum of its inputs followed by an activation function. The weights are learned from data. See also [Neural networks](#content:nn).

Noise attenuation
: Speech enhancement that reduces background noise in a speech signal. Also called noise suppression or noise reduction. See also [Noise attenuation](#content:noiseattenuation).

Noise filling
: Adding a low level of noise to spectral components that would otherwise be set to zero. In noise attenuation, it reduces musical noise. In codecs, it hides spectral holes left by coarse quantization. See also [Noise attenuation](#content:noiseattenuation).

Noise gate
: The simplest noise attenuation method: the signal is muted whenever its level is below a threshold. See also [Noise attenuation](#content:noiseattenuation).

Non-intrusive metric
: An objective quality metric that estimates quality from the processed signal alone, without a clean reference signal. Also called a no-reference or single-ended metric. Intrusive metrics, such as PESQ and POLQA, need the reference. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Non-negative matrix factorization (NMF)
: Approximating a matrix with non-negative entries, such as a magnitude spectrogram, as the product of two smaller non-negative matrices. For spectrograms, one matrix contains spectral patterns and the other their activations over time. See also [Non-negative matrix and tensor factorization](Modelling/Non-negative_Matrix_and_Tensor_Factorization.md).

Normalized least mean squares (NLMS)
: A simple adaptive filtering algorithm. After each sample, it changes the filter coefficients a small step in the direction that reduces the error, with the step scaled by the input energy. It is widely used in echo cancellation. See also [Echo cancellation](Enhancement/Echo_cancellation.ipynb).

Nyquist frequency
: Half the sampling rate. A sampled signal can represent only frequencies below the Nyquist frequency, and higher frequencies cause aliasing. See also [Waveform](#content:samplingrate).

Objective test
: An evaluation methodology based on a computational algorithm. See also [Objective quality evaluation](#content:objectiveevaluation).

Octave error
: An error in fundamental frequency estimation in which the estimate is half or double the true value. See also [Fundamental frequency](#content:f0).

Out-of-vocabulary (OOV) word
: A word that is not in the vocabulary of a speech recogniser, and which it therefore cannot recognise correctly. See also [Speech recognition](#content:asr).

Overfitting
: When a model learns the details and noise of its training data so closely that it performs poorly on new data. See also [Self-supervised learning](Modelling/Self_supervised_learning.md) and [Speech data](#content:data).

Overlap-add
: A method for processing a signal frame by frame. The signal is split into overlapping windowed frames, each frame is processed, and the processed frames are added back together. With suitable windows, the signal is perfectly reconstructed when there is no processing. See also [Windowing](#content:windowing).

Paralinguistic speech processing (PSP)
: The analysis of information in speech other than the words, such as the age, gender, emotion, health or sleepiness of the speaker. See also [Paralinguistic speech processing](Recognition/Paralinguistic_speech_processing.md).

Perceptual model
: A model which simulates human perception. Typically used as a quality evaluation method, to judge how important different characteristics of a signal are for a human.

Perfect reconstruction
: The property of a processing chain that it returns exactly the original signal when no modification is made, for example when overlap-add windows fulfil the right condition. See also [Windowing](#content:windowing).

PESQ
: Perceptual Evaluation of Speech Quality (ITU-T P.862): an objective method that predicts the mean opinion score of a degraded speech signal by comparing it with the clean reference. It has been replaced by POLQA. See also [Objective quality evaluation](#content:objectiveevaluation).

Phonation
: The physiological process of producing a speech sound is referred to as phonation. In some areas, phonation is limited to voiced sounds or just those sounds with some sort of oscillation. See also [Phonation / Wikipedia](https://en.wikipedia.org/wiki/Phonation).

Phone
: Phones are the elementary units of speech, associated with articulatory gestures responsible for producing them and with acoustic cues that make them distinct from other phones. See also [Phones](#content:phones) and [Phone (phonetics) / Wikipedia](https://en.wikipedia.org/wiki/Phone_(phonetics)).

Phoneme
: Phonemes are defined in terms of their meaning contrasting function: two different phones of a language are also different phonemes, if they can change the meaning of a word. See also [Phonemes](#content:phonemes) and [Phoneme / Wikipedia](https://en.wikipedia.org/wiki/Phoneme).

Pitch
: The perceived height of a sound. For speech, it mainly depends on the fundamental frequency, and the two terms are often used for the same thing. See also [Fundamental frequency](#content:f0).

Pitch tracking
: Estimating the fundamental frequency of speech frame by frame, such that the result is a smooth and consistent pitch contour over time. See also [Fundamental frequency](#content:f0).

Pitch-synchronous overlap-add (PSOLA)
: A method for changing the pitch and duration of speech. The signal is cut into windowed segments, one for each pitch period, and the segments are moved closer together or further apart, repeated or removed, and added back together. See also [PSOLA](Representations/Pitch-Synchoronous_Overlap-Add_PSOLA.ipynb).

Plosive
: A consonant produced by closing the vocal tract completely, building up air pressure behind the closure, and then releasing it in a short burst, such as /p/, /t/ and /k/. Also called a stop. See also [Speech production](#content:speechproduction).

POLQA
: Perceptual Objective Listening Quality Assessment (ITU-T P.863): the successor of PESQ, which predicts the mean opinion score of speech, also for wideband and super-wideband signals. See also [Objective quality evaluation](#content:objectiveevaluation).

Pool adjacent violators (PAV)
: An algorithm for monotonic (isotonic) regression. In forensic speaker recognition, it is used to find the best monotonic mapping from scores to likelihood ratios. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb).

Prediction residual
: The difference between a signal and its prediction, for example the output of the inverse filter of a linear predictor. For speech, it approximates the glottal excitation. See also [Linear prediction](#content:linearprediction).

Pre-emphasis
: A simple first-order high-pass filter applied to speech before analysis. Speech has more energy at low than at high frequencies, and pre-emphasis evens out this tilt. See also [Pre-emphasis](Preprocessing/Pre-emphasis.md).

Princen–Bradley condition
: The condition that a window must fulfil for perfect reconstruction when the same window is applied both before and after processing with 50 % overlap: the squares of the overlapping parts must add up to one. See also [Windowing](#content:windowing).

Prior and posterior odds
: In the likelihood ratio framework, the odds of the hypotheses before (prior) and after (posterior) the speech evidence is taken into account. The posterior odds are the prior odds multiplied by the likelihood ratio. The prior odds are for the court to decide, not the forensic expert. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb).

Privacy by design and by default
: Principles of data protection: privacy is taken into account from the start of the design of a system, and the most privacy-friendly settings are used unless the user chooses otherwise. See also [Security and privacy](Security_and_privacy.ipynb).

Probabilistic linear discriminant analysis (PLDA)
: A generative model that splits the variation of speaker embeddings, such as i-vectors or x-vectors, into variation between speakers and within speakers. It is used to score whether two embeddings come from the same speaker. See also [Speaker recognition and verification](#content:sid).

Prosody
: The properties of speech that extend over more than one speech sound, such as intonation, stress, rhythm and speaking rate. Also called suprasegmental properties. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Pseudonymization
: Replacing information that identifies a person with a pseudonym, such that the data can be linked to the person again only with separately kept additional information. Unlike anonymized data, pseudonymized data is still personal data. See also [Security and privacy](Security_and_privacy.ipynb).

Pulse-code modulation (PCM)
: The basic digital representation of a waveform: the signal is sampled at regular intervals, and each sample is quantized to one of a fixed set of levels. See also [Waveform](Representations/Waveform.ipynb).

Purpose binding
: The principle that personal data may be used only for the purpose for which it was collected. Also called purpose limitation. See also [Security and privacy](Security_and_privacy.ipynb).

Quantization
: Replacing a continuous value with the nearest value from a finite set, so that it can be represented with a finite number of bits. The difference between the original and the quantized value is the quantization noise. See also [Waveform](Representations/Waveform.ipynb).

Receiver operating characteristic (ROC)
: A curve that shows the trade-off between the true positive rate and the false positive rate of a detector over all values of its decision threshold. See also [Objective quality evaluation](#content:objectiveevaluation).

Recurrent neural network (RNN)
: A neural network that processes a sequence one step at a time and keeps an internal state, which carries information from earlier steps to later ones. See also [Neural networks](#content:nn).

Regression test
: An automatic test, run for example every night, that checks that changes to a system have not broken something that used to work. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Representation collapse
: A failure of self-supervised training in which the model maps all inputs to the same, or nearly the same, representation. This trivially solves some training objectives, but the representation contains no information. See also [Self-supervised learning](Modelling/Self_supervised_learning.md).

Residual vector quantization (RVQ)
: Vector quantization in several stages. Each stage quantizes the error left by the previous stages, so that each additional codebook improves the accuracy. It is used in neural audio codecs. See also [Code-excited linear prediction](#content:CELP).

Reverberation
: The sound that reaches a listener through reflections from the walls and other surfaces of a room, after the direct sound. Strong reverberation makes speech less clear. See also [Speech enhancement](#content:enhancement).

RNN transducer (RNN-T)
: An end-to-end speech recognition model that combines an acoustic encoder with a prediction network over the previous output symbols. It can output text while the speech is still coming in, so it is well suited to streaming recognition. See also [Speech recognition](#content:asr).

Room impulse response (RIR)
: The sound pressure at a point in a room in response to a short impulse at another point. It describes all the paths, direct and reflected, through which sound travels from the source to the receiver. See also [Echo cancellation](Enhancement/Echo_cancellation.ipynb).

Sampling rate
: The frequency at which the time-domain signal is sampled (measured). See also [Waveform/Sampling rate](#content:samplingrate).

Scale-invariant signal-to-distortion ratio (SI-SDR)
: An objective measure similar to the SNR, in which the reference is first scaled to best match the estimate, so that the measure does not depend on the overall level of the estimate. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Score calibration
: Mapping the raw scores of a recognition system to values with a clear probabilistic meaning, such as likelihood ratios. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb).

Self-supervised learning (SSL)
: Learning representations from data without labels, by training a model to solve a task built from the data itself, for example to predict masked or future parts of the signal. The learned representations are then used for other, downstream tasks. See also [Self-supervised learning](Modelling/Self_supervised_learning.md).

Shimmer
: Small cycle-to-cycle variation in the amplitude of voiced speech. Like jitter, it is used in the analysis of voice disorders. See also [Jitter and shimmer](Representations/Jitter_and_shimmer.md).

Short-time Fourier transform (STFT)
: A time-frequency representation obtained by splitting a signal into short, overlapping, windowed frames and computing the discrete Fourier transform of each frame. See also [Spectrogram and the STFT](Representations/Spectrogram_and_the_STFT.ipynb).

Signal-to-noise ratio (SNR)
: The ratio of the energy of the desired signal to the energy of the noise, usually given in decibels. See also [Objective quality evaluation](#content:objectiveevaluation).

Source model
: A model of how a signal is produced, for example a model of speech production. Source models describe which signals are likely. See also [Source modelling and perceptual modelling](Modelling/Source_modelling_and_perceptual_modelling.md).

Source separation
: Separating a mixture of sounds into its components, for example the speech of two people who talk at the same time. See also [Speech enhancement](#content:enhancement).

Source-filter model
: A simple model of speech production. A source, the vibrating vocal folds or turbulence at a constriction, produces a sound, and the vocal tract acts as a filter that shapes its spectrum with its resonances. See also [Speech production](#content:speechproduction).

Speaker diarization
: Determining "who spoke when" in a recording with several speakers. The recording is split into segments, and segments by the same speaker get the same label. See also [Speaker diarization](Recognition/Speaker_Diarization.md).

Speaker embedding
: A fixed-length vector that describes the voice of a speaker, computed from a recording by a neural network trained for speaker recognition. x-vectors are one example. See also [Speaker recognition and verification](#content:sid).

Speaker identification
: Determining which of a set of known speakers is speaking. See also [Speaker recognition and verification](#content:sid).

Speaker verification
: Deciding whether a speaker is who they claim to be, by comparing their voice with the voice recorded at enrolment. See also [Speaker recognition and verification](#content:sid).

Spectral envelope
: The smooth shape of the spectrum, without the fine structure of the harmonics. For speech, it is mainly due to the resonances of the vocal tract, and its peaks are the formants. See also [Acoustic properties of speech signals](#content:acoustic-properties).

Spectral subtraction
: A noise attenuation method that subtracts an estimate of the noise power spectrum from the power spectrum of the noisy speech, frame by frame. Negative values are set to zero or to a small floor. See also [Noise attenuation](#content:noiseattenuation).

Spectrogram
: A picture of how the spectrum of a signal changes over time. Time is on the horizontal axis, frequency on the vertical axis, and the colour shows the energy, usually in decibels. It is computed with the short-time Fourier transform. See also [Spectrogram and the STFT](Representations/Spectrogram_and_the_STFT.ipynb).

Speech enhancement
: Methods that improve the quality or intelligibility of a speech signal, for example by removing noise, echo or reverberation. See also [Speech enhancement](#content:enhancement).

Speech presence probability
: The probability that a frame, or a time-frequency bin, contains speech. It is a continuous alternative to the hard decision of a voice activity detector. See also [Voice activity detection](#content:vad).

Statistical parametric speech synthesis (SPSS)
: Speech synthesis in which a statistical model, such as an HMM or a neural network, predicts the parameters of a vocoder from text, and the vocoder generates the waveform. See also [Statistical parametric speech synthesis](Synthesis/Statistical_parametric_speech_synthesis.md).

Stress
: Extra prominence on a syllable or word, produced by changes in pitch, loudness and duration. Word stress falls on a given syllable of a word, while sentence stress marks the most important words. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Student's t-test
: A statistical test of whether the means of two groups differ more than can be explained by chance. See also [Analysis of evaluation results](#content:analysisofresults).

Subjective test
: An evaluation methodology where a human subject rates a characteristic of a system or signal. See also [Subjective quality evaluation](#content:subjectiveevaluation).

Suprasegmental
: Describes properties of speech that span more than one phone, such as intonation, stress and rhythm. See also Prosody and [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Syllable
: A unit of speech organised around a nucleus, usually a vowel, with optional consonants before it (the onset) and after it (the coda). See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Target cost
: In unit-selection synthesis, a measure of how well a candidate unit from the database matches the desired unit, for example in its phonetic context and prosody. See also [Concatenative speech synthesis](Synthesis/Concatenative_speech_synthesis.md).

Temporal masking
: The effect that a loud sound makes quieter sounds just before or after it inaudible. See also [Perceptual modelling in speech and audio coding](Transmission/Perceptual_modelling_in_speech_and_audio_coding.md).

Test vector
: A fixed input file together with the exact output that a correct implementation of a standard must produce. See also [Evaluation in the product life-cycle](Evaluation/Evaluation_in_the_product_life-cycle.md).

Text analysis
: The first stage of a speech synthesiser, which turns text into a sequence of phonemes with prosodic information. It includes text normalization, which writes out numbers, abbreviations and symbols as words. See also [Speech synthesis](#content:synthesis).

Text-to-speech (TTS)
: Speech synthesis from text input. See also [Speech synthesis](#content:synthesis).

Time-delay of arrival (TDoA)
: The difference in the time at which a sound reaches two microphones. It depends on the direction of the source and is used to estimate the direction of arrival. Also called time difference of arrival. See also [Time-delay of arrival](Enhancement/tdoa.ipynb).

Toeplitz matrix
: A matrix in which each diagonal is constant. The autocorrelation matrix of a stationary signal is Toeplitz, which allows fast solutions such as the Levinson–Durbin recursion. See also [Linear prediction](#content:linearprediction).

Tone language
: A language in which the pitch pattern of a syllable can change the meaning of a word, such as Mandarin Chinese. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Transcription
: A written record of speech. An orthographic transcription uses the normal spelling of the words. A phonetic transcription records the sounds with symbols such as the IPA, either in detail (narrow) or only at the level of phonemes (broad). See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Transformer
: A neural network architecture built on attention, in which each element of a sequence can directly use information from all other elements. Transformers are used in most current large models for speech and text. See also [Self-supervised learning](Modelling/Self_supervised_learning.md).

Turn-taking
: Humans are generally able to follow only one speech message at a time. In a dialogue, it is therefore important that only one person is speaking at a time. The organization of a dialogue to agree on who 'has the turn' and is currently 'in turn' to speak, is known as turn-taking. See also [Turn taking / Wikipedia](https://en.wikipedia.org/wiki/Turn-taking).

Unit selection
: A form of concatenative synthesis that chooses, for each part of the utterance, the best unit from a large database of recorded speech, by minimising the sum of target costs and concatenation costs. See also [Concatenative speech synthesis](Synthesis/Concatenative_speech_synthesis.md).

Universal background model (UBM)
: A Gaussian mixture model trained on speech from many speakers, which describes speech in general. Speaker models are adapted from it, and it is the basis for computing i-vectors. See also [Speaker recognition and verification](#content:sid).

Unvoiced sound
: A speech sound produced without vibration of the vocal folds, such as /s/ or /p/. Its source is turbulent noise or a burst. See also [Speech production](#content:speechproduction).

Utterance
: A stretch of speech, usually bounded by pauses, such as a sentence or a phrase spoken by one speaker. See also [Linguistic structure of speech](Introduction/Linguistic_structure_of_speech.md).

Vanishing gradient
: A problem in training deep or recurrent neural networks: the gradients become very small as they are propagated back through many layers or time steps, so the early layers learn very slowly. See also [Neural networks](#content:nn).

Vector quantization (VQ)
: Quantizing a whole vector at once by replacing it with the nearest vector in a codebook. It is more efficient than quantizing each element separately. See also [Vector quantization](#content:vq).

Viterbi algorithm
: A dynamic programming algorithm that finds the most likely sequence of hidden states in a hidden Markov model. It is used, for example, in speech recognition, in forced alignment, in pitch tracking and in unit-selection synthesis. See also [Fundamental frequency](#content:f0) and [Concatenative speech synthesis](Synthesis/Concatenative_speech_synthesis.md).

Vocal folds
: Two folds of tissue in the larynx that can vibrate when air flows between them. Their vibration is the sound source of voiced speech. Also called vocal cords. See also [Speech production](#content:speechproduction).

Vocal tract
: The air passages from the larynx to the lips and nostrils: the pharynx, the mouth and the nasal cavity. Its shape determines the resonances, or formants, of speech. See also [Speech production](#content:speechproduction).

Vocoder
: A method that represents speech with a small set of parameters, such as the spectral envelope and F0, and synthesises speech from them. Neural vocoders generate a waveform from features such as a mel spectrogram. See also [Vocoder](#content:vocoder).

Voice activity detection (VAD)
: Deciding for each frame of a signal whether it contains speech. It is used, for example, to save bits or power in codecs and to estimate noise during speech pauses. See also [Voice activity detection](#content:vad).

Voiced sound
: A speech sound produced with vibrating vocal folds, such as vowels and /m/. Voiced sounds are nearly periodic and have a fundamental frequency. See also [Speech production](#content:speechproduction).

Vowel
: A speech sound produced with an open vocal tract, without a narrow constriction. Vowels are distinguished by the positions of the tongue and lips, which determine the formants. See also [Speech production](#content:speechproduction).

Wake word
: A word or phrase, such as the name of a voice assistant, that a device listens for continuously and that activates the device. See also [Wake-word and keyword spotting](Recognition/Wake-word_and_keyword_spotting.md).

wav2vec 2.0
: A self-supervised model that learns speech representations from raw waveforms. Parts of the input are masked, and the model is trained with a contrastive loss to identify the correct quantized representation of each masked part. See also [Self-supervised learning](Modelling/Self_supervised_learning.md).

Wideband
: Speech covering roughly 50 to 7000 Hz, sampled at 16 kHz, as in HD voice calls. It sounds clearly more natural than narrowband speech. See also [Bandwidth extension](Enhancement/Bandwidth_extension_BWE.ipynb).

Wiener filter
: The linear filter that minimises the mean square error between its output and the desired signal. In noise attenuation, it scales each frequency component by a gain that depends on the estimated signal-to-noise ratio of that component. See also [Noise attenuation](#content:noiseattenuation).

Window
: A function that multiplies a signal to extract a frame and to taper it smoothly towards zero at the edges, such as the Hann window. The shape of the window affects the frequency resolution and leakage in spectral analysis, and the reconstruction in overlap-add processing. See also [Windowing](#content:windowing).

Word error rate (WER)
: The main evaluation measure of speech recognition: the number of substituted, deleted and inserted words, divided by the number of words in the reference transcription. See also [Speech recognition](#content:asr).

x-vector
: A speaker embedding computed by a neural network trained to classify speakers. The network pools frame-level features over the utterance, and the output of a hidden layer is used as the embedding. See also [Forensic speaker recognition](Analysis/Forensic_speaker_recognition.ipynb) and [Speaker recognition and verification](#content:sid).

Zero-crossing rate (ZCR)
: The number of times per second, or per frame, that a signal changes sign. It is high for noise-like sounds such as fricatives and low for voiced sounds, so it is a simple feature for detecting voicing. See also [Zero-crossing rate](Representations/Zero-crossing_rate.ipynb).
```
