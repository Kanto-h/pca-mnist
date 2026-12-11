# PCA on MNIST

Dimensionality reduction of MNIST (70 000 images, 784 pixels each) with Principal Component Analysis.

## What is inside

- Standardization and projection of all images onto 3 principal components, with an interactive 3D scatter plot colored by digit.
- Reconstruction of images from 3 components back into 784 pixels.
- Reconstruction error and explained variance for different numbers of components.

## Results

| Components | MSE | Explained variance |
|---|---|---|
| 1 | 0.8653 | 5.64 % |
| 3 | 0.7940 | 13.42 % |
| 10 | 0.6639 | 27.61 % |
| 50 | 0.4132 | 54.95 % |
| 100 | 0.2717 | 70.38 % |
| 200 | 0.1228 | 86.61 % |

Three components keep only the global shape of a digit, so reconstructions are blurred.
The error falls fastest up to about 50 components, and 200 components keep 87 % of the variance with 4 times less data.

## Run

```
pip install numpy scikit-learn matplotlib plotly
jupyter notebook sample.ipynb
```

The dataset is downloaded automatically through `sklearn.datasets.fetch_openml`.
