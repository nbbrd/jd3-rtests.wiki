# STL 

### Description

Improved STL algorithm. The current implementation supports missing values, multiplicative decomposition and multiple periodicities (not supported yet in the R interface).

For exploration purposes, row LOESS filters are also provided (see jd3_loess in jd3_stl.R).

### Usage

jd3_stl<-function(y, period, multiplicative, swindow, robust)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | series being decomposed|  | The series can contain missing values (NaN) |
| period | Periodicity of the series | | |
| multiplicative| multiplicative/additive decomposition| default: multiplicative| |
| swindow | length of the seasonal window| 7 |  |
| twindow | length of the trend window | 0 | By default (=0) the trend window is derived from the period (first odd number greater than the period |
| robust | robust iteration (includes outliers detection and multiples iterations) | TRUE| |

### Methods

The following generic functions can be called on jd3_stl outputs

|Methods|Description|
|-|-|
| dictionary | details that can be retrieved by the result routine |
| saDecomposition | usual decomposition (b1, d11, d12, d10, d132)|
| result | |

### Examples

```` R
 stl<-jd3_stl(usclaims[,1], 365.25/7, multiplicative = FALSE)
 ts.plot(saDecomposition(x11))
 plot(jd3_loess(result(stl, "sa"), 107))
 plot(jd3_icratios(result(stl, "y"), result(stl, "t"), 53), type='l')
````


