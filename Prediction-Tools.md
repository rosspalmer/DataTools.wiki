##Linear Regression

Python package: [statsmodels.regression.linear_model.OLS](http://statsmodels.sourceforge.net/stable/generated/statsmodels.regression.linear_model.OLS.html#statsmodels.regression.linear_model.OLS)

Internal label: `linear`

###Inputs

`linear(data_name, x_col, y_col, alpha=0.05, display=False)`

- `data_name`: name of uploaded external dataset
- `x_col`: single or list of header names for independent variables in external dataset
- `y_col`: single header name for dependent variables in external dataset
- `alpha`: alpha value used for calculating confidence intervals

###Returned Data

**ANOVA summary table:** `anova`

_Returns one row per test_

- `test_id`: test identification number
- `n_var`: total number of independent variables
- `n_obs`: total number of observations
- `r_squared`: R-squared value
- `adj_r_squared`: adjusted R-squared value
- `f_stat`: F statistic
- `prob_f_stat`: probability for F statistic

**Coefficent (variable) table:** `coeff`

_Returns number of rows equal to number of independent variables per test_

- `test_id`: test identification number
- `name`: independent variable name
- `coeff`: coefficient value for variable in fitted model
- `std_err`: standard error for variable
- `t`: t-test value for variable
- `p`: p-value for variable
- `alpha`: alpha value used in calculating confidence intervals
- `conf_l`: Lower bound of confidence interval for variable coefficient
- `conf_h`: Upper bound of confidence interval for variable coefficient

**Input data and prediction table:** `data`

_Returns number of rows equal to number of data rows per test_

- `test_id`: test identification number
- x (independent) data columns
- y (dependent) data column
- `prediction`: fitted model prediction of y value given x inputs

###Unused methods/parameters

- `hasconst`
     - **Method:** Base class
     - **Description:** Indicates whether the RHS includes a user-supplied constant. If True, a constant is not checked for and k_constant is set to 1 and all result statistics are calculated as if a constant is present. If False, a constant is not checked for and k_constant is set to 0.

- `method`
     - **Method:** `fit`
     - **Description:** Can be “pinv”, “qr”. “pinv” uses the Moore-Penrose pseudoinverse to solve the least squares problem. “qr” uses the QR factorization.
     - Currently, only the default `pinv` option is available

- `cov_type`
     - **Method:** `fit`
     - Currently, only the default `nonrobust` option is available

- `cov_kwds`
     - **Method:** `fit`
     - Currently, only the default `None` option is available

- `use_t`
     - **Method:** `fit`
     - Currently, only the default `None` option is available

- `fit_regularized([method, maxiter, alpha, ...])`
     - **Description:** Return a regularized fit to a linear regression model

- `from_formula(formula, data[, subset])`
     - **Description:** Create a Model from a formula and dataframe

- `hessian(params)`
     - **Description:** The Hessian matrix of the model

- `information(params)`
     - **Description:** Fisher information matrix of model. Returns -Hessian of loglike evaluated at params

- `loglike(params)`
     - **Description:** The likelihood function for the clasical OLS model

- `score(params)`
     - **Description:** Score vector of model. The gradient of logL with respect to each parameter

###Future Features

- Automatically convert a categorical column to a set of binary columns
- Add Variance Inflation Factor (VIF) test
- Output plots for checking assumptions

##Logistic Regression

##K-Nearest Neighbour

