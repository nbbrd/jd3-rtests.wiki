# Local polynomials

### Description

Filtering by means of local polynomials. See Proietti-Luati [2008].

### Usage

jd3_localpolynomials<-function(y, horizon, degree, kernel, endpoints, ic){

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | series being filtered|  | The series cannot contain missing values (NaN) |
| horizon | Horizon of the filters | | The length of the filter is 2*horizon + 1 |
| degree | Degree of the polynomials | 3 | |
| kernel | Kernel of the filter | Henderson | Possible values are _Henderson, Uniform, Biweight, Triweight, Tricube, Gaussian, Triangular, Parabolic_ |
| endpoints | Treatment of the end points | "DAF" | Possible values are _DAF, LC, QL, CQ_ (see Proietti-Luati) |
| ic | IC-Ratio | 4.5 | |

### Bibliography

Proietti T. and Luati A. [2008], "Real time estimation in local polynomial regression, with application to trend-cycle analysis", The annals of Applied Statistics, 2008, Vol 2, N°4, 1523-1553.
