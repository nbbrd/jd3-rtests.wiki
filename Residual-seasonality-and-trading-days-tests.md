# Residual seasonality and trading days tests

### Description

We provide the new residual seasonality and residual trading days tests. The residual seasonality tests consists in QS (Ljung-Box like) test computed at seasonal lags and in F tests computed on the coefficients of seasonal dummies. 
The residual trading days test is a F Test computed on the coefficients of full trading days variables (contrasts).

### Usage

jd3_seasonality_FTest<-function(series, period, ar, nyears)

jd3_seasonality_QSTest<-function(series, period, nyears)

jd3_td_FTest<-function(series, ar, nyears)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| series | time series ou array of data being tested|  | The time series cannot contain missing values |
| period | the periodicity being tested | 0 | If period is 0, series must be a time series and its frequency is used | 
| ar | Model of the series | TRUE | When TRUE, the model used for the F Test is an OLS model with mean and series(t-1); when FALSE, the model is an OLS model on the series differenced once and corrected for mean |
| nyears | Number of last years considered in the tests | 0 | When nyears is 0, all the series is considered |
 
### Returned value

The returned value is an array with the Value and the P-Value of the test. The (asymptotic) distribution of the test is returned as an attribute.