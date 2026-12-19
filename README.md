# Customer Satisfaction Towards Online Shopping

Business Research project – BBA 5th Semester, Chanakya University (Nov 2025). Faculty guide: Anusha Sabhahit.

## Objective
Measure customer satisfaction with online shopping and find which factors (product quality, delivery, return ease, customer service, value vs offline) are linked to it.

## Data
Primary survey via Microsoft Forms – **20 respondents**, 10 close-ended questions, convenience sampling (mostly students/young shoppers). Respondent names have been removed from the shared data.

## Tools
Excel (descriptive statistics, correlation, regression, ANOVA, dashboard) · RStudio (correlation matrix, regression, ANOVA) · Tableau

## Key results
- 14 of 20 respondents were satisfied, 6 neutral, none dissatisfied. Amazon and Flipkart were the most preferred platforms (6 each).
- Highest average rating: Customer Service (3.7). Lowest: Product Quality (2.25) and Value vs Offline (2.35).
- R correlations with overall satisfaction: Return Ease **0.44**, Value vs Offline **0.32**, Product Quality **–0.26**, Customer Service 0.04.
- Regression (R): R² = 0.466, adjusted R² = 0.154; no predictor statistically significant.
- Excel one-way ANOVA across the satisfaction factors: F = 7.55, p ≈ 8.4 × 10⁻⁸, so respondents rate different factors very differently.
- R ANOVA by platform: p > 0.05, so no significant difference in overall satisfaction between platforms.

## Limitations
Only 20 respondents and convenience sampling, so results are indicative, not generalisable. Ordinal Likert data and many predictors for a small sample limit the regression.

## Files
- `Customer_Satisfaction_Report.pdf` – full report
- `Customer_Satisfaction_final_Project_Presentaion_BR.pptx` – presentation
- `survey_cleaned_anonymised.csv` – coded survey responses (questionnaire in the report)
