[Google Colab Link](https://colab.research.google.com/drive/17fCmYYVlWEm81jKWeIlLoVmi8-5Skf_z)


- Quantified the GDP of 10+ countries over the years 2020 - 2024 had Covid not happened by creating a counterfactual world.
- Obtained various economic indicators for the countries of interest such as GDP (%), unemployment rate, employment to population ratio, population, real interest rate and inflation. These were used as features to predict the actual GDP ($) target column.
- Pre-processing: Converted the wide datasets to long individually, changed year to numeric format and handled missing values using foward and backward fill by country. 
- Created a huge dataset by combining these based on country code and year. The data from year 2008 - 2019 was used as training dataset and 2020 - 2024 was used as the actual values to compare against.
- Normalized all the columns using Z-Score normalization since the values had extremely different ranges, so there is no bias during training.
- Created X_predicted values for post 2020, to use as features for predictions in the counterfactual world. This was done by fitting the curve using Linear Regression, Ridge, Random Forest, XGBoost and ARIMA. By dividing data using time series split, cross validation scores were calculated for each model for each feature over 5 folds. Based on the RMSE scores of the validation sets, ensemble values were calculated using weighted average. The lower the RMSE, higher the weight for the model prediction. This ensemble value was used as the final X_predicted value from 2020 - 2024.
- The X_predicted of each feature was merged to form the post-covid counterfactual dataset.
- Using the combined pre-covid dataset, the same 5 models and ensemble was used to train the models. The trained ensemble model was then used to predict the values of the counterfactual world where Covid did not happen.
