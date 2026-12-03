# Data Collection Card — Breakfast Cereals

## Project
Knowledge Discovery II — Breakfast Cereals Clustering

## Research question
Can breakfast cereal products be grouped into meaningful nutritional profiles based on their nutritional values?

## Source
Open Food Facts: https://world.openfoodfacts.org/

API endpoint:
https://world.openfoodfacts.org/api/v2/search

API filter:
categories_tags_en = breakfast-cereals

API documentation:
https://openfoodfacts.github.io/documentation/docs/Product-Opener/v2/search/get-search/

## Collection method
- Structured API search with pagination.
- Page size: 100.
- User-Agent: KnowledgeDiscoveryII-BreakfastCereals-StudentProject/1.0
- Request timeout: 40 seconds.
- Delay between successful page requests: 6.5 seconds.
- Retry handling for temporary HTTP errors.
- Raw JSONL checkpoint saved after each successful page.

## Unit of analysis
One breakfast cereal product per row. The barcode is retained as a text identifier.

## Collection counts
- Initial rows saved: 600
- Unique barcodes: 600
- Products with at least one of the eight core nutritional values: 592
- Products with none of the eight core nutritional values: 8
- Duplicate barcodes in saved dataset: 0

## Core numerical features
Energy (kcal/100g), fat, saturated fat, carbohydrates, sugars, proteins, fiber, and salt (g/100g).

## Additional descriptive fields
Barcode, product name, brand, category, quantity, nutrition grade, NOVA group, additives count, ingredients text, countries, and available nutrient count.

## Missing data
Missing values are reported in the collection notebook. No imputation or analytical cleaning is performed at this stage.

## Ethics and limitations
The records describe products rather than people. Product information is user-contributed and may be incomplete or inaccurate.
The website Terms of Service, API usage guidance, and robots.txt must be reviewed and documented before final submission. This card does not claim that those checks have already been completed.

## Processing timestamp
2026-12-01T21:01:15.380356+00:00
