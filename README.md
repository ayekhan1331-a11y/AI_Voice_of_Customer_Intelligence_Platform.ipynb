# Voice of Customer Intelligence Platform

A Python notebook that combines customer feedback from three sources into one dataset and runs a first analysis pipeline on it: complaint categories, severity, a negative-feedback risk model, complaint search and a monthly volume forecast.

## Project overview

Average ratings (CSAT or NPS) show that customers are unhappy, but not why. This project combines Amazon reviews, Google Play reviews and Twitter customer support posts into a single dataset of **33,643 records**. It then groups complaints, scores how severe they are and models the risk of negative feedback.

The notebook is an applied exploration. Several steps use simple rules instead of trained language models. The limitations are listed below.

## Data

| Source | File used in the notebook |
|---|---|
| Amazon reviews | `Amazon_Reviews.xlsx` |
| Google Play Store reviews | `Play store reviews.xlsx` |
| Twitter customer support posts | `Twitter Customer Services.xlsx` |

The three files are standardised to a common schema (`feedback_id`, `source`, `created_at`, `rating_score`, `feedback_text`), combined and cleaned (rows without feedback text are dropped, links, mentions and non-letter characters are removed from the text).

## What the notebook does

| Step | Method |
|---|---|
| 1. Sentiment label | Derived from the star rating (4 or 5 = positive, 3 = neutral, below 3 = negative). Twitter support posts have no rating and are treated as negative. |
| 2. Complaint categories | Keyword rules (delivery, refunds, app crashes, payments, general queries) |
| 3. Monthly trends | Complaint counts per month and category |
| 4. Severity score | Rule-based (low, medium, high, critical) from category and keywords |
| 5. Root cause label | Fixed mapping from category to a likely cause |
| 6. Executive summary | Template filled with counts and percentages from the data |
| 7. Negative-feedback risk | Random forest classifier using text length, category and severity. The predicted probability is used as a risk score. |
| 8. Complaint search | TF-IDF vectors with cosine similarity (keyword-based search) |
| 9. Volume forecast | Random forest regressor on the month index, predicting next month's complaint count |
| 10. Dashboard | Seaborn and Matplotlib panels: sentiment by source, complaint categories, severity, risk levels |

## How to run

1. Open the notebook in Google Colab.
2. Upload the three data files above.
3. Run the notebook from top to bottom. The first part creates `Unified_Voice_of_Customer_Dataset.csv`, which the analysis cells then load.

Libraries: pandas, NumPy, scikit-learn, Matplotlib, Seaborn.

## Limitations

- Sentiment labels come from star ratings, not from a language model. Twitter posts are labelled negative by assumption.
- Categories, severity and root causes are rule-based, so they depend on the chosen keywords.
- The risk model predicts negative feedback. It is not a churn model, because the data has no churn labels.
- The risk model has no reported evaluation (no held-out metrics are shown), and its features come from the same rules that created the labels.
- The forecast uses only the month index as input and has not been validated against a baseline.
- Search is keyword-based (TF-IDF), not semantic.

## Next steps

- Replace rule-based sentiment and categories with trained models, for example a pretrained transformer or topic modelling, and compare them with the rule-based version.
- Report proper evaluation (train/test split, precision, recall, F1) for the risk model.
- Validate the forecast against a time series baseline such as seasonal naive or ARIMA.
- Add real churn or repeat-contact labels if such data becomes available.
