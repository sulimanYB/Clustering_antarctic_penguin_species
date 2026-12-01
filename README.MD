# Antarctic Penguin Clustering

An unsupervised machine learning project using Principal Component Analysis (PCA) and K-means clustering to identify groups of Antarctic penguins based on their physical characteristics and sex.

![Penguins](images/penguins.png)

*Illustration: [Allison Horst](https://github.com/allisonhorst/penguins)*

## Dataset

The data was collected by Dr Kristen Gorman and the Palmer Station, Antarctica Long Term Ecological Research (LTER) programme.

The original dataset contains 344 observations and five features:

| Feature | Description |
|---|---|
| culmen_length_mm | Culmen length (mm) |
| culmen_depth_mm | Culmen depth (mm) |
| flipper_length_mm | Flipper length (mm) |
| body_mass_g | Body mass (g) |
| sex | Penguin sex |

## Methodology

- Data exploration and cleaning.
- Outlier detection and removal using the Interquartile Range (IQR).
- Categorical feature encoding.
- Feature standardisation.
- Dimensionality reduction using PCA.
- Cluster selection using the elbow method.
- K-means clustering and cluster profiling.

## Elbow Method

The elbow method suggested four clusters as a reasonable choice.

![Elbow Method](images/elbow_method.png)

## Clustering Results

K-means clustering was performed using three principal components and visualised using the first two.

![K-means Clustering](images/kmeans_clustering.png)

## Key Findings

- Retained 332 observations after data cleaning.
- Reduced five features to three principal components.
- Retained 94.61% of the original variance.
- Identified four clusters with different physical characteristics.
- Found that each cluster consisted exclusively of either male or female penguins.

The results demonstrate the influence of both physical measurements and sex on clustering. Without species labels, however, the clusters cannot be confirmed as distinct penguin species.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Installation

Create and activate a Conda environment:

```bash
conda create -n penguin-clustering python=3.11 -y
conda activate penguin-clustering
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Register the Jupyter kernel:

```bash
python -m ipykernel install --user --name penguin-clustering
```

Open the notebook in the `notebooks` folder and select the
`penguin-clustering` kernel.