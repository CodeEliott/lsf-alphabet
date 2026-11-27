# Open LSF alphabet model

**An open model that recognises the 26 letters of the French Sign Language (LSF) alphabet from a webcam, in the browser.**
To our knowledge, it is the first open model for the LSF alphabet.

**Try it:** [live demo](https://codeeliott.github.io/lsf-alphabet/demo/). Model on Hugging Face: [CodeEliott/lsf-alphabet](https://huggingface.co/CodeEliott/lsf-alphabet). Sign a letter in front of your camera. Your video never leaves your browser.

Made by Eliott Montagnon and Leonardo, first-year students at CentraleSupélec.

> **What it is not.** It recognises the **alphabet only** (fingerspelling), one letter at a time. It does not understand LSF signs, sentences or facial expressions. LSF is a full language; the alphabet is a small part of it, used mostly for names. Use it to give hints to learners, not to grade or certify anyone.

## How well it works
We test on signers the model never saw during training, with every letter checked by a person.

| Test | Letters right |
|---|---|
| 5 YouTube signers held out of training, 127 letters checked by eye | **93%** (118/127) |
| A Deaf signer recorded on our own webcam page, 52 tries | 87% (45/52) |
| For comparison: matching the hand against one reference signer (a simple method) | 80% on the 5 signers |

The 93% comes from the same model trained on the other 14 signers only. The published file is then trained on all 19, so it should do at least as well.

**Common mix-ups:** F and T (in LSF, T is an F with the thumb inside), H and I, X and V, U and R, D and R, P with Q or Z.
**Known weak spots:**
- J and Z move. The model looks at one picture at a time, so it can confuse J with I.
- 19 signers in training, mostly adults filmed from the front. Children, unusual lighting and side views are untested.
- We have not measured yet how often it accepts a badly made letter as correct.

## How it works
1. [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) (Google) finds 21 points on the hand.
2. The points become 60 numbers: each point measured from the wrist, in "hand sizes" (wrist to middle knuckle, in 3D). So the result does not depend on where the hand is or how big it looks.
3. A small neural network (60 → 128 → 64 → 26) gives a probability for each letter. The demo averages the last 8 pictures.

The model is one 129 KB file, `model/letters.json`: the numbers of the network, nothing else. Running it takes about 20 lines of JavaScript (`demo/demo.js`, functions `features` and `predict`).

## Use it
```js
import { features, predict } from "./demo.js";            // or copy the two functions
const p = predict(features(handLandmarks, width / height)); // handLandmarks: MediaPipe's 21 {x, y, z}
const letter = model.letters[p.indexOf(Math.max(...p))];
```
Left-handed signer: `features(handLandmarks, width / height, true)`.
Run the demo locally: serve the `demo/` folder (`python3 -m http.server`) and open it on `localhost` (browsers allow the camera only on `localhost` or `https`).

## The data
- **19 public YouTube videos**, one person signing the alphabet in each. The full list, with links and credits: [VIDEOS.md](VIDEOS.md).
  - One is under CC BY: Laura Jauvert, ["Alphabet et Chiffres en LSF"](https://www.youtube.com/watch?v=sK3NyDGAO48).
  - The others are under the standard YouTube licence. We use them under the EU text-and-data-mining exception (Directive 2019/790, article 4) and skip channels that say no to data mining.
- **How we used them:** we tracked the hand, kept only the 21 hand points per picture, and deleted the video. We publish no video, no picture, no face, and no hand points of these people: only the links and the trained model.
- **Labels:** people sign the alphabet in order, A to Z. A program places the 26 letters along each video; a person checked the doubtful ones and every letter of the 5 test videos.
- **Remove a video:** if your video is listed and you want it out, open an issue. We remove it from the list and retrain without it.
- **Also tested, not in v0.1:** Google's [ASL Fingerspelling](https://www.kaggle.com/competitions/asl-fingerspelling) hand points (CC BY 4.0), for the 15 letters ASL and LSF share. It helped a little in our tests, but this published version does not use it.

## Licence
Code and model: Apache 2.0. The list of videos credits their authors; the videos stay theirs.

## Cite
```
Montagnon, E. and Leonardo (2026). Open LSF alphabet model, v0.1. https://github.com/CodeEliott/lsf-alphabet
```

## Contact
Open an issue. We would love to hear from Deaf signers, LSF teachers and researchers, especially to test it, correct it, or add recordings.
