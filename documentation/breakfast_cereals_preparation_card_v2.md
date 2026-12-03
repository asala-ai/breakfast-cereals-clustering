# Preparation Data Card — Breakfast Cereals (v2)

## Input
breakfast_cereals_clean_v2.csv (Notebook 01)

## Dataset size
- Initially collected unique products: 600
- Products retained after cleaning: 592
- Products excluded because all eight core nutrition values were missing: 8
- Partial nutrition values imputed with feature medians: 5

## Numerical features
energy_kcal_100g, fat_100g, saturated_fat_100g, carbohydrates_100g, sugars_100g, proteins_100g, fiber_100g, salt_100g

## Transformations
- Log transformation: log1p(x) for features with skewness greater than 1 and non-negative values.
- Features transformed: energy_kcal_100g, saturated_fat_100g, proteins_100g, fiber_100g, salt_100g

## Scaling
StandardScaler (Z-score) applied to the eight numerical nutrition features.

## PCA
- Method: Principal Component Analysis.
- Selection rule: minimum number of components reaching at least 90% cumulative explained variance.
- Components retained: 5
- Cumulative explained variance: 90.82%

## Outliers
Potential outliers were identified using the IQR rule. They were not automatically removed.

## Outputs
- breakfast_cereals_prepared_v2.csv
- breakfast_cereals_pca_scores_v2.csv
- pca_explained_variance_v2.csv
- breakfast_cereals_preparation_card_v2.md
- breakfast_cereals_project_audit_v2.json

## Interpretation note
Product identifiers and descriptive metadata are not used as PCA inputs. The PCA uses the eight numerical nutritional features after transformation and scaling.
