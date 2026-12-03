# Clustering Data Card — Breakfast Cereals (v2)

## Research question
Can breakfast cereal products be grouped into meaningful nutritional profiles based on their nutritional values?

## Input and dataset size
- Initially collected unique products: 600
- Products retained after cleaning and used for clustering: 592
- Products excluded during cleaning: 8
- Collection requirement (at least 500 collected unique products): MET
- Retained PCA components: PC1, PC2, PC3, PC4, PC5
- Cumulative variance retained: 90.82%

## Clustering representation
The retained PCA scores are the numerical inputs. Product identifiers and names are not used as clustering features. Original nutritional values are attached only for interpretation.

## Distance measure
Euclidean distance, as selected and documented in Notebook 03.

## Algorithms tested
- K-Means: k values from 2 to 10; random_state=42; n_init=30.
- Agglomerative Clustering: k values from 2 to 10; Ward linkage; Euclidean metric.
- DBSCAN: min_samples values [5, 8, 10, 15]; eps values derived from k-distance quantiles [0.55, 0.65, 0.75, 0.85, 0.9, 0.95].

## Selected models
- K-Means: k=4.
- Agglomerative: k=4.
- DBSCAN: eps=1.1280, min_samples=15, clusters=2, noise_ratio=16.39%, coverage=83.61%
- Selected complete-data model: K-Means, k=4.

## Validation used during model comparison
Silhouette Score (higher is generally better) and Davies-Bouldin Index (lower is generally better). DBSCAN validation excludes noise points; coverage and noise ratio are reported separately.

## Algorithm comparison
    Algorithm        Selected parameters  Clusters  Silhouette  Davies-Bouldin  Coverage  Noise ratio
      K-Means                        k=4         4      0.3267          0.9277    1.0000       0.0000
Agglomerative       k=4, Ward, Euclidean         4      0.2885          1.0633    1.0000       0.0000
       DBSCAN eps=1.1280, min_samples=15         2      0.2638          0.7322    0.8361       0.1639

## Final cluster profiles
   Product_count              Suggested_profile_name  Mean_energy_kcal_100g  Median_energy_kcal_100g  Mean_fat_100g  Median_fat_100g  Mean_saturated_fat_100g  Median_saturated_fat_100g  Mean_carbohydrates_100g  Median_carbohydrates_100g  Mean_sugars_100g  Median_sugars_100g  Mean_proteins_100g  Median_proteins_100g  Mean_fiber_100g  Median_fiber_100g  Mean_salt_100g  Median_salt_100g
0            181       Lower sugars / Higher protein                 376.96                    372.0           7.00             6.80                     1.35                        1.3                    60.38                       60.4              6.60                 4.2               13.05                  12.0            10.89               10.0            0.15              0.03
1            143    Higher carbohydrates / Lower fat                 381.28                    382.0           3.20             2.59                     0.83                        0.7                    77.74                       78.0             16.17                17.0                8.27                   8.3             6.56                6.0            0.66              0.64
2            265          Higher fat / Higher energy                 442.92                    442.0          15.52            15.00                     3.67                        3.1                    61.54                       62.5             18.95                19.0                9.57                   9.2             7.57                7.5            0.24              0.11
3              3  Lower energy / Lower carbohydrates                 122.00                     95.0           3.43             3.00                     1.13                        0.8                    19.20                       14.7              8.57                 8.7                3.10                   2.7             3.70                3.0            0.00              0.00

## Limitations
- Product information is user-contributed and may be incomplete or inaccurate.
- The collection log has a page-sequence gap: page 5 is not recorded, although the final CSV contains 600 unique products. The source CSV and JSONL are retained as the data evidence.
- PCA retains 90.82% of the variance; some information is not represented in the retained components.
- Internal validation supports comparison but does not prove that clusters are objectively correct.
- DBSCAN may classify some products as noise; its validation scores are calculated on non-noise products only.

## Output files
See the Stage 4 ZIP for clustering labels, algorithm comparison tables, cluster profiles, examples, plots, the project audit, and PCA variance table.
