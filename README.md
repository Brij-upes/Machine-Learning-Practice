# Machine Learning Practice

A cleaned collection of machine-learning laboratory exercises covering regression, classification, optimization, distance-based learning, and clustering. The notebooks are organized by topic rather than by their original temporary lab filenames.

## Experiments

| # | Topic | Main idea |
|---|---|---|
| 02 | Simple Linear Regression | NumPy and scikit-learn regression |
| 03 | House Price MLR | Multiple regression and assumptions |
| 04 | Credit Risk Regression | Continuous credit-score prediction |
| 05 | Stock Price Prediction | Time-aware MLR with lagged features |
| 06 | Optimizer Comparison | Loss functions, outliers, and optimizers |
| 07 | Iris Classification | Multiclass classification |
| 08 | MNIST Classification | Handwritten digit classification |
| 09 | Crop Disease Classification | Decision Tree, KNN, and Gaussian NB on image features |
| 10 | Clustering-Based Disease Diagnosis | HAC, K-means, K-medoids, PCA |
| 11 | KNN Distance & Classification | Euclidean/Manhattan distance and KNN |

## Repository Notes

- Duplicate and incomplete copies from the original lab folder were intentionally excluded.
- Datasets required by notebooks are stored beside the corresponding notebook when they were supplied with the lab files.
- The crop-disease notebook downloads PlantVillage through `kagglehub`; the dataset is not bundled in this repository.
- These notebooks are educational exercises, not production models or medical/financial advice.

## Setup

```bash
pip install -r requirements.txt
```

Then open the experiment folder you want to study and run `notebook.ipynb`.
