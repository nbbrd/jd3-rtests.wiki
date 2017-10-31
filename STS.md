# Structural time series (STS)

### Description

Estimation of univariate structural time series

The maximum-likelihood estimation is done as follows: the likelihood is computed by means of the Kalman filter; the fast Chandrasekhar algorithm is applied after the diffuse initialization, which is performed using a square root variant of the method developed by Durbin-Koopman (exact diffuse initialization); if the series contains missing values, the routine uses the ordinary Kalman filter instead of the Chandrasekhar algorithm; the maximum of the likelihood is found using the Levenberg-Marquardt algorithm.

The results are not comparable to the R native function "StructTS", which doesn't use the same initialization procedure. However, they should be fully compatible with the results provided by software like Ox (SsfPack).

### Usage 

jd3_sts(y, level, slope, cycle, noise, seasonal)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | time series being estimated |  | The time series can contain missing values (NaN) |
|level| use of the level component| 1 |1=estimated, 0=fixed, -1=unused |
|slope| use of the slope | 1 |1=estimated, 0=fixed, -1=unused |
|cycle| use of the cycle component| -1 |1=estimated, 0=fixed, -1=unused |
|noise| use of the noise| 1 |1=estimated, -1=unused |
|seasonal| seasonal component| "Trigonometric" | valid options: "Unused", "Fixed", "Crude", "HarrisonStevens" "Trigonometric" (see Proietti) |

The standard "BSM" model is estimated using jd3_sts(y, seasonal="Dummy")

### Methods

The following generic functions can be called on jd3_arima outputs

|Methods|Description|
|-|-|
| dictionary | details that can be retrieved by the different output routines |
| show | a few details on the estimated model |
| coef | the coefficients of the ARIMA model (R-convention)|
| logLik | Maximum of the likelihood |  
| result | time series or vector results |
| saDecomposition | y,sa,trend,seas,irregular |

### Bibliography

DURBIN J. AND KOOPMAN S.J. (2012): "Time Series Analysis by State Space Methods", second edition. Oxford University Press.

PROIETTI T. (2000), "Comparing seasonal components for structural time series models", International Journal of Forecasting, 16, 2, 247-260.