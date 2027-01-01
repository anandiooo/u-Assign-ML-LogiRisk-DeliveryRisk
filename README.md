# LogiRisk

A Streamlit dashboard that predicts whether an e-commerce delivery will arrive late.

Machine Learning assignment at BINUS University.

## What you can do

- **Explore** the shipping data with interactive charts
- **Preprocess** it: handle outliers, engineer features, and balance the classes
- **Train and compare** Random Forest and XGBoost
- **Predict** the risk for a delivery

## Results

Test scores of the saved models, using a 20% test split:

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Random Forest | 0.602 | 0.708 | 0.345 | 0.464 |
| XGBoost | 0.588 | 0.624 | 0.442 | 0.518 |

Both models miss more than half of the positive cases, so treat this as a learning project and not something to rely on. XGBoost has the better balance between precision and recall.

## Getting started

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Project structure

```text
data/              E-commerce shipping dataset (about 11,000 orders)
models/            Saved models, preprocessor, and metrics
src/data_make.py   Loading and cleaning
src/featurize.py   Feature engineering
src/train.py       Training and evaluation
src/predict.py     Predictions
streamlit_app.py   Dashboard
```
