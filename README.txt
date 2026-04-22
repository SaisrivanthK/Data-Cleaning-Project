 📊 Data Processing Pipeline

This project performs basic data preprocessing and feature engineering on a dataset using Python and pandas.

🧾 Tasks Performed

* Loaded dataset from an Excel file using pandas
* Inspected data using `head()`, `tail()`, and `info()`
* Identified missing values in key columns
* Handled missing data:
  * Used **midhinge (Q1 + Q3)/2** for numerical features
  * Used **mode** for categorical/discrete features
* Verified that missing values were successfully filled
* Created a new feature:
  * `wellness_balance_ratio` (based on activity, sleep, stress, and anxiety)
* Applied **feature scaling:
  * Centered multiple columns by subtracting their median

⚙️ Tools Used

* Python
* pandas

🚀 Outcome

Cleaned, transformed, and feature-enhanced dataset ready for further analysis or modeling.


