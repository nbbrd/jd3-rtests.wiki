# Seasonal adjustment of high-frequency series

### Introduction 

The current R files contains several routines to deal with the decomposition of "any frequency" series.

* The [fractional airline model](Fractional-airline-decomposition) provides the canonical decomposition of airline models with any periodicity; when the periodicity is non integer, the model is approximated using Taylor expansions. 
* [X11](X11) has been adapted for non-standard frequencies; a modification rather similar to the "fractional airline" model has been integrated to deal with non-integer periodicities.
* [STL](STL) includes modifications to deal with missing values and with multiplicative decomposition.

When the series contains several periodicities, the current approach consists in calling successively the routine to remove the periodic components one by one (starting with the shorter periods).
For example, for daily series, the user should remove the weekly frequency and then the yearly frequency (provided there are enough years in the observations). See below for an example

(See testhighfreq.R)
```` R
edf<-read.table("./Data/edf.txt")
y<-edf[,1]

# sa of daily series with X11
a<-jd3_x11(y, period=7, multiplicative = FALSE, seas0="S3X15", seas1="S3X15", henderson = 367)
a1<-jd3_x11(result(a,"d11"), period=365.25, multiplicative = FALSE, henderson = 367)
wa1<-result(a1, "d10")

# The final decomposition is given by
w<-result(a,"d10")
t<-result(a1,"d12")
sa<-result(a1,"d11")
s<-result(a1,"d10")
i<-result(a1,"d13")
x11decomp<-cbind(y,t,sa,w,s,i)
##

````

### Fractional airline

The decomposition of the fractional airline model follows exactly the same principles as the canonical decomposition implemented - for instance - in SEATS. The different routines have been improved to deal with potentially very long polynomials.
For stability concerns, the components are now estimated by the Kalman smoother. More exactly, the filtering is processed by means of the Chandrasekhar recursions and the smoothing uses the disturbance smoother of Koopman. In that way, we are able to deal with very large state arrays (# > 365 for daily series) and very long series (> 10.000 observations).
Though the model could in theory deal directly with several periodicities, the current algorithm (more specifically the disturbance smoother) can become in such cases unstable. So, considering that the different periodic components don't usually interact too much, we prefer removing the different period components one by one.

The modification of the airline model to deal with non-integer periods seems to provide a good approximation. See for instance the likelihood of a weekly series (US-Claims) in function of the period. The observed maximum (52.1782) is indeed near the theoretical one (52.1786 = 365.25/7). Rather similar results can be observed on other series when seasonality is significant (-> test ?)


![Likelihood in function of the period](./images/week.png)

```` R
usclaims<-read.table("./Data/usclaims.txt")

m<-jd3_fractionalAirlineDecomposition(log(usclaims[,1]), 365.25/7)
show(m)
fsa<-saDecomposition(m)
# retrieves the seasonal factor
plot(exp(result(m, "s")), type='l')
````

### X11 

The different steps of the standard X11 decomposition can be applied in a straightforward way to any integer periodicity. The only restriction concerns the automatic choice of the filters, which should be adapted. For non integer periodicities, we apply the "seasonal" filters to the sequence y(t-period x n)…y(t)…y(t+period x n), where y(k) is a weighted average of y((int) k), y(1+ (int)k) for non-integer values. Such an approach suppose that the periodic component is smooth enough (which usually means that outliers / calendar effects have been removed [TO DO] ).

