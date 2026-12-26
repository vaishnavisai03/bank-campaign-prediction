# Bank Campaign Subscription Prediction & Analytics

A small-to-medium MSc Computing in AI portfolio project using the UCI Bank Marketing dataset.

## Business problem
Predict whether a client subscribed to a term deposit after a direct marketing campaign. The project demonstrates data cleaning, exploratory data analysis, statistical summaries, classification, model evaluation and visualisation.

## Skills demonstrated
- Python, Pandas and NumPy
- Data quality checks and preprocessing
- Exploratory data analysis and statistical summaries
- One-hot encoding and feature scaling
- Logistic Regression and Decision Tree classification
- Stratified train/test split
- Accuracy, precision, recall, F1-score, ROC-AUC and confusion matrix
- Data visualisation with Matplotlib and Seaborn
- Awareness of class imbalance and data leakage

## Dataset
UCI Machine Learning Repository – Bank Marketing (dataset ID 222).
https://archive.ics.uci.edu/dataset/222/bank+marketing

The notebook downloads the official UCI archive automatically when run in Google Colab or Jupyter with internet access. The data is not redistributed in this repository.

## Run
1. Open `notebooks/bank_campaign_prediction.ipynb` in Google Colab or Jupyter.
2. Run all cells from top to bottom.
3. The first data-loading cell downloads and extracts the dataset.

## Important modelling choice
The `duration` variable is excluded because call duration is only known after the call. Including it would leak information into a model intended to support pre-contact targeting.

## Limitations
The data comes from historical campaigns of a Portuguese banking institution. The model is educational and should not be used for real customer decisions without further validation, fairness review, privacy assessment and monitoring.

## Citation
Moro, S., Rita, P. and Cortez, P. (2014). *A data-driven approach to predict the success of bank telemarketing*. Decision Support Systems, 62, 22–31.

Moro, S., Rita, P. and Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
