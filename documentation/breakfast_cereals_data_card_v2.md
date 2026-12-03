# Data Card – Breakfast Cereals Dataset (v2)

## Project
Discovering Hidden Nutritional Groups in Breakfast Cereal Products — Knowledge Discovery II

## Research question
Can breakfast cereal products be grouped into meaningful nutritional profiles based on their nutritional values?

## Source
Open Food Facts: https://world.openfoodfacts.org/
API endpoint: https://world.openfoodfacts.org/api/v2/search

## Collection and unit of analysis
Structured API search with pagination. One breakfast cereal product per row. The barcode is stored as text and used only as an identifier.

## Collection results
- Initial rows in CSV: 600
- Unique barcodes: 600
- Products with all 8 original nutritional values: 587
- Products with partial nutritional values: 5
- Products with no values in the 8 core nutritional features: 8
- Duplicate barcodes: 0
- Collection requirement (at least 500 unique collected products): MET

## Collection log note
The collection log records pages [1, 2, 3, 4, 6]. Page 5 is absent from the successful-request log, while the final CSV contains 600 unique product records. The CSV and raw JSONL are used as the dataset count evidence; no unrecorded page-level count is invented.

## Core numerical features
Energy (kcal/100g), fat, saturated fat, carbohydrates, sugars, proteins, fiber, and salt (g/100g).

## Cleaning decisions
1. Preserve the raw collection file and work on a copy.
2. Check product identifiers and remove duplicate barcodes if present.
3. Exclude products with no available values in any of the eight core nutritional features.
4. Fill remaining missing values in the eight numerical features using the median of each feature.
5. Do not automatically remove potential outliers.
6. Keep product names and other descriptive fields for interpretation, not as clustering inputs.

## Clean dataset
- Products retained: 592
- Unique products retained: 592
- Products excluded: 8
- Missing nutritional cells imputed with feature medians: 5
- Missing values in the eight core features after cleaning: 0

## Ethics and limitations
The records describe products, not people. No personal names, photographs, contact details, or personal records were collected. Product records are user-contributed and may be incomplete or inaccurate. Review the current Open Food Facts terms, API guidance, and robots.txt before final submission; this notebook does not claim that those external checks have been completed.

## Processing
Generated when this notebook was run.
