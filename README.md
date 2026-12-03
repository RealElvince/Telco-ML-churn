## About The Datasest

* Predict behavior to retain customers. You can analyze all relevant customer data and develop focused customer retention programs.

## Content

Each row represents a customer, each column contains customer's attributes described on the column Metadata.

The data set includes information about:

* Customers who left within the last month – the column is called Churn.
* Services that each customer has signed up for – phone, multiple lines, internet, online .security, online backup, device protection, tech support, and streaming TV and movies.
* Customer account information – how long they've been a customer, contract, payment method, paperless billing, monthly charges, and total charges.
* Demographic info about customers – gender, age range, and if they have partners and dependents.


## Exploratory Data Analysis
* based on the .describe (and exploration) we can see that most categorical variables have between 2, 3, or 4 categories.
* So for those that only have 2 (binary) let's just replace by 0 and 1.
* For those that have 3 or 4 we can do One-Hot encoding.


## Binary Encoding
* We select the binary categorical columns—`gender`, `Partner`, `Dependents`, `PhoneService`, `PaperlessBilling`, and `Churn`—for encoding.
* We map `Yes` and `Male` values to `1`, and `No` and `Female` values to `0` so models can process them numerically.

## One-Hot Encoding
* We select the multi-category columns—`MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`, `Contract`, and `PaymentMethod`—that have more than 2 categories.
* We apply One-Hot Encoding using `pd.get_dummies()` with `drop_first=True` to convert them into numerical dummy variables while avoiding multicollinearity.


## Data Cleaning
* We convert the `TotalCharges` column to a numeric data type using `pd.to_numeric()` with `errors="coerce"` so non-numeric values become `NaN`.
* We drop the `customerID` identifier column since it does not contribute to predictive modeling.
* We select all boolean columns and convert `True`/`False` values into `1` and `0` integers using `.astype(int)`.


## Correlation Matrix of Features with Churn
Negative (lower value → less likely to churn):
* tenure (-0.35) → Customers who stay longer are less likely to churn.
* Contract_Two year (-0.30) → Customers on long-term contracts churn much less.
* Contract_One year (-0.18) → Same trend but weaker than two-year contracts.

Positive (higher value → more likely to churn):
* InternetService_Fiber optic (+0.31) → Fiber optic users churn more in this dataset.
* PaymentMethod_Electronic check (+0.30) → Customers paying electronically via check churn more.
