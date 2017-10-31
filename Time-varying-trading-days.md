# Estimation of airline models with time varying trading days

### Description

We estimate airline models with time varying trading days effects. Several specifications of trading days are considered. The coefficients follow a multivariate random walk; for parsimony reasons, we suppose that the innovations of that random walk are independent and have an identical variance; such a random walk can be applied directly on the coefficients of the contrast variables (which means that the contrasting period - usually the Sundays/Week-end - has a different variance) or on the coefficients of the different trading days which are behind the contrast variables; in the latter case, the covariance of the innovations corresponding to the contrast variables must be adapted. The model in state space form is estimated using the algorithm of Durbin and Koopman (exact diffuse initialization) and the maximum of the likelihood is obtained through the Levenberg-Marquardt algorithm.

### Usage 

jd3_tdvar(s, td, var)

### arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| s | time series being estimated |  | The time series can contain missing values (NaN) |
| td | specification of the trading days | "TD7" | valid options: "TD2" (Mon->Fri / Sat-Sun), "TD3" (Mon->Fri / Sat / Sun), "TD3c" (Mon->Thu / Fri-Sat / Sun), "TD4" (Mon->Thu / Fri / Sat / Sun), "TD7")
| var | covariance of the innovations of the regression coefficients | "Default" | valid options: "Contrasts" = diagonal covariance on contrasts, "Default" = diagonal covariance on #trading days|

### Methods

The following generic functions can be called on jd3_tdvar outputs

|Methods|Description|
|-|-|
| dictionary | details that can be retrieved by the different output routines |
| show | a few details on the estimated model |
| logLik | Maximum of the likelihood |  
| result | time series or vector results |

Note more especially that result(q, "tdeffect") gives the global trading days effect ad that result(q, "coefficients.value /stde) returns the matrix of the time-varying coefficients / standard errors of the coefficients.
```R
     q<-jd3_tdvar(s, "TD7", "Default")
     dictionary(q)
     c<-result(q, "coefficients.value")
     ec<-result(q, "coefficients.stde")
     td<-result(q, "tdeffect")
```
