# Supplementary Audio Samples

Supplementary material for the paper:
**Phoneme-Preserving Mamba-Based Frontend for Noise-Robust ASR**

## Contents

Each subdirectory corresponds to one utterance from the VoiceBank-DEMAND test set
and contains the following files:

| File | Description |
|---|---|
| `clean.wav` | Original clean reference speech |
| `noisy.wav` | Noisy input at the test SNR |
| `semamba.wav` | Output of SEMamba |
| `proposed.wav` | Output of the proposed model |

## Utterances

| Directory | Transcript | SNR (dB) | WER Proposed / SEMamba |
|---|---|---|---|
| p257_013 | "Some have accepted it as a miracle without physical explanation." | 1.6 | 0% / 50% |
| p232_007 | "The rainbow is a division of white light into many beautiful colors." | 11.8 | 0% / 0% |
| p232_229 | "What was the main difference?" | 0.2 | 0% / 0% |
| p257_275 | "Police were called to the ground and interviewed a number of people." | 1.6 | 0% / 50% |
| p257_324 | "The announcement was made after inquiries from a national newspaper." | 16.6 | 0% / 0% |

## Notes

- All audio files are 16 kHz mono WAV
- WER computed using Whisper-base with English forced decoding
- SNR values are estimated from clean/noisy pairs and are approximate
