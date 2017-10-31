# Fractional airline decomposition

### Description

This routine computes modified airline models defined for a fractional period (for instance, weekly series, whose period is 365.25/7). Those models can be viewed as first order Taylor expansion of the "exact" airline model.

### Usage

jd3_fractionalAirlineDecomposition<-function(y, period, adjust)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | Array being estimated |  | The array can contain missing values (NaN) |
| period | fractional period of the series | | Should be fractional; otherwise, use jd3_airlinedecomposition |
|adjust| Adjustment of the airline model | | when TRUE, a first order Taylor expansion is used, otherwise, a simple airline (with the best integer period) is used |

### Methods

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

