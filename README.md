# Nutrition MILP Model
A Mixed Integer Linear Programming (MILP) model to design a cost-effective weekly nutrition plan that meets all NHS-recommended dietary requirements — built for international students at the University of Bristol using Python.

## Problem Statement
Over 33% of University of Bristol students are international, many of whom are unfamiliar with UK supermarket prices and food availability. This leads to over-reliance on processed food and takeaways, negatively impacting health, finances, and academic performance. This project applies Linear Programming and MILP to a curated list of 42 NHS-recommended whole foods to identify the optimal weekly grocery basket — one that meets all nutritional requirements under a realistic student budget, priced from Sainsbury's.

## Dataset
- **Source:** Public Health England (2021) — McCance and Widdowson's Composition of Foods; Sainsbury's website (prices); Public Health England (2016) — Government Dietary Recommendations
- **Scope:** 42 whole food items with per-100g nutritional profiles and per-100g prices, covering 30 nutritional variables across macronutrients, vitamins, and minerals
- **Preparation:** Raw multi-sheet Excel data cleaned, merged, and feature-engineered across 4 preparation notebooks in `dataset - preparation/`

## Key Analyses

### 1. MILP Model Formulation
- **Objective:** Minimise total weekly food cost — `Minimise p = Σ xᵢ · yᵢ` where `xᵢ` is daily intake (100g) and `yᵢ` is price per 100g
- **Decision variables:** Daily intake of fruits, vegetables, red meat, and staple foods (continuous); binary indicator variables for fruit and vegetable portion thresholds (≥ 80g)
- **30 nutritional constraints** with lower and upper bounds based on NHS/Public Health England recommendations for males and females aged 19–64, covering:

| Nutrient Group | Examples |
|---|---|
| Macronutrients | Energy (2500–2750 kcal), Protein (55.5–138g), Fat (44–97g), Carbohydrates (≥333g) |
| Fats | Saturated fat (≤31g), Polyunsaturated fat (16.2–19.8g), Monounsaturated fat (32.4–39.6g) |
| Micronutrients | Vitamin A, B6, B12, C, D, Thiamin, Riboflavin, Niacin, Folate |
| Minerals | Iron, Calcium, Magnesium, Zinc, Copper, Iodine, Selenium, Potassium, Phosphorus |
| Other | Dietary fibre (30–70g), Free sugars (≤33g), Salt (≤6g) |

### 2. Food Group Diversity Constraints
Additional constraints were enforced to ensure a realistic, balanced meal plan rather than a single-food solution:
- Fruits and vegetables must make up at least **1/3 of total weekly food intake**
- Red meat intake capped at **≤ 70g per day** (Public Health England, 2018)
- Staple foods (rice, bread, pasta) must make up at least **1/3 of total weekly food intake**
- At least **5 types of fruits and vegetables** with more than 80g each must be consumed daily (NHS 5-a-day rule)

### 3. Optimal Solution
The model produced an optimal weekly grocery list at a **minimised cost of £24.27 per week** — significantly below the UK student average of £36/week:

| Food Item | Weekly Quantity |
|---|---|
| Avocado | 1160.77g |
| Carrots | 900.89g |
| Onions | 1946.10g |
| Peas | 29.73g |
| Eggs | 311.23g |
| Milk (semi-skimmed) | 1641.01g |
| Cheese (hard) | 13.60g |
| Rice (long grain) | 1921.94g |
| Potatoes | 1488.59g |
| Pasta (wholewheat) | 602.10g |
| Sunflower oil | 122.41g |
| Salt | 14.49g |

Fruits and vegetables (avocado, carrots, onions, peas) total ~4,000g — satisfying the ≥1/3 constraint. Staple foods (pasta, potatoes, rice) also total ~4,000g — satisfying the staple food constraint. Total weekly food weight: ~12,000g.

### 4. Sensitivity Analysis
The LP relaxation of the MILP model was used to perform sensitivity analysis, revealing the shadow prices and allowable ranges for each food item:
- **High shadow price items (cost-sensitive):** Cheese (0.775), Eggs (0.42), Lamb (1.33–1.5), Blackberries (1.4) — quantities of these must be carefully managed to avoid overloading the budget
- **Cost-efficient items with low/negative shadow prices:** Avocado (−0.788), Milk (−0.128), Cabbage (0.017), Bananas (0.089), Potatoes (0.08), Pasta (0.056) — these provide strong nutritional value at minimal cost impact
- **Substitute options identified** for each food item where quantities cannot be met (e.g. Carrots → substitute for most fruits; Peas → substitute for most vegetables; Bacon/Cabbage → substitute for staples)

## Key Findings
- The MILP model achieves full NHS nutritional compliance at £24.27/week — a 32.6% saving versus the average UK student grocery spend of £36/week
- Whole foods such as eggs, milk, rice, potatoes, and pasta form the cost-efficient backbone of the plan
- Cheese and eggs, while nutritionally valuable (calcium and protein), carry the highest shadow prices and are the most cost-sensitive items in the plan
- The 5-a-day binary constraint (indicator variables) is what forces model realism — without it, a purely LP solution would concentrate intake into the cheapest single nutrient source
- Sensitivity analysis provides students with flexible substitute options, making the plan adaptable to personal preference and availability without sacrificing nutritional balance

## Tech Stack
- **Language:** Python
- **Libraries:** `PuLP`, `pandas`, `numpy`, `openpyxl`
- **Environment:** Jupyter Notebook / Google Colab
- **Techniques:** Mixed Integer Linear Programming (MILP), LP Relaxation, Sensitivity Analysis, Shadow Price Analysis, Data Normalisation

## How to Run
1. Clone the repo
```bash
git clone https://github.com/GokulKumar-7/nutrition-milp-model.git
cd nutrition-milp-model
```
2. Install dependencies
```bash
pip install pulp pandas numpy openpyxl jupyter
```
3. Run data preparation notebooks in order (parts 1–4) from `dataset - preparation/`
4. Open `MILP/Part1_MILP_(per_day) Male.ipynb` and run all cells to see the optimal solution
5. Open `Sensitivity Analysis/Part2_LP_+_Sensitivity_analysis_(per_day)_Male.ipynb` for shadow price analysis

## Conclusion
Using MILP, this project demonstrates that a nutritionally complete weekly diet aligned with NHS guidelines is achievable at £24.27 — well within a typical student budget. The model goes beyond simple cost minimisation by enforcing diversity constraints that mirror real-world dietary guidance, producing a plan that is both mathematically optimal and practically usable. The sensitivity analysis layer adds substitute options, making the model a genuinely actionable tool for students arriving in the UK for the first time.
