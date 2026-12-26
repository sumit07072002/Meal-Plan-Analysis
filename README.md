**Nutrition, Meal Timing & Blood Sugar Regulation Analysis**
A comprehensive data analysis project exploring the relationship between meal composition, nutrient density, meal timing, demographic factors, and blood sugar regulation. The goal is to generate actionable insights for personalized dietary recommendations, particularly for individuals with diabetes or pre-diabetes.

**Business Problem**
This case study investigates the powerful link between nutrition, meal timing, and blood sugar regulation. By analyzing meal composition, nutrient density, and demographic factors, it uncovers how different foods and eating patterns impact blood sugar levels. The objective is to provide healthcare professionals and digital health platforms with evidence-based insights to design more effective meal plans that stabilize blood sugar and improve health outcomes.

**Dataset Overview**
The analysis uses three CSV files (available via the linked Google Drive folder):

**users.csv:** Client demographics and diabetic status (15 users)
**meals.csv:** Meal records with nutritional information (carbs, protein, fat, fiber, sugar), meal type, and timing (~1,620 records)
**blood_sugar.csv:** Blood sugar level measurements linked to meals
**Key columns:**

user_id, meal_id, meal_type (Breakfast, Lunch, Dinner, Snack), meal_time, meal_hour, day
Nutrient columns: carbs (g), protein (g), fat (g), fiber (g), sugar (g)
blood_sugar_level, gender, diabetic_status
Data Quality & Consistency Checks
Meal Completeness Analysis
Expected complete data: 15 users × 30 days × 4 meals = 1,800 records
Actual records: 1,620
Missing records: 180
**Finding:** 3 clients (user_ids 5, 6, 11 — 20% of users) have only Lunch and Snack for all 30 days. Breakfast and Dinner are completely missing.
**Implication:** These incomplete records can bias analyses of full daily intake or meal-type effects. Consider excluding these users from certain analyses or treating their data as partial.
**Additional Cleaning Performed**
Missing values: ~5% nulls in nutrient columns (carbs, protein, fiber, sugar) imputed using column medians (distributions were relatively symmetric).
Negative values: Checked across nutrient columns and addressed.
Meal timing validation: Flagged and corrected times outside expected windows (Breakfast 7–9, Lunch 12–14, Snack 16–18, Dinner 19–22) using median hour imputation by meal type.
Blood sugar outliers: ~49 extreme values identified via IQR method and replaced with median blood sugar by user_id + meal_type.
**Key Analyses & Features Engineered**
1. Nutrient Density
nutrient_density = (protein + fiber) / (carbs + fat)
Higher values indicate more beneficial nutrients relative to energy-dense components.

2. Meal Composition Scores
meal_composition_score_cp = carbs / protein
meal_composition_score_cfat = carbs / fat
3. Daily Carbohydrate Load
Total carbs consumed per user per day (total_carbs_a_day).

4. Heavy Meal Days
Days where total protein + fiber intake exceeds the 80th percentile. Counted as unique days per user.

5. Blood Sugar Variability (BSV)
Standard deviation of blood sugar levels across meals for each user on a given day.

6. Blood Sugar Impact Score (BSIS)
BSIS = blood_sugar_level * nutrient_density
7. Demographic & Status Comparisons
Average and median blood sugar by gender
Average blood sugar by diabetic status (Non-Diabetic, Pre-Diabetic, Diabetic)
8. Timing Analysis
Average blood sugar by 2-hour meal time bins.

9. Correlation Analysis
Heatmaps showing relationships between nutrients (carbs, protein, fat, fiber, sugar) and average blood sugar, plus composition scores.

**Key Insights**
Moderate positive correlations (~0.25–0.29) exist between total nutrient intake (especially carbs, sugar, and fat) and average blood sugar. Nutrients are highly inter-correlated with each other.

Nutrient density and composition ratios provide more actionable signals than absolute totals. Increasing the proportion of protein and fiber relative to carbs/fat is a practical lever for better meal quality.

Meal timing matters. Blood sugar varies across the day; consistent timing within physiological windows reduces variability.

Diabetic status and gender show clear differences in blood sugar levels, supporting the need for stratified recommendations.

Blood Sugar Variability (BSV) and Heavy Meal Days help identify users who may benefit most from structured interventions.

Data incompleteness (20% of users missing breakfast and dinner) must be accounted for to avoid biased conclusions.

**Actionable Recommendations**
For Healthcare Professionals
Prioritize improving the (protein + fiber) / (carbs + fat) ratio in meals.
Enforce consistent meal timing within validated windows.
Monitor daily carbohydrate load and Blood Sugar Variability.
Stratify advice by diabetic status and gender.
Use BSIS to rank and provide feedback on meal quality.
For Digital Health Platforms
Implement real-time nutrient density and BSIS scoring.
Alert users on irregular meal timing or high daily carb loads.
Provide dashboards for BSV, heavy meal day frequency, and composition scores.
Offer automated meal suggestions optimized for nutrient density.
Project Structure (Suggested)
├── data/
│   ├── users.csv
│   ├── meals.csv
│   └── blood_sugar.csv
├── notebooks/
│   └── analysis.ipynb
├── src/
│   └── cleaning.py
├── reports/
│   └── Blood_Sugar_Nutrition_Analysis_Report.pdf
└── README.md
How to Reproduce
Download the datasets from the Google Drive folder.
Place them in a data/ directory.
Run the analysis steps outlined above (or use the accompanying notebook).
Key libraries: pandas, numpy, matplotlib, seaborn, scipy.
Limitations
Incomplete meal records for 20% of users.
Outlier imputation and timing corrections introduce some assumptions.
Correlations do not imply causation.
Limited sample size (15 users).
License
This analysis is for educational and research purposes.

Note: This README synthesizes findings from iterative data cleaning, feature engineering, distributional analysis, correlation studies, and subgroup comparisons performed on the meals, blood sugar, and users datasets.

