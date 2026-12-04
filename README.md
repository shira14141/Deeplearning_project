# 🧬 DNA Promoter Identification with Deep Learning

Promoters are short DNA regions that switch genes on. This project trains neural networks to classify 57-nucleotide *E. coli* sequences as promoter or non-promoter, and compares three architectures.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shira14141/Deeplearning_project/blob/main/Deeplearning_project1_ENHANCED.ipynb)

## Data

- **Dataset:** UCI Molecular Biology (Promoter Gene Sequences), 106 sequences of 57 nucleotides, balanced between promoters and non-promoters.
- **Encoding:** one-hot encoding of A / C / G / T.
- **Augmentation:** reverse-complement sequences are added. This is biologically valid because DNA is double-stranded.
- **Split:** stratified train / test split (43 test samples).

## Models

| Model | Idea | Parameters |
|---|---|---|
| Original CNN | 1D convolutions with Batch Normalization (baseline) | ~1.6K |
| Enhanced CNN | Deeper convolutional network | ~117K |
| CNN + LSTM | Convolutions to detect motifs, LSTM to model their order | ~233K |

## Results (test set)

| Model | Test accuracy | ROC AUC |
|---|---|---|
| Original CNN | 81.4% (best epoch 86.0%) | 0.939 |
| Enhanced CNN | 90.7% | 0.981 |
| **CNN + LSTM** | **93.0%** | 0.972 |

The hybrid CNN + LSTM reached the highest accuracy and the Enhanced CNN the highest ROC AUC. With only 43 test samples, differences of a few percent correspond to one or two sequences, so the comparison is indicative rather than conclusive.

The notebook also reports precision, recall and F1 per model, ROC and precision-recall curves, and a visualization of what the convolutional filters learn.

## Files

| File | Contents |
|---|---|
| `Deeplearning_project1_ENHANCED.ipynb` | Full project: data, three models, training, evaluation, comparison and filter visualization |
| `Deeplearning_project1.ipynb` | First version: a single CNN compared with a simple baseline |

## Run it

Open the notebook in Colab with the badge above, or locally:

```bash
pip install -r requirements.txt
jupyter notebook Deeplearning_project1_ENHANCED.ipynb
```

The dataset is downloaded from the UCI repository when the notebook runs.

## Possible next steps

k-mer features, attention to locate the most important positions (such as the -10 and -35 boxes), k-fold cross-validation given the small dataset, and comparison with classical models such as SVM or Random Forest.

## Tech stack

Python · PyTorch · scikit-learn · pandas · NumPy · Matplotlib · Seaborn
