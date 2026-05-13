# Music Genre Clustering

Unsupervised ML project clustering 100K+ songs into genre groups using audio
features alone — no labels. Compares K-Means, DBSCAN, and GMM, with PCA for
dimensionality reduction and multiple validation methods to assess cluster quality.

---

## Problem

Music platforms need to group songs by genre without manual labeling — labels are
expensive, inconsistent, and lag behind new releases. This project explores whether
audio features alone can recover meaningful genre structure.

---

## Approach

```
100K+ songs (audio features)
    │
    ▼
EDA + feature selection      →  identify signal, drop noise features
    │
    ▼
PCA                          →  reduce dimensions, retain variance
    │
    ▼
Clustering × 3 algorithms    →  K-Means, DBSCAN, GMM
    │
    ▼
Validation                   →  elbow method, silhouette score, distribution analysis
    │
    ▼
Interpretation               →  do clusters align with real genres?
```

---

## Algorithms Compared

| Algorithm | Type            | Why It's Here                                             |
|-----------|-----------------|-----------------------------------------------------------|
| K-Means   | Partition-based | Fast baseline, interpretable centroids                    |
| DBSCAN    | Density-based   | Finds irregular shapes, flags outlier/cross-genre tracks  |
| GMM       | Probabilistic   | Soft assignments — a song can blend across genre clusters |

---

## Tech Stack

| Tool                  | Purpose                              |
|-----------------------|--------------------------------------|
| Python, Pandas, NumPy | Data manipulation                    |
| Scikit-learn          | K-Means, DBSCAN, GMM, PCA, metrics   |
| Matplotlib, Seaborn   | EDA and cluster visualization        |
| Jupyter Notebook      | Analysis and writeup                 |

---

## Project Structure

```
Music-Genre-Clustering/
├── notebooks/
│   ├── 01_eda.ipynb               # Exploratory data analysis + feature selection
│   ├── 02_preprocessing.ipynb    # Scaling, PCA
│   └── 03_clustering.ipynb       # K-Means, DBSCAN, GMM + validation
└── README.md
```

---

## What I Learned

No single clustering algorithm dominates — the right choice depends on cluster
shape assumptions. DBSCAN's ability to flag noise points is underrated: tracks
that don't fit any cluster cleanly are often the most genre-bending songs, which
is exactly what density-based thinking captures that centroid-based methods miss.
