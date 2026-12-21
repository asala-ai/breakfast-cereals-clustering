# Data Quality and Sensitivity Analysis — Breakfast Cereals

Supplementary experiment; the original baseline remains unchanged.

## Data-quality checks
- Raw CSV objects: 600. Baseline products: 592.
- Source-matched nutritional cells (including missing): 4800/4800.
- Category-overlap flags: 3; large energy-inconsistency flags: 6; combined: 9.
- Flag threshold: absolute difference greater than 100 kcal/100g, using kJ conversion or simplified macronutrient energy estimate. This is an exploratory rule, not an official standard or a verified correction.
- Every baseline product has the Breakfast cereals tag in the supplied JSONL; overlapping dairy tags motivate a sensitivity check, not automatic exclusion.

## K-Means comparison
| Scenario | Products | k=3 Silhouette | k=4 Silhouette | Best k (2–10) |
|---|---:|---:|---:|---:|
| Baseline | 592 | 0.3227 | 0.3267 | 4 |
| Category only | 589 | 0.3257 | 0.3000 | 3 |
| Energy only | 586 | 0.3302 | 0.2984 | 3 |
| Combined | 583 | 0.3304 | 0.3046 | 3 |
| Combined (fixed log) | 583 | 0.3305 | 0.3054 | 3 |

## Interpretation
The original k=4 solution is defensible on its originally selected internal indices. In the current supplementary test, alternative exclusions change which k is preferred; inspect the comparison and stability tables before choosing a final model.
The combined fixed-log test checks whether the conclusion depends on reselecting transformed features. Only K-Means is repeated in this supplement; Agglomerative and DBSCAN must be rerun if the final dataset changes.

## Limitations
No product labels were externally verified; flagged records are only suspected. Resampling ARI holds the PCA representation fixed. Scores across different samples are exploratory sensitivity results.
Instructor approval is needed for the source and any final scope change. The notebook performs no additional API requests.

## Source
Open Food Facts (https://world.openfoodfacts.org/); original project collection snapshot and Notebooks 01–05.
