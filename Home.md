Preliminary R interfaces on some routines of JD+

The routines currently available are listed below (see the corresponding pages of the Wiki for further détails)

| Code file | Test file | Routine(s) | 
|---|---|---|
|jd3_arima, jd3_arimapredict|testarima|Estimation/fore(back)casts of SARIMA models |
|jd3_airlinedecomposition|testairline|Canonical decomposition of an airline model + Estimates of the components (Kalman smoother)|
|jd3_sts|teststs|Estimation of basic structural models (including the components)|
|jd3_tdvar|testtdvar|Estimation of airline models with time-varying calendar effects (state space approach)|
|jd3_fractionalairline|test_fractionalairline|Estimation of pseudo-airline models for high-frequency series (non-integer periodicity)|
|jd3_x11|testhighfreq|X11 for any periodicity (including non integer ones)|
|jd3_stl|testhighfreq|STL (including handling of missing values and of multiplicative decomposition)|
|jd3_tests| - | New tests on residual seasonality (F-Test on seasonal dummies, QS test) and on residual trading days effects (F-Test on calendar variables)|
|jd3_benchmark|testbenchmarking|Denton and Cholette methods (univariate)|
|jd3_rslts, jd3_procresults|-| Retrieval of results, dictionaries|



