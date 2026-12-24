# Fashion-MNIST: Linear, MLP and CNN Classifiers Compared

Magd Hashem (2310171) and Shaker Ayash (2310070)

Course project for **402332 Neural Networks & Deep Learning**, Fall 2026/2027 (Dr. Najla Al-Qawasmeh).

**Research question:** how does network architecture (linear, MLP, custom CNN, modern CNN) affect classification quality, training time and model size on Fashion-MNIST?

![Sample images from each class](results/phase1_samples.png)

## Status

| Phase | Content | State |
|---|---|---|
| 1 | Proposal, data split, linear baseline | Done |
| 2 | MLP, full metrics, error analysis | Done |
| 3 | Custom CNN, modern CNN, controlled experiments | Next |
| 4 | Final model, test evaluation, demo, report | Planned |

## Results so far

Validation set, mean ± standard deviation of three seeds:

| Model | Parameters | Accuracy (%) | Macro-F1 (%) | Training time (CPU) |
|---|---|---|---|---|
| Linear classifier | 7,850 | 86.23 ± 0.18 | 86.13 ± 0.15 | 7.5 s |
| MLP (784-256-128-10, Tanh) | 235,146 | **89.97 ± 0.16** | **90.03 ± 0.14** | 18.0 s |

The MLP gains 3.90 points of macro-F1, which supports hypothesis H1 (at least 2 points).

The test set has not been used for evaluation. It is reserved for Phase 4.

![Learning curves](results/phase2_learning_curves.png)

## Run it

**Google Colab:** upload a notebook from `notebooks/`, then choose *Runtime → Run all*. Colab already has the libraries.

**On your computer:**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```

The first run downloads the dataset (about 30 MB) into `data/`. On a CPU, Phase 1 takes about a minute and Phase 2 about five minutes.

## Reproducibility

- The split uses seed 42. The final Phase 2 comparison trains each model with seeds 42, 43 and 44.
- `results/split_indices.npz` stores the exact training and validation images, for reuse in every phase.
- `results/phase1_linear.json` and `results/phase2_mlp.json` record the settings, library versions and learning curves.
- `results/phase2_experiments.csv` lists every MLP setting we tried.
- Other library versions or a GPU can change the last decimals slightly.

## Folders

```
docs/        Proposal and progress reports
notebooks/   One notebook per phase
results/     Figures, metrics, split indices
models/      Saved PyTorch weights
```

## Dataset

[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) by Zalando Research, MIT License: 70,000 grayscale images, 28 × 28 pixels, 10 classes.
Citation: H. Xiao, K. Rasul, R. Vollgraf, [arXiv:1708.07747](https://arxiv.org/abs/1708.07747), 2017.