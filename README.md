# Agriculture Commodity Price Prediction

Predict the **modal price** of agricultural commodities in Indian markets with regression.

## Data (not included)
Put `Date-Wise-Prices-all-Commodity.xlsx` in this folder.
The notebook was built on the Kaggle dataset named *prices-of-all-agricultural-commodity*.
Columns used: State, District, Market, Commodity, Variety, Grade, Arrival_Date,
Min / Max / Modal price.

## Approach
- Encode State, District, Market, Grade with `LabelEncoder`; Commodity and Variety with target encoding
- Check correlation, OLS summary, and multicollinearity (VIF)
- Add a `min_max_ratio` feature and drop raw min / max price
- Compare Linear, Ridge, and Lasso regression by RMSE (train vs test)

## Run
```bash
pip install -r requirements.txt
jupyter notebook agriculture-commodity-price-prediction.ipynb
```
