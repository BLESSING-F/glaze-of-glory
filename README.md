# Glaze of Glory: what makes a recipe popular?

An analysis of 10,000 recipes scraped from the Russian recipe site [eda.rambler.ru](https://eda.rambler.ru): cleaning, feature engineering, EDA, hypothesis tests, a calorie-prediction model, a semantic-search experiment and a Power BI dashboard (available on request).

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

## Question

What makes a recipe popular on a large Russian recipe website? We looked at likes and saves and asked how they relate to the cuisine, the calories, the number of ingredients and the cooking time. We also asked whether calories can be predicted from protein, fat and carbs.

## Data

- **Source:** public recipe pages on eda.rambler.ru, scraped in spring 2026.
- **How it was scraped:** Requests + BeautifulSoup collected recipe links from the category listing pages. Then each recipe page was downloaded, and the recipe data was read from the JSON embedded in the page source, because most fields weren't in the HTML itself. No API was used.
- **One row is:** one recipe.
- **Size:** 10,000 recipes. The raw scrape had 15 columns. The final dataset has 29 columns after feature engineering.
- **What's in this repo:** [`data/sample_100.csv`](data/sample_100.csv), a random sample of 100 recipes with all 27 shared columns. The full cleaned dataset (`recipes_clean.csv`: 10,000 rows, 27 columns, 12.6 MB) is not published, because the recipes come from someone else's website. The scraper code is in the notebooks, and column descriptions are in [`data/README.md`](data/README.md).
- **What was left out on purpose:** the `Text` (full cooking instructions) and `Description` columns. They are copyrighted text from eda.rambler.ru, and they made up most of the original 107 MB file, which is over GitHub's 100 MB file limit. Each row keeps its `Url`, so the full recipe is one click away.

The recipe content belongs to eda.rambler.ru. This repository republishes only facts (nutrition values, counts, categories, ingredient lists) and links, for educational purposes.

## Method

All steps are in one notebook, originally run in Google Colab.

1. **Scraping:** collect recipe links from listing pages, then parse the JSON embedded in each recipe page.
2. **Cleaning:** remove duplicates. Fill missing `Cuisine` with "Неизвестно" (Unknown) and missing descriptions with the first sentences of the recipe text. Check outliers with box plots. Hand-correct 8 recipes with broken scraped data. Recipes over 1,600 kcal are treated as whole-dish totals, so their nutrition values are divided by the number of portions.
3. **Feature engineering:** `Dietary_Focus` (Low Calorie / High Protein / High Carbs / High Fat / Balanced), `Dish_Type` (parsed from the URL and translated), `calories_per_portion`, `Time_Effort` (Express / Standard / Time-Consuming), an exploded one-row-per-ingredient table, label-encoded cuisine, and standardized numeric columns.
4. **EDA and seven visual questions:** the "Quick & Healthy" paradox, ingredient count vs. saves, top ingredients, most-loved dish types, calorie-multiplier ingredients, most controversial recipes, and nutritional categories.
5. **Hypothesis testing:** two Welch t-tests and one Spearman correlation.
6. **ML:** a Random Forest regressor that predicts calories from protein, fat and carbs.
7. **Semantic search:** recipe search with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` embeddings and cosine similarity.

**Terms:** EDA (exploratory data analysis) means describing the data with tables and charts before testing anything. A Welch t-test checks whether two group averages differ by more than chance, without assuming both groups vary equally. A Spearman correlation measures how strongly two things rise or fall together, using ranks. A Random Forest is many decision trees whose predictions are averaged; R² is the share of the variation in calories that the model explains.

## Main result

Recipes with about 7 ingredients get saved the most: 1,038 saves on average, and fewer for shorter and much longer ingredient lists. Likes also depend on the cuisine and on calories: Italian recipes get about 36% more likes than Russian ones (p = 0.014), and recipes over 400 kcal get about 27% more likes than those of 200 kcal or less (p = 0.003).

![Average saves by number of ingredients](images/key_plot.png)
*Average saves by number of ingredients, one point per recipe, with a 95% confidence interval. Few recipes have more than 25 ingredients, so the right side is noisy.*

**Corrected:** this chart used to group recipes by name, so recipes that share a name had their ingredient counts added together, which made a false spike at 35 ingredients; it now counts each recipe once, by its URL (cell 85 of the analysis notebook).

### All key findings

- **Italian recipes get more likes than Russian ones:** a mean of 56.17 vs. 41.25 likes, about 36% more (Welch t-test, p = 0.014; n = 826 Italian, 1,890 Russian).
- **High-calorie recipes get more likes than low-calorie ones:** 37.41 vs. 29.32 likes, about 27% more (> 400 kcal vs. ≤ 200 kcal, Welch t-test, p = 0.003).
- **Saves peak at about 7 ingredients** (1,038 saves on average, 975 recipes) and fall off for longer ingredient lists.
- **Short titles get saved more often than long, descriptive ones.** This comes from a scatter plot with an OLS trendline; the project didn't quantify the effect size.
- **Breakfasts and drinks are the most "controversial" dish types**, with the highest dislikes-per-like ratio (≈ 0.15 and ≈ 0.14, vs. ≈ 0.10 for risotto; only recipes with > 100 likes).
- **Low-calorie recipes are the quickest to make:** 37% of them are "Express" (≤ 20 min), vs. 15% of high-carb recipes.
- **Calories can be predicted from macros:** a Random Forest on protein, fat and carbs reaches R² = 0.96 (RMSE 55.6 kcal), with fat as the main driver. This is expected; see [Limitations](#limitations).

## What I learned

Most recipe fields were not in the page HTML but in JSON hidden in the page source, so now I read the source before writing a scraper. I also learned to check what a grouping key really means: grouping by recipe name merged different recipes and made a false spike in a chart, so now I group by a unique ID such as the URL.

## More figures

![Heatmap of recipe counts by Dietary_Focus and Time_Effort](images/quick_healthy_heatmap.png)
*Recipe counts by nutrition category and preparation time. Low-calorie recipes lean toward "Express"; high-carb recipes toward "Standard" and "Time-Consuming".*

![Bar chart of dislikes per like by dish type](images/controversial_dish_types.png)
*Average dislikes per like by dish type (recipes with more than 100 likes). Bar colour is average cooking time; labels show average ingredient count.*

![Bar chart of ingredients with the highest average recipe calories](images/calorie_multiplier_ingredients.png)
*"Calorie multipliers": ingredients whose recipes have the highest mean calories (ingredients in more than 5 recipes). Sesame buns, pork fat (шпик) and pork shoulder lead the list.*

![Scatter plot of predicted vs. actual calories](images/calorie_model_pred_vs_actual.png)
*Random Forest calorie predictions vs. actual values on the test set. The red line marks a perfect prediction.*

All 17 figures saved in the notebook are in [`images/`](images/). The Plotly charts (title length vs. saves, the dish-type scatter, the nutrition-category pie) had no saved static images and are only visible when the notebook is run.

## Detailed results

### Hypothesis tests (α = 0.05)

| # | Question | Test | Result | p-value | Verdict |
|---|---|---|---|---|---|
| 1 | Do Italian and Russian recipes get different numbers of likes? | Welch t-test | Means 56.17 (Italian) vs. 41.25 (Russian), t = −2.45 | 0.014 | Reject H₀ |
| 2 | Do high-calorie recipes (> 400 kcal) get more likes than low-calorie ones (≤ 200 kcal)? | Welch t-test | Means 37.41 vs. 29.32, t = −2.95 | 0.003 | Reject H₀ |
| 3 | Are carbs related to the number of ingredients? | Spearman correlation | ρ = 0.10 | 8.5 × 10⁻²⁵ | Reject H₀, but the correlation is very weak |

### Calorie model

Random Forest regressor (100 trees), features `Protein`, `Fat`, `Carbs`, 80/20 train/test split (`random_state=42`).

| Metric | Value |
|---|---|
| R² (test) | 0.96 |
| RMSE (test) | 55.6 kcal |

| Feature | Importance |
|---|---|
| Fat | 69% |
| Carbs | 24% |
| Protein | 7% |

### Semantic search

The results were weak. These numbers come from the written report; the notebook's saved output only has the progress bars.

| Query | Top similarity | What came back |
|---|---|---|
| "ПП завтрак с яйцами" (healthy breakfast with eggs) | 0.62 | Liqueur and cocktail recipes |
| "еда для детей" (food for children) | 0.52 | Beer-based recipes and restaurant appetizers |

## Limitations

- **Small cuisine groups skew averages.** There are 90 cuisine labels, and 39 of them have fewer than 10 recipes. Averages per cuisine (in the EDA charts and the dashboard) for those groups are mostly noise.
- **Likes are extremely skewed** (median 5, mean 36.7, max 3,165). The t-tests compare means, which a handful of viral recipes can move. A rank-based test (Mann–Whitney U) would have been a better fit and wasn't run. Likes are also a snapshot: older recipes have had more time to collect them.
- **"Significant" isn't "strong".** Hypothesis 3's p-value is tiny because n ≈ 10,000, but ρ = 0.10 means carbs explain almost nothing about ingredient count. It doesn't really show that "diet food is simpler".
- **The "Quick & Healthy" result holds for low-calorie recipes, not clearly for high-protein ones.** In the heatmap, 21% of high-protein recipes are "Express" vs. 25% of high-fat ones.
- **The calorie model's R² = 0.96 is expected, not a discovery.** Calories are, by definition, roughly 4 × protein + 9 × fat + 4 × carbs (the Atwater factors), so any reasonable model on these three inputs scores well. The "fat is the main driver" result partly reflects fat's 9 kcal/g weight. The interesting part is the residuals: the points far from the line are probably recipes with inconsistent nutrition data on the site.
- **Semantic search didn't work well.** Healthy-breakfast and kids' queries returned cocktails and beer recipes with low similarity scores. The report blames a drink-heavy dataset, but drinks are only about 5% of recipes. The cause is more likely the setup: whole recipe texts embedded with a small model that reads only the start of each text, and short queries compared with long documents. This was not investigated further.
- **The ingredient analysis is approximate.** Ingredients were split on commas and lowercased, so variants of one ingredient aren't merged.
- **Dish type is wrong for 62 rows (0.6%)** because it was joined from a separate links file by row position.
- **The notebook isn't fully reproducible from this repo.** See [How to run](#how-to-run).

## Power BI dashboard

The team also built a four-page Power BI dashboard on the final dataset:

1. Overview: total recipes, average likes and saves, recipe counts and average likes by cuisine.
2. Dish types: share of dish types and time-effort categories, recipes per dietary focus, average likes per dish type.
3. Cuisine × dish type matrix, protein by dish type, duration by dish type, time effort by dish type.
4. Dietary focus breakdown and a dietary focus × time effort matrix.

The `.pbix` file isn't in this repository, because its data model includes the full recipe texts from eda.rambler.ru (see [Data](#data)). **It's available on request:** open an issue or contact the authors. You need [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows) to open it.

## How to run

```bash
git clone https://github.com/BLESSING-F/glaze-of-glory.git
cd glaze-of-glory
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/glaze_of_glory_analysis.ipynb
```

There are two notebooks:

- [`notebooks/Glaze_of_glory_code_original.ipynb`](notebooks/Glaze_of_glory_code_original.ipynb) is the notebook as submitted, with all code and outputs unchanged. Only invalid Colab metadata (widget state and one stray output field) was removed so that it renders on GitHub.
- [`notebooks/glaze_of_glory_analysis.ipynb`](notebooks/glaze_of_glory_analysis.ipynb) is a cleaned copy with the same code and outputs. The only changes: the Colab `!pip install` and `files.upload()` cells are replaced by comments, file paths point to `../data/`, the trailing empty cell and the Colab/widget metadata are removed, and invalid output metadata is fixed. The analysis logic is unchanged, except for the ingredient-count chart in cell 85 (see Figures).

What runs from the files in this repo:

| Section | Runs? | Notes |
|---|---|---|
| Scraping (cells 0–19) | No, and please don't | Needs intermediate link files that aren't included, and would hit eda.rambler.ru. |
| Cleaning and feature engineering (cells 21–63) | No | Needs the raw scrape (`eda_full_dataset.csv`) and `recipe_links.csv`. |
| EDA and visual questions (cells 64–103) | Partly | Cells reading `recipes_clean.csv` (including cell 85) run with the full dataset, which isn't published; with `sample_100.csv` the code runs but the numbers differ. The other ingredient charts (cells 79, 88, 96, 99) need `exploded_ingredients.csv` / `df_exploded` from the feature-engineering section. Cell 99 also expects a `Dish_Type` column that the saved code doesn't add to that table, so it wouldn't run unchanged even with the full pipeline. |
| Hypothesis tests (cells 104–115) | With the full dataset | Reproduces the same statistics. |
| Calorie model (cells 116–119) | With the full dataset | Reproduced R² = 0.96 and RMSE = 55.56 kcal (55.60 in the saved output; the small difference is probably due to library versions). |
| Semantic search (cell 121) | No | Embeds the `Text` column, which isn't published. |

Run cells 22–24 or 42 (imports only) first if you start from the EDA section.

## Repository structure

```
glaze-of-glory/
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│   ├── README.md                 # data dictionary
│   └── sample_100.csv            # 100-recipe sample (the full dataset isn't published)
├── notebooks/
│   ├── Glaze_of_glory_code_original.ipynb
│   └── glaze_of_glory_analysis.ipynb
├── reports/
│   ├── Glaze_of_glory_report.pdf          # 15-page written report
│   └── Glaze_of_glory_presentation.pdf    # 10-slide presentation
└── images/                       # figures extracted from the notebook
```

## Team

Team project for a university data-analysis course at SDU, 2026.

| Name | Role |
|---|---|
| Feruza Shamshimetova | Scraping, visualizations, insights |
| Fazilat Kholmirzayeva | Data cleaning, exploratory data analysis (EDA) |
| Akmeir Amirseit | Machine learning (ML) models |
| Dana Beisbayaeva | Power BI visuals, report |

## License

The code and the team's own materials are released under the [MIT License](LICENSE). The recipe data comes from eda.rambler.ru, and the recipe content belongs to its owners. It is not covered by the MIT License.
