---
license: apache-2.0
language:
- fr
tags:
- sign-language
- french-sign-language
- lsf
- fingerspelling
- mediapipe
- hand-landmarks
pipeline_tag: image-classification
---

# Open LSF alphabet model (v0.1)

Recognises the **26 letters of the French Sign Language (LSF) alphabet** from MediaPipe hand landmarks, in real time, in the browser. To our knowledge, the first open model for the LSF alphabet.

- **Demo:** https://codeeliott.github.io/lsf-alphabet/demo/ (your video never leaves your browser)
- **Code, data list, how to use:** https://github.com/CodeEliott/lsf-alphabet
- **Authors:** Eliott Montagnon and Leonardo (CentraleSupélec).

## Intended use
Hints for people learning the LSF alphabet; research on sign language recognition. **Alphabet only**, one letter at a time: it does not understand LSF signs, sentences or facial expressions. Not for grading, certifying or identifying anyone.

## Input and output
- **Input:** 60 numbers from MediaPipe's 21 hand points: points 1 to 20 minus the wrist, x scaled by the picture's width/height, divided by the 3D distance from the wrist to the middle knuckle (`features()` in `demo.js`).
- **Model:** standardise, then a small neural network 60 → 128 → 64 → 26 (ReLU), softmax. One JSON file, 129 KB (`letters.json`).
- **Output:** a probability for each letter a to z.

## Evaluation
On signers never seen in training, every letter checked by a person:
- 5 YouTube signers held out: **93%** (118/127 letters), with the model trained on the other 14. The published file is then trained on all 19.
- A Deaf signer recorded with our webcam page: 87% (45/52 tries).
- Baseline, nearest match to one reference signer: 80%.

Common confusions: F/T, H/I, X/V, U/R, D/R, P with Q or Z. J and Z move, and the model sees one picture at a time.

## Training data
Hand points from **19 public YouTube videos** of people signing the LSF alphabet (list and credits in `VIDEOS.md` on GitHub). One is CC BY (Laura Jauvert); the others are used under the EU text-and-data-mining exception (Directive 2019/790, art. 4), skipping channels that opt out. Videos were deleted after tracking; no video, picture, face or hand points are published. Letters were placed by a program (A to Z order) and checked by a person where in doubt. Anyone can ask for their video to be removed: open an issue on GitHub.

## Limitations
19 signers, mostly adults filmed from the front. Children, unusual lighting and side views are untested. The rate at which a badly made letter is accepted as right is not measured yet. Regional variants may be missed.

## Citation
Montagnon, E. and Leonardo (2026). Open LSF alphabet model, v0.1. https://github.com/CodeEliott/lsf-alphabet
