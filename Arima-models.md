# Arima models

### Description

Estimation of SARIMA models.

The maximum-likelihood estimation is done as follows: the likelihood is computed by means of the Kalman filter (fast Chandrasekhar algorithm); the missing values are estimated using the additive outliers approach; the regression coefficients are computed by means of the QR algorithm (Householder without pivoting) and concentrated out of the likelihood. Finally, the maximum of the likelihood is found using the Levenberg-Marquardt algorithm. 

This approach is similar to the algorithm developed in TRAMO (See Gomez-Maravall)

### Usage 

jd3_arima<-function(y, order, seasonal, xreg, mean)

This routine corresponds to the R native function "arima".

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | time series being estimated |  | The time series can contain missing values (NaN) |
| order | regular orders (P, D, Q) | default: (0,1,1)| |
| seasonal| seasonal orders (BP, BD, BQ)| default: (0,1,1)| The period is defined by the frequency of the series|
| xreg | matrix if the regression variables| NULL | NOT IMPLEMENTED |
| mean | mean correction | FALSE | |

### Methods

The following generic functions can be called on jd3_arima outputs

|Methods|Description|
|-|-|
| dictionary | details that can be retrieved by the different output routines |
| show | a few details on the estimated model |
| coef | the coefficients of the ARIMA model (R-convention)|
| logLik | Maximum of the likelihood |  
| result | time series or vector results |
| predict | forecasts / backcasts of the ARIMA model; several implementations |
### Bibliography

Gomez-Maravall (1994): "Estimation, Prediction, and Interpolation for Nonstationary Series With the Kalman Filter", Journal of the American Statistical Association, vol. 89, n° 426, 611-624.