# SunCast

Four-class solar flare classification from multivariate time series. Two notebooks compare graph attention and graph transformer encoders with an LSTM for temporal modeling.

![Saved GAT and LSTM class-wise precision, recall and F1 heatmap](assets/readme/gat-class-metrics.png)

## Model pipeline

The notebooks load preprocessed input arrays and labels, retain 25 nodes, scale features using training data, and construct graphs across four temporal splits. The attention encoder processes each graph. The LSTM combines the resulting embeddings for a four-class prediction.

```mermaid
flowchart LR
  A["Multivariate time series"] --> B["Scaling and temporal graph construction"]
  B --> C["GAT or graph transformer"]
  C --> D["LSTM"]
  D --> E["Four-class prediction"]
```

## Saved results

| Model | Mean accuracy | Standard deviation |
|---|---:|---:|
| GAT + LSTM | 87.58% | 4.52 percentage points |
| Graph transformer + LSTM | 87.88% | 3.24 percentage points |

These are notebook-reported summaries across five stratified 70/30 splits. The training code tracks maximum accuracy on the split it calls the test set. Treat the numbers as exploratory, since that split participates in epoch selection. The small difference between means does not establish a reliable ranking.

## Files and usage

- [GAT + LSTM notebook](GAT%20%2B%20LSTM.ipynb) — preprocessing, model training, and diagnostics.
- [Graph transformer + LSTM notebook](Graph_Transformer%20%2B%20LSTM.ipynb) — alternate attention encoder and evaluation code.
- [Project report](SunCast.pdf)

Use Jupyter or Colab with PyTorch, PyTorch Geometric, NumPy, pandas, scikit-learn, NetworkX, Matplotlib, and Seaborn. Obtain trusted copies of `flare_prediction_mvts_data.pck` and `flare_prediction_labels.pck`, then set their paths in the notebook. The GAT notebook contains a Kaggle export bootstrap that resets its input directory. Skip that bootstrap when supplying the files yourself. Datasets, checkpoints, and a requirements file are absent from this repository. A clean training run has yet to be verified.

## Credits

Kutraleeswaran N H, IIT Madras. Cite the project report and the dataset’s original source when reusing the experiments.
