# Fractional airline decomposition

### Description

This routine estimates modified airline models defined for a fractional periodicty (for instance, weekly series, whose period is 365.25/7) and their canonical decomposition. 
A fractional airline model can be viewed as first order Taylor expansion of an "airline model" with non-integer periodicity.

In the case of a weekly model, the autoregressive polynomial of the model is (1-B)(1-.82 * B^52 -.18 * B^53) and the moving average polynomial is (1 - a * B)(1-.82 * b * B^52)(1-.18 * b * B^53)[(365.25/7-52 =.18)]. Extension to other or multiple periodicites are obvious.

The canonical decomposition is performed as usual and the different components are estimated by means of the Kalman smoother (with exact diffuse initialization). 

It should be noted that new algorithms were necessary to solve the numerical problems raised by large models/polynomials.


### Usage

jd3_fractionalAirlineDecomposition<-function(y, period, adjust)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | Array being estimated |  | The array can contain missing values (NaN) |
| period | fractional period of the series | | Should be fractional; otherwise, use jd3_airlinedecomposition |
|adjust| Adjustment of the airline model | | when TRUE, a first order Taylor expansion is used, otherwise, a simple airline (with the nearest integer period) is used |

### Methods

The following generic functions can be called on jd3_fractionalAirlineDecomposition outputs

|Methods|Description|
|-|-|
| dictionary | details that can be retrieved by the different output routines |
| show | a few details on the estimated model |
| logLik | maximum of the likelihood |
| coef | the coefficients of the model |  
| result | time series or vector results |
| saDecomposition | y,sa,trend,seas,irregular |

See the file test_fractionalairline.R for examples on weekly series and test_highfreq.R for more complex examples with multiple periodicities.