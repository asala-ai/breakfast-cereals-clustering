# 🥣 Breakfast Cereals Clustering   

## Discovering Hidden Nutritional Groups in Breakfast Cereal Products Using  Unsupervised Learning

**Course:** Knowledge Discovery II  
**Institution:** University College of Applied Sciences (UCAS)  
**Instructor:** Dr. Esraa Ahmed Ferwana

---

## 1. Project Overview

This project investigates nutritional similarities and differences among breakfast cereal products using unsupervised machine learning and clustering techniques.

The objective is to discover meaningful nutritional groups without relying on predefined class labels.

### Research Question

Can breakfast cereal products be grouped into meaningful nutritional profiles based on their nutritional values?

---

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
| Selected baseline algorithm | K-Means |
| Baseline number of clusters | 4 |
| Supplementary quality scenarios | 4 |
| Products flagged for further review | 9 |
| Alternative clustering candidate | K = 3 |

---

## 3. Dataset

The dataset was collected from Open Food Facts using its structured product search API.

**Data source:** https://world.openfoodfacts.org/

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

---

## 4. Project Pipeline

### Data Collection

- Collected 600 unique product records.
- Documented the source and collection methodology.
- Preserved the original collection snapshot for reproducibility.

### Data Cleaning

- Removed eight records with no available core nutritional values.
- Imputed five missing nutritional values using feature medians.
- Verified barcode uniqueness.
- Retained 592 products for baseline analysis.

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

### Clustering and Validation

Multiple clustering algorithms were evaluated using internal validation metrics, visualizations, coverage, and stability analysis.

### Data Quality and Sensitivity Analysis

An additional experiment investigated how potential data-quality issues affect clustering performance and the selection of the number of clusters.

The original baseline was preserved for comparison.

---

## 5. Clustering Algorithms

Three algorithms representing different clustering families were evaluated:

| Algorithm | Family |
|---|---|
| K-Means | Center-based |
| Agglomerative Clustering | Hierarchical |
| DBSCAN | Density-based |

---

## 6. Baseline Results and Evaluation

| Algorithm | Clusters | Silhouette Score ↑ | Davies-Bouldin Index ↓ | Coverage |
|---|---:|---:|---:|---:|
| K-Means | 4 | 0.3267 | 0.9277 | 100% |
| Agglomerative | 4 | 0.2885 | 1.0633 | 100% |
| DBSCAN | 2 | 0.2638 | 0.7322 | 83.61% |

### Baseline Model Selection

K-Means with four clusters was selected as the original baseline because it achieved the highest Silhouette Score among the selected complete-data clustering solutions and assigned all 592 products.

DBSCAN achieved a lower Davies-Bouldin Index, but its validation scores excluded 97 noise observations. Therefore, coverage was also considered during model comparison.

### Stability Analysis

K-Means stability was evaluated using 30 subsampling experiments.

- Mean Adjusted Rand Index (ARI): 0.8688
- Standard deviation: 0.1606

These results indicate generally strong resampling agreement, although some variability remains.

---

## 7. Data Quality and Sensitivity Analysis

A supplementary investigation was conducted to evaluate the reliability of the collected nutritional data and the robustness of the original clustering solution.

### Data Quality Checks

| Quality Check | Result |
|---|---:|
| Original products | 600 |
| Unique barcodes | 600 |
| Duplicate barcodes | 0 |
| Nutritional cells compared with source JSONL | 4,800 |
| Matching nutritional cells | 4,800 |
| Potential category-overlap issues | 3 |
| Potential energy inconsistencies | 6 |
| Total distinct flagged records | 9 |

The flagged records represent potential inconsistencies requiring further investigation, rather than confirmed errors.

### Sensitivity Experiments

K-Means was evaluated under different data-quality scenarios, with candidate cluster counts ranging from K = 2 to K = 10.

| Scenario | Products | Silhouette (K=3) | Silhouette (K=4) | Best K by Silhouette |
|---|---:|---:|---:|---:|
| Original baseline | 592 | 0.3227 | 0.3267 | 4 |
| Category filtering | 589 | 0.3257 | 0.3000 | 3 |
| Energy anomaly filtering | 586 | 0.3302 | 0.2984 | 3 |
| Combined filtering | 583 | 0.3304 | 0.3046 | 3 |
| Combined filtering with fixed log transformations | 583 | 0.3305 | 0.3054 | 3 |

### Stability Comparison

| Scenario | K=3 Mean ARI | K=4 Mean ARI |
|---|---:|---:|
| Original baseline | 0.9691 | 0.8688 |
| Combined filtering | 0.9557 | 0.8641 |

### Main Findings

- K = 4 achieved a slightly higher Silhouette Score on the original baseline.
- K = 3 demonstrated stronger resampling stability in the investigated scenarios.
- K = 3 achieved higher Silhouette Scores across all four alternative data-quality scenarios.
- The preferred number of clusters is sensitive to potential data-quality issues and preprocessing decisions.

The original K = 4 solution remains the documented baseline, while K = 3 represents a promising alternative for further investigation.

Only K-Means was repeated in this supplementary experiment. Agglomerative Clustering and DBSCAN would need to be reevaluated if a revised dataset is formally adopted.

The flagged records have not been independently verified or permanently removed from the baseline dataset.

---

## 8. Baseline Cluster Interpretation

| Cluster | Products | Nutritional Profile |
|---|---:|---|
| Cluster 0 | 181 | Lower sugar, higher protein and fiber |
| Cluster 1 | 143 | Higher carbohydrates and lower fat |
| Cluster 2 | 265 | Higher fat and energy |
| Cluster 3 | 3 | Lower energy and carbohydrates |

Cluster 3 contains very few products and requires cautious interpretation and additional data-quality verification.

The discovered clusters represent exploratory nutritional patterns, not official nutritional classifications or dietary recommendations.

---

## 9. Repository Structure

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
│   ├── validation/
│   └── sensitivity/
└── README.md
```

---

## 10. How to Run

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
| 06 | Data Quality and Sensitivity Analysis |

Follow the input and output instructions inside each notebook. Some notebooks require ZIP archives generated by previous stages.

Notebook 06 uses the original collection archive or its corresponding CSV and JSONL files to conduct an independent sensitivity analysis without additional API requests.

Do not rerun API data collection until the outstanding access-policy and instructor approval questions have been resolved.

---

## 11. Tools and Technologies

- Python
- Jupyter Notebook
- Google Colab
- Pandas
- NumPy
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Requests
- GitHub

---

## 12. Ethical Considerations

- The dataset describes food products rather than individual consumers.
- Open Food Facts is credited as the original data source.
- Data collection and processing decisions are documented.
- The supplied robots.txt disallows the API path used during collection.
- The relationship between the documented API access and the supplied robots.txt restriction requires clarification.
- The project does not claim confirmed compliance with the robots.txt restriction.
- Further data collection is on hold pending clarification and instructor guidance.
- Raw pages and unnecessary full-text content should not be publicly redistributed.
- Dataset reuse must follow applicable Open Food Facts licensing and attribution conditions.

---

## 13. Challenges and Limitations

| Challenge | Project Response |
|---|---|
| Missing nutritional information | Record exclusion and median imputation |
| Different feature scales | Standardization |
| Skewed nutritional distributions | Logarithmic transformations |
| Information loss during dimensionality reduction | Explained variance analysis |
| Potential category inconsistencies | Category-based sensitivity experiments |
| Potential nutritional anomalies | Energy consistency checks |
| Very small fourth cluster | Investigation of alternative cluster counts |
| Clustering instability | Repeated subsampling and ARI evaluation |
| Collection log documentation gap | Transparent disclosure of the missing page-5 entry |
| Outstanding API access-policy issue | Suspension of further collection pending clarification |

---

## 14. Future Work

- Independently verify flagged product records.
- Confirm the appropriate data collection method with the instructor.
- Investigate the final choice between K = 3 and K = 4.
- Reevaluate all clustering algorithms if the analytical dataset changes.
- Explore alternative feature representations and clustering methods.
- Assess robustness using additional product data when permitted.

---

## 15. Project Team

- Asala Abdulmunem Abu Gharara
- Sara Abu Mandil
- Aseel Khaled Abu Rabee

---

## 16. References

- Open Food Facts: https://world.openfoodfacts.org/
- Scikit-learn Documentation: https://scikit-learn.org/
- Gan, G., Ma, C., & Wu, J. (2007). *Data Clustering: Theory, Algorithms, and Applications.*

Additional references and methodological details are available in the academic report and project documentation.

---

## 17. Data Attribution

**Data source:** Open Food Facts.

**Database license:** Open Database License (ODbL).  
https://opendatacommons.org/licenses/odbl/1-0/

This repository was developed for academic and educational purposes.
