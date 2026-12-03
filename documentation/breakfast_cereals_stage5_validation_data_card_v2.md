# Validation & Interpretation Data Card — Breakfast Cereals (v2)

## Dataset audit
- Initially collected unique products: 600
- Products retained after cleaning and analysed: 592
- Products excluded during cleaning: 8
- Products with all 8 original nutrient values: 587
- Products with partial nutrient values: 5
- Products with no nutrient values: 8
- Collection requirement (at least 500 unique products collected): MET

## Clustering representation
- PCA components: PC1, PC2, PC3, PC4, PC5
- Cumulative variance retained: 90.82%
- Barcode and product name were not used as clustering features.
- Original nutritional variables were used for cluster interpretation.

## Selected model
- Algorithm: K-Means
- Label column: KMeans_cluster_k4
- Number of final clusters: 4

## Recomputed internal validation for selected model
- Silhouette Score: 0.3267
- Davies-Bouldin Index: 0.9277

## K-Means resampling stability
- K-Means k: 4
- Subsample fraction: 80%
- Number of runs: 30
- Mean subsample ARI: 0.8688
- Stability ARI standard deviation: 0.1606

## Final cluster sizes
- Cluster 0: 181 products (30.6%).
- Cluster 1: 143 products (24.2%).
- Cluster 2: 265 products (44.8%).
- Cluster 3: 3 products (0.5%).

## Validation performed
- Data integrity and unique barcode checks.
- Recalculation of Silhouette and Davies-Bouldin for K-Means, Agglomerative, and DBSCAN.
- Comparison of algorithm assignments using ARI and NMI.
- K-Means subsampling stability analysis.
- Per-cluster Silhouette analysis.
- Descriptive comparison with Nutrition Grade and NOVA when available.

## Limitations
- Internal validation indices do not prove that clusters are objectively correct.
- The stability analysis is a resampling robustness check, not predictive performance on a held-out test set.
- Nutrition Grade and NOVA are descriptive metadata, not ground-truth labels for this clustering task.
- The collection log does not record page 5, although the final CSV contains 600 unique products. The source CSV and raw JSONL were retained; no page-level count is invented.
- PCA retains 90.82% of the variance; some information is not represented in the retained components.
- Cluster names and interpretations require human review.

## Outputs
See the Stage 5 ZIP archive for validation tables, interpretation tables, plots, and this data card.
