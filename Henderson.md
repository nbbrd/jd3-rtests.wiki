# Henderson filter (X11-like)

### Description

Usual Henderson filter, extended by Musgrave asymmetric filters

### Usage

jd3_henderson<-function(y, length, musgrave=TRUE, ic=4.5)

### Arguments

|Argument|Definition|Default|Remarks|
|-|-|-|-|
| y | series being filtered|  | The series cannot contain missing values (NaN) |
| length | length of the filter | | Full length of the filter. Must be odd |
| musgrave | indicates that the asymmetric filters are applied or not | TRUE | |
| ic | IC-Ratio | 4.5 | |
