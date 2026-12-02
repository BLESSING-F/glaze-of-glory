# Data

| File | Rows | Columns | Size | What it is |
|---|---|---|---|---|
| `sample_100.csv` | 100 | 27 | 0.1 MB | Random 100-row sample (`random_state=42`) of the full cleaned dataset |

The full cleaned dataset, `recipes_clean.csv` (10,000 rows, 27 columns, 12.6 MB), is **not published**: the recipes were scraped from someone else's website. It is the final analysis dataset (`Glaze_of_glory_dataset.csv` from the notebook) without the `Text` and `Description` columns, and the column descriptions below apply to it and to the sample.

**Source:** recipe pages on [eda.rambler.ru](https://eda.rambler.ru), scraped in spring 2026. Every row keeps its `Url`, so each recipe links back to the original page.

**Left out on purpose:**
- `Text` (full cooking instructions) and `Description` (the recipe's intro paragraph). They are copyrighted text from eda.rambler.ru, and they made up most of the original 107 MB file, which is over GitHub's 100 MB limit. Read the full text on the recipe page via `Url`.
- The raw scrape and intermediate files (`eda_full_dataset.csv`, `clean_recipe_dataset.csv`, `exploded_ingredients.csv`, `recipe_link(s).csv`, …) are not included.

Encoding: UTF-8. Cuisine names and ingredients are in Russian.

## Data dictionary

**Origin:** *raw* = taken from the recipe page's embedded JSON. *cleaned* = raw, then changed during cleaning. *engineered* = computed by the team.

| Column | Type | Origin | Meaning / how it was made |
|---|---|---|---|
| `Name` | string | raw | Recipe title (Russian). Not unique: 34 titles occur more than once. Use `Url` as the key. |
| `Ingredients` | string (list literal) | cleaned | Ingredient list with amounts, stored as a Python list literal, e.g. `['Творог (350 г)', ' Куриное яйцо (2 штука)', …]`. Hand-corrected for 8 recipes whose scraped data was wrong (notebook cell 38). |
| `Portions` | int | raw | Number of portions the recipe makes (1–68). |
| `Likes` | int | raw | Likes on the site at scrape time. Very right-skewed: median 5, mean 36.7, max 3,165. |
| `Dislikes` | int | raw | Dislikes on the site at scrape time. |
| `Saved` | int | raw | Number of times users saved (bookmarked) the recipe. |
| `Calories` | float | cleaned | Calories (kcal) as listed on the site. Values over 1,600 kcal were treated as whole-dish totals and divided by `Portions`. Values for the 8 hand-corrected recipes were set manually. 5 rows are still above 1,600 (recipes with 1 portion) and 5 rows are 0. |
| `Protein` | float | cleaned | Protein (g). Divided by `Portions` for the same rows as `Calories`. |
| `Fat` | float | cleaned | Fat (g). Same treatment. |
| `Carbs` | float | cleaned | Carbohydrates (g). Same treatment. |
| `Duration` | int | raw | Total cooking time in minutes (1–2,880). |
| `Cuisine` | string | cleaned | Cuisine label from the site, e.g. `Русская кухня`. Missing values filled with `Неизвестно` ("Unknown"). 90 distinct values; 39 of them have fewer than 10 recipes. |
| `Url` | string | raw | Link to the recipe page. Unique. |
| `cuisine_encoded` | int | engineered | `Cuisine` label-encoded with scikit-learn's `LabelEncoder` (0–89, alphabetical order of the Russian names). |
| `Dietary_Focus` | string | engineered | Nutrition category, assigned in this order: `Low Calorie` if `Calories` < 300. Else `High Protein` if `Protein` > `Fat` + `Carbs`. Else `Balanced` if \|`Carbs` − `Fat`\| < 5. Else the largest of `Carbs` → `High Carbs`, `Fat` → `High Fat`, `Protein` → `Balanced`. |
| `Dish_Type` | string | engineered | Category from the recipe URL path (`/recepty/<category>/…`), translated to English: `main-courses`, `baking-desserts`, `appetizers`, `salads`, `soups`, `drinks`, `breakfasts`, `pasta-pizza`, `sauces-marinades`, `preparations`, `sandwiches`, `risotto`, `broths`. **Known issue:** it was joined by row position from a separate links file, and for 62 rows (0.6%) it doesn't match the row's own `Url`. |
| `calories_per_portion` | float | engineered | `Calories / Portions`, rounded to 2 decimals. |
| `Time_Effort` | string | engineered | `Duration` binned: `Express` (≤ 20 min), `Standard` (21–60), `Time-Consuming` (61–1,000). Empty for the 6 recipes over 1,000 minutes. |
| `Ingredients_List` | string (list literal) | engineered | `Ingredients` with brackets removed and split on commas. Intermediate step toward the one-row-per-ingredient ("exploded") table used in the ingredient charts. |
| `Calories_std` | float | engineered | `Calories` standardized (z-score, `StandardScaler` fitted on all 10,000 rows). |
| `Protein_std` | float | engineered | Same for `Protein`. |
| `Fat_std` | float | engineered | Same for `Fat`. |
| `Duration_std` | float | engineered | Same for `Duration`. |
| `Portions_std` | float | engineered | Same for `Portions`. |
| `Likes_std` | float | engineered | Same for `Likes`. |
| `Dislikes_std` | float | engineered | Same for `Dislikes`. |
| `Saved_std` | float | engineered | Same for `Saved`. |

There is no `Carbs_std`. The notebook standardized only the eight columns above.

## Cleaning steps (summary)

1. Loaded the raw scrape (10,000 rows, 15 columns) and dropped exact duplicate rows.
2. Filled missing `Cuisine` with `Неизвестно`. Filled missing `Description` with the first three sentences of the recipe text.
3. Renamed and reordered columns and split `Ingredients` into a list.
4. Checked outliers with box plots. Hand-corrected 8 recipes whose scraped ingredients or nutrition were wrong. Divided nutrition values over 1,600 kcal by `Portions`.
5. Added the engineered columns above.
