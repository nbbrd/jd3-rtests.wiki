# Loess (STL)

### Description

LOESS filtering, STL-like (which means a rather strange handling of the end-points).

### Usage

jd3_loess<-function(y, window, degree=1, jump=1)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | series being decomposed|  | The series can contain missing values (NaN) |
| window | Length of the window | | Must be odd |
| degree | Degree of the polynomial | 1 | 0 or 1 are the only supported values (see local polynomials for other options) |
| jump | The number of jumps between two successive windows | 1 | 1 means that the regression is computed on each point. Otherwise, linear interpolations are used |
