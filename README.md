# Used Car Price Prediction (Linear Regression)

Coursework project from NTI. It predicts the listed price of a used car in India from its age, mileage, fuel type, transmission, make, power and size.

## Dataset (not included)
The notebook expects a file named `car details v4.csv` (used cars from CarDekho, about 2000 rows). It is a public dataset on Kaggle, commonly published as "Car details v4" or under the "Vehicle dataset from CarDekho" collection. Search Kaggle for `car details v4.csv` and check the licence there before reusing it. Download it and put it next to the notebook, or in a `data/` folder. The CSV is not committed to this repo.

Columns used: Make, Year, Kilometer, Fuel Type, Transmission, Location, Color, Owner, Seller Type, Drivetrain, Height, Seating Capacity, Fuel Tank Capacity, plus Length, Width and Max Power (combined into `Power Area Product`). Price is the target.

## Method
1. Row-wise cleaning only before the split (parse `Max Power`, car age from Year, drop rows with no power value).
2. Train/test split (80/20) **before** any outlier handling.
3. IQR outlier bounds on `Kilometer` and `Power Area Product` are computed on the **training rows only** and applied to the training rows only. The test rows are never filtered.
4. Target is `log(Price)`. Features: log of Kilometer and of Power Area Product, median imputation and scaling for numbers, most-frequent imputation and one-hot for categories, all inside a scikit-learn Pipeline fitted on training data.
5. Models: **baseline that predicts the training mean**, and Linear Regression.
6. Evaluation: one hold-out split and **5-fold cross-validation** (everything, including outlier bounds, refitted inside each fold).

## How metrics are labelled
- `R2_log_price`, `adjR2_log_price`, `RMSE_log`: measured on log(price), the scale the model is trained on. A high number here does not mean the same thing as a high R2 on actual prices.
- `R2_INR`, `RMSE_INR`, `MAE_INR`: measured on original prices in INR after `exp()` of the prediction.
- Always compare the model with the mean baseline.

## Results
**No result values are stated here on purpose.** The dataset is not in this repo, and the earlier version of this notebook reported an R2 of 0.9493 that was calculated on log price, from a split where outliers were removed before splitting. That figure should not be reused. Run the notebook on the dataset to get the hold-out and cross-validation tables, then copy the numbers into this section with their labels.

## Limitations
- Linear model only (plus the baseline). No tree models or tuning.
- Predicting with `exp(log prediction)` gives a typical price rather than an average, so INR metrics are approximate.
- Dropping outliers from the training data makes the model fit typical cars better. Test rows keep their outliers, so errors on extreme cars will be larger.
- Listed prices, not final sale prices.

## Run it
```
pip install -r requirements.txt
jupyter notebook car_price.ipynb
```
Code was checked to run end to end on a small made-up table with the same column names. It has not been run on the real CSV by the person who prepared this version.
