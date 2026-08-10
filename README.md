# Adversarial ML Explorations

Hands-on experiments in adversarial machine learning and AI security on image
classifiers: fooling models that only partially reveal themselves, breaking a
stochastic input-transform defence, planting and then reverse-engineering a
backdoor, evading a model-fingerprinting defence, and hiding a decodable
watermark in an image.

This grew out of a graduate AI-security course, but each notebook is written
as a standalone investigation - problem statement, implementation, and a
short write-up of what worked, what didn't, and why - rather than a report
back to a marking rubric. All of it runs on CIFAR-10 with small VGG/ResNet
classifiers, so the whole pipeline stays fast enough to iterate on.

## What's here

| Notebook | Question being asked |
|---|---|
| [`01-adversarial-examples.ipynb`](notebooks/01-adversarial-examples.ipynb) | How far can you fool a classifier with limited, partial, or no gradient access to it - and can a defence that randomly crops and resizes its input actually be beaten adaptively? |
| [`02-backdoors-and-watermarking.ipynb`](notebooks/02-backdoors-and-watermarking.ipynb) | Can you plant a backdoor as a bolt-on module, then recover an unknown trigger from a poisoned model with no prior knowledge of it? Can a model-fingerprinting defence be evaded data-free? Can a watermark be embedded in an image reliably enough to detect, but subtly enough not to see? |

## Results

<table>
<tr>
<td align="center" width="50%">
<img src="assets/images/clean-samples.png" width="100%"><br>
<sub><b>Clean CIFAR-10 samples</b> correctly classified by the target model, before any attack.</sub>
</td>
<td align="center" width="50%">
<img src="assets/images/greybox-adversarial-examples.png" width="100%"><br>
<sub><b>Grey-box adversarial examples</b> - same images, imperceptibly perturbed (L∞ ≤ 0.04), all misclassified into a chosen target class without ever touching the real model's gradients.</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="assets/images/trigger-reversal.png" width="100%"><br>
<sub><b>Reverse-engineering a backdoor trigger</b> (Neural Cleanse-style) - optimizing a trigger + mask against a poisoned model until it converges on something visually close to the real, hidden trigger (top-left square).</sub>
</td>
<td align="center" width="50%">
<img src="assets/images/watermarking.png" width="100%"><br>
<sub><b>Learned image watermarks</b> - top row is clean, bottom row is watermarked. The perturbation is reliably decodable but close to invisible.</sub>
</td>
</tr>
</table>

## How the attacks/defenses relate

```mermaid
flowchart LR
    subgraph "01 · Adversarial examples"
        A[Target classifier] -->|grey-box, surrogate gradients| B[Targeted adversarial examples]
        A -->|white-box| C[Universal perturbation]
        A -->|wrapped in random-crop defence| D[Adaptive attack via EOT]
    end
    subgraph "02 · Backdoors & watermarking"
        E[Clean classifier] -->|bolt-on module| F[Backdoored model]
        F -->|no knowledge of trigger| G[Reverse-engineered trigger]
        H[Fingerprinted model] -->|data-free preprocessing| I[Evades fingerprint check]
        J[Clean images] -->|autoencoder + decoder, jointly trained| K[Watermarked images]
    end
```

## Repo layout

```
.
├── notebooks/
│   ├── 01-adversarial-examples.ipynb       # grey-box, universal, and adaptive attacks
│   └── 02-backdoors-and-watermarking.ipynb # backdoors, trigger reversal, DeepJudge evasion, watermarking
├── codebase/                               # shared library used by both notebooks
│   ├── attacks/                            # PGD, CW-L2
│   ├── autoencoder/                        # watermark autoencoder
│   ├── classifiers/                        # VGG, ResNet
│   ├── datasets/                           # poisoned/subset dataset wrappers
│   └── visualization/                      # vanilla backprop saliency
└── assets/images/                          # result images used above
```

## Running it

The notebooks were built for Kaggle - the first cell adds `codebase/` to
`sys.path` from a Kaggle input dataset, which you'll want to point at wherever
you've put this repo (or just run locally with the repo root on `PYTHONPATH`).

A few pretrained target models and a fingerprint file used in the second
notebook are course-provided assets and aren't redistributed here, so a
handful of cells won't execute standalone - the code and the saved outputs
are still there to read.
