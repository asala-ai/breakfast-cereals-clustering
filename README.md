# 🥣 Breakfast Cereals Clustering

## Discovering Hidden Nutritional Groups in Breakfast Cereal Products Using Unsupervised Learning

**Course:** Knowledge Discovery II  
**Institution:** University College of Applied Sciences (UCAS)  
**Instructor:** Dr. Esraa Ahmed Ferwana  

## 1. Project Overview

This project investigates the nutritional similarities and differences among breakfast cereal products using unsupervised machine learning and clustering techniques.

The objective is to discover meaningful nutritional groups without relying on predefined class labels.

### Research Question

Can breakfast cereal products be grouped into meaningful nutritional profiles based on their nutritional values?

## 2. Project Highlights

| Metric | Result |
|---|---:|
| Collected products | 600 |
| Products after cleaning | 592 |
| Duplicate barcodes | 0 |
| Collected fields | 19 |
| Nutritional features used | 8 |
| Retained PCA components | 5 |
| Explained variance | 90.82% |
| Clustering algorithms evaluated | 3 |
| Selected algorithm | K-Means |
| Final number of clusters | 4 |

## 3. Dataset

The dataset was collected from Open Food Facts using its structured product search API.

Data source: https://world.openfoodfacts.org/

### Nutritional Features

All eight numerical features represent nutritional values per 100 g:

- Energy
- Fat
- Saturated fat
- Carbohydrates
- Sugars
- Protein
- Fiber
- Salt

Additional product information includes barcodes, product names, brands, categories, nutrition grades, and NOVA groups.

These additional fields were retained for identification, documentation, and interpretation rather than clustering.

## 4. Project Pipeline

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Cleaning]
    B --> C[Data Transformation and Standardization]
    C --> D[Principal Component Analysis]
    D --> E[Similarity and Dissimilarity Analysis]
    E --> F[Clustering Algorithms]
    F --> G[Validation and Comparison]
    G --> H[Cluster Interpretation and Visualization]
```

### Data Cleaning

- Removed eight records with no available core nutritional values.
- Imputed five missing nutritional values using feature medians.
- Verified barcode uniqueness.
- Retained 592 products for analysis.

### Data Preparation

- Examined feature distributions and skewness.
- Applied logarithmic transformation to five right-skewed features.
- Standardized the eight numerical features using Z-score scaling.
- Applied Principal Component Analysis (PCA).

Five principal components were retained, explaining 90.82% of the total variance.

### Similarity Analysis

Four distance measures were investigated:

- Euclidean Distance
- Manhattan Distance
- Minkowski Distance
- Mahalanobis Distance

Euclidean distance was selected for the clustering experiments.

## 5. Clustering Algorithms

Three algorithms representing different clustering families were evaluated:

| Algorithm | Family |
|---|---|
| K-Means | Center-based |
| Agglomerative Clustering | Hierarchical |
| DBSCAN | Density-based |

## 6. Results and Evaluation

| Algorithm | Clusters | Silhouette Score ↑ | Davies-Bouldin Index ↓ | Coverage |
|---|---:|---:|---:|---:|
| K-Means | 4 | **0.3267** | 0.9277 | 100% |
| Agglomerative | 4 | 0.2885 | 1.0633 | 100% |
| DBSCAN | 2 | 0.2638 | **0.7322** | 83.61% |

### Final Model Selection

K-Means with four clusters was selected because it achieved the highest Silhouette Score among the selected complete-data clustering solutions and assigned all 592 products.

DBSCAN achieved a lower Davies-Bouldin Index, but its validation scores excluded 97 noise observations. Therefore, coverage was also considered during model selection.

### Stability Analysis

K-Means stability was evaluated using 30 subsampling experiments.

- Mean Adjusted Rand Index (ARI): 0.8688
- Standard deviation: 0.1606

These results indicate generally strong resampling agreement, although some variability remains.

## 7. Cluster Interpretation

| Cluster | Products | Nutritional Profile |
|---|---:|---|
| Cluster 0 | 181 | Lower sugar, higher protein and fiber |
| Cluster 1 | 143 | Higher carbohydrates and lower fat |
| Cluster 2 | 265 | Higher fat and energy |
| Cluster 3 | 3 | Lower energy and carbohydrates |

Cluster 3 contains very few products and requires cautious interpretation and additional data-quality verification.

The discovered clusters represent exploratory nutritional patterns, not official nutritional classifications or dietary recommendations.

## 8. Repository Structure

```text
breakfast-cereals-clustering/
├── data/
│   ├── raw/
│   ├── cleaned/
│   └── prepared/
├── documentation/
├── notebooks/
├── report/
├── results/
│   ├── clustering/
│   ├── figures/
│   ├── similarity/
│   ├── tables/
│   └── validation/
└── README.md
```

## 9. How to Run

### Clone the Repository

```bash
git clone https://github.com/asala-ai/breakfast-cereals-clustering.git
cd breakfast-cereals-clustering
```

### Install Dependencies

```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn requests jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

### Notebook Execution Order

| Notebook | Purpose |
|---|---|
| 00 | Data Collection |
| 01 | Data Cleaning and Data Card |
| 02 | Data Preparation and PCA |
| 03 | Similarity and Dissimilarity |
| 04 | Clustering Algorithms |
| 05 | Validation and Cluster Interpretation |

The analytical notebooks can be executed using the existing dataset and the required stage output files.

Follow the input and output instructions inside each notebook. Some notebooks require ZIP archives generated by previous stages.

Do not rerun API data collection until the outstanding access-policy and instructor approval questions have been resolved.

## 10. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Requests
- GitHub

## 11. Ethical Considerations

- The dataset describes food products rather than individual consumers.
- Open Food Facts is credited as the original data source.
- Data collection and processing decisions are documented.
- The API access and robots.txt interpretation issue is disclosed in the project documentation.
- Raw source content is not intended for public redistribution.
- Dataset reuse must follow the applicable Open Food Facts licensing and attribution conditions.

## 12. Limitations and Future Work

- Potential inaccuracies in user-contributed nutritional records.
- Possible category-label inconsistencies.
- A very small fourth cluster.
- Information loss during dimensionality reduction.
- Sensitivity to clustering parameters and preprocessing methods.

Future improvements include stronger data-quality validation, alternative feature representations, additional clustering experiments, and further robustness analysis.

## 13. Project Team

- Asala Abdulmunem Abu Gharara
- Sara Abu Mandil
- Aseel Khaled Abu Rabee

## 14. References

- Open Food Facts: https://world.openfoodfacts.org/
- Scikit-learn Documentation: https://scikit-learn.org/
- Gan, G., Ma, C., & Wu, J. (2007).
  Data Clustering: Theory, Algorithms, and Applications.

Additional references and methodological details are available in the final academic report.

## 15. Data Attribution

Data source: Open Food Facts.

Database license: Open Database License (ODbL).
https://opendatacommons.org/licenses/odbl/1-0/

This repository was developed for academic and educational purposes.
