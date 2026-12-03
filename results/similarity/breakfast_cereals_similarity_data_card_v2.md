# Similarity and Dissimilarity Data Card — Breakfast Cereals (v2)

## Input
breakfast_cereals_pca_scores_v2.csv (Notebook 02)

## Dataset
- Initially collected unique products: 600
- Products retained after cleaning: 592
- PCA components used: 5
- Components: PC1, PC2, PC3, PC4, PC5
- Cumulative variance retained by these components: 90.82%

## Distance measures compared
- Euclidean distance
- Manhattan distance
- Minkowski distance (p = 3)
- Mahalanobis distance

## Main measure selected
Euclidean distance.

## Reason for selection
The inputs are numerical PCA scores. Euclidean distance provides a direct measure of straight-line separation in the retained PCA space and is used consistently in the clustering experiments.

## Notes
- Product names and barcodes are identifiers/metadata, not distance features.
- The full Euclidean matrix is calculated for all products; a smaller 10-product matrix is displayed for readability.
- The collection log has a page-sequence gap documented in the Stage 1 data card.

## Outputs
- breakfast_cereals_euclidean_distance_matrix_v2.csv
- breakfast_cereals_euclidean_sample_matrix_v2.csv
- breakfast_cereals_distance_comparison_v2.csv
- breakfast_cereals_distance_rank_correlations_v2.csv
- breakfast_cereals_nearest_neighbors_v2.csv
