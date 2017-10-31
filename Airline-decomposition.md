# Canonical decomposition of an airline model

### Description

Estimation of an airline model by maximum likelihood, canonical decomposition of the estimated model and estimation of the components by means of the Kalman smoother. The estimation of the Airline model is made following the algorithm described in "ARIMA models"

### Usage

jd3_airlineDecomposition(y)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | time series being estimated |  | The time series can contain missing values (NaN) |

### Methods

|Methods|Description|
|-|-|
| dictionary | details that can be retrieved by the different output routines |
| show | a few details on the estimated model |
| coef | the coefficients of the ARIMA model (R-convention)|
| logLik | Maximum of the likelihood |  
| result | time series or vector results |
| saDecomposition | y,sa,trend,seas,irregular |
