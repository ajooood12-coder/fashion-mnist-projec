# Fashion-MNIST: Linear, MLP and CNN Classifiers Compared

Course project for **402332 Neural Networks & Deep Learning**, Fall 2026/2027 (Dr. Najla Al-Qawasmeh).

**Research question:** how does network architecture (linear, MLP, custom CNN, modern CNN) affect classification quality, training time and model size on Fashion-MNIST?

![Sample images from each class](results/phase1_samples.png)

## Status

| Phase | Content | State |
|---|---|---|
| 1 | Proposal, data split, linear baseline | Done |
| 2 | MLP, full metrics, error analysis | Next |
| 3 | Custom CNN, modern CNN, controlled experiments | Planned |
| 4 | Final model, test evaluation, demo, report | Planned |

## Results so far

| Model | Parameters | Validation accuracy |
|---|---|---|
| Linear classifier | 7,850 | 86.39% |

The test set has not been used for evaluation. It is reserved for Phase 4.

![Learning curves](results/phase1_learning_curves.png)

## Run it

**Google Colab:** upload `notebooks/phase1_linear_baseline.ipynb`, then choose *Runtime → Run all*. Colab already has the libraries.

**On your computer:**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/phase1_linear_baseline.ipynb
```

The notebook downloads the dataset (about 30 MB) into `data/` on the first run and takes about a minute on a CPU.

## Reproducibility

- The random seed is 42. It controls the split, the weight initialisation and the batch order.
- `results/split_indices.npz` stores the exact training and validation images, for reuse in every phase.
- `results/phase1_linear.json` records the settings, library versions and per-epoch history.
- Other library versions or a GPU can change the last decimals slightly.

## Folders

```
docs/        Phase 1 proposal
notebooks/   One notebook per phase
results/     Figures, metrics, split indices
models/      Saved PyTorch weights
```

## Dataset

[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) by Zalando Research, MIT License: 70,000 grayscale images, 28 × 28 pixels, 10 classes.
Citation: H. Xiao, K. Rasul, R. Vollgraf, [arXiv:1708.07747](https://arxiv.org/abs/1708.07747), 2017.

## AI tool use

The code and documents in this repository were prepared with the help of Claude (Anthropic), an AI assistant.
