








|<img width="50" alt="SEK" src="https://github.com/riskevolution/MarkDownTools/assets/99689011/81c1edf4-adb6-4391-9ef8-a83dbd2c5577"> | "SEK.CPI.1980" | "SEK CPI" | 
|---------|----------|---------|

|<img width="50" alt="AUS" src="https://github.com/riskevolution/MarkDownTools/assets/99689011/f34ce3eb-ff5e-43eb-820c-8df5fcac5324"> | "AUS.CPI.1980" | "Australia CPI" | 
|---------|----------|---------|

|<img width="50" alt="EUR" src="https://github.com/riskevolution/MarkDownTools/assets/99689011/65afc58e-abb0-4dc0-878d-68f3aff1cbb8"> | "EUR.HICP.2015" | "Eurzone EA20" | 
|---------|----------|---------|


### Month-on-Month Ratios 
#### MoM Table
Example

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM Table | 
|---------|----------|---------|







| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.JAN    | 0.991320 | -86.8    | 
| JAN.FEB    | 1.004084 | +40.8    | 
| FEB.MAR    | 0.999665 | -3.3     | 
| MAR.APR    | 1.001960 | +19.6    | 
| APR.MAY    | 1.001030 | +10.3    | 
| MAY.JUN    | 0.999640 | -3.6     | 
| JUN.JUL    | 1.002600 | +26.0    | 
| JUL.AUG    | 0.997250 | -27.5    | 
| AUG.SEP    | 1.001550 | +15.5    | 
| SEP.OCT    | 0.999890 | -1.1     | 
| OCT.NOV    | 0.999330 | -6.7     | 
| NOV.DEC    | 1.001740 | +17.4    | 


#### MoM CSV
|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM CSV | 
|---------|----------|---------|






```
Type,Month-On-Month-Seasonal-Ratios
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.JAN,0.991320,-86.8
JAN.FEB,1.004084,+40.8
FEB.MAR,0.999665,-3.3
MAR.APR,1.001960,+19.6
APR.MAY,1.001030,+10.3
MAY.JUN,0.999640,-3.6
JUN.JUL,1.002600,+26.0
JUL.AUG,0.997250,-27.5
AUG.SEP,1.001550,+15.5
SEP.OCT,0.999890,-1.1
OCT.NOV,0.999330,-6.7
NOV.DEC,1.001740,+17.4

```

### Month-on-Month Ratios - Locked December
#### MoM Dec Locked December Table
Normally locked to December = 1.0 in line with most major statatistic agencies and popularity in Risk Management.

Laspeyres-type index obtained by annually chain-linking 13-month (December to December) indices used by most statistics agencies.


|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM Table - Locked December | 
|---------|----------|---------|

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.JAN    | 0.991320 | -86.8    | 
| DEC.FEB    | 0.995369 | -46.3    | 
| DEC.MAR    | 0.995035 | -49.6    | 
| DEC.APR    | 0.996985 | -30.1    | 
| DEC.MAY    | 0.998012 | -19.9    | 
| DEC.JUN    | 0.997653 | -23.5    | 
| DEC.JUL    | 1.000247 | +2.5     | 
| DEC.AUG    | 0.997496 | -25.0    | 
| DEC.SEP    | 0.999042 | -9.6     | 
| DEC.OCT    | 0.998932 | -10.7    | 
| DEC.NOV    | 0.998263 | -17.4    | 
| DEC.DEC    | 1.000000 | +0.0     | 


#### MoM CSV - Locked December

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM CSV - Locked December | 
|---------|----------|---------|



```
Type,Month-On-Month-Seasonal-Ratios-December-Locked
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.JAN,0.991320,-86.8
DEC.FEB,0.995369,-46.3
DEC.MAR,0.995035,-49.6
DEC.APR,0.996985,-30.1
DEC.MAY,0.998012,-19.9
DEC.JUN,0.997653,-23.5
DEC.JUL,1.000247,+2.5
DEC.AUG,0.997496,-25.0
DEC.SEP,0.999042,-9.6
DEC.OCT,0.998932,-10.7
DEC.NOV,0.998263,-17.4
DEC.DEC,1.000000,+0.0
```




### Quarterly Ratios

#### Quarterly Ratios Table
|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly Table | 
|---------|----------|---------|

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.MAR    | 0.995035 | -49.7    | 
| MAR.JUN    | 1.002631 | +26.3    | 
| JUN.SEP    | 1.001393 | +13.9    | 
| SEP.DEC    | 1.000959 | +9.6     | 

#### Quarterly Ratios CSV

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly CSV  | 
|---------|----------|---------|



```
Type,Quarterly-Seasonal-Factors
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.MAR,0.995035,-49.7
MAR.JUN,1.002631,+26.3
JUN.SEP,1.001393,+13.9
SEP.DEC,1.000959,+9.6
```
### Quarterly Ratios - Locked December

#### Quarterly - Locked Dec Table

Example Quarterly December Locked factors for Swedish CPI

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly Table - December Locked | 
|---------|----------|---------|

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.MAR    | 0.995035 | -49.7    | 
| DEC.JUN    | 0.997653 | -23.5    | 
| DEC.SEP    | 1.004027 | +40.3    | 
| DEC.DEC    | 1.002353 | +23.5    | 

#### Quarterly Ratios - Locked Dec CSV

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly CSV - December Locked | 
|---------|----------|---------|



```
Type,Quarterly-Seasonal-Factors
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.MAR,0.995035,-49.7
DEC.JUN,0.997653,-23.5
DEC.SEP,1.004027,+40.3
DEC.DEC,1.002353,+23.5
```

#### CSV Quarterly Ratios - Locked March

#### Swedish CPI

Example Quarterly March Locked factors for Swedish CPI

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly Table - March Locked | 
|---------|----------|---------|

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| MAR.JUN    | 1.002631 | +26.3    | 
| MAR.SEP    | 1.004027 | +40.3    | 
| MAR.DEC    | 1.004990 | +49.9    | 
| MAR.MAR    | 1.000000 | +0.0     | 

#### Quarterly Ratios - Locked March

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly CSV - March Locked | 
|---------|----------|---------|



```
Type,Quarterly-Seasonal-Factors
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
MAR.JUN,1.002631,+26.3
MAR.SEP,1.004027,+40.3
MAR.DEC,1.004990,+49.9
MAR.MAR,1.000000,+0.0
```
































































|<img width="50" alt="SEK" src="https://github.com/riskevolution/MarkDownTools/assets/99689011/81c1edf4-adb6-4391-9ef8-a83dbd2c5577"> | "SEK.CPI.1980" | "SEK CPI" | 
|---------|----------|---------|

|<img width="50" alt="AUS" src="https://github.com/riskevolution/MarkDownTools/assets/99689011/f34ce3eb-ff5e-43eb-820c-8df5fcac5324"> | "AUS.CPI.1980" | "Australia CPI" | 
|---------|----------|---------|

|<img width="50" alt="EUR" src="https://github.com/riskevolution/MarkDownTools/assets/99689011/65afc58e-abb0-4dc0-878d-68f3aff1cbb8"> | "EUR.HICP.2015" | "Eurzone EA20" | 
|---------|----------|---------|


### Month-on-Month Ratios 
#### MoM Table
Example

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM Table | 
|---------|----------|---------|







| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.JAN    | 0.991320 | -86.8    | 
| JAN.FEB    | 1.004084 | +40.8    | 
| FEB.MAR    | 0.999665 | -3.3     | 
| MAR.APR    | 1.001960 | +19.6    | 
| APR.MAY    | 1.001030 | +10.3    | 
| MAY.JUN    | 0.999640 | -3.6     | 
| JUN.JUL    | 1.002600 | +26.0    | 
| JUL.AUG    | 0.997250 | -27.5    | 
| AUG.SEP    | 1.001550 | +15.5    | 
| SEP.OCT    | 0.999890 | -1.1     | 
| OCT.NOV    | 0.999330 | -6.7     | 
| NOV.DEC    | 1.001740 | +17.4    | 


#### MoM CSV
|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM CSV | 
|---------|----------|---------|






```
Type,Month-On-Month-Seasonal-Ratios
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.JAN,0.991320,-86.8
JAN.FEB,1.004084,+40.8
FEB.MAR,0.999665,-3.3
MAR.APR,1.001960,+19.6
APR.MAY,1.001030,+10.3
MAY.JUN,0.999640,-3.6
JUN.JUL,1.002600,+26.0
JUL.AUG,0.997250,-27.5
AUG.SEP,1.001550,+15.5
SEP.OCT,0.999890,-1.1
OCT.NOV,0.999330,-6.7
NOV.DEC,1.001740,+17.4

```

### Month-on-Month Ratios - Locked December
#### MoM Dec Locked December Table
Normally locked to December = 1.0 in line with most major statatistic agencies and popularity in Risk Management.

Laspeyres-type index obtained by annually chain-linking 13-month (December to December) indices used by most statistics agencies.


|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM Table - Locked December | 
|---------|----------|---------|

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.JAN    | 0.991320 | -86.8    | 
| DEC.FEB    | 0.995369 | -46.3    | 
| DEC.MAR    | 0.995035 | -49.6    | 
| DEC.APR    | 0.996985 | -30.1    | 
| DEC.MAY    | 0.998012 | -19.9    | 
| DEC.JUN    | 0.997653 | -23.5    | 
| DEC.JUL    | 1.000247 | +2.5     | 
| DEC.AUG    | 0.997496 | -25.0    | 
| DEC.SEP    | 0.999042 | -9.6     | 
| DEC.OCT    | 0.998932 | -10.7    | 
| DEC.NOV    | 0.998263 | -17.4    | 
| DEC.DEC    | 1.000000 | +0.0     | 


#### MoM CSV - Locked December

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | MoM CSV - Locked December | 
|---------|----------|---------|



```
Type,Month-On-Month-Seasonal-Ratios-December-Locked
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.JAN,0.991320,-86.8
DEC.FEB,0.995369,-46.3
DEC.MAR,0.995035,-49.6
DEC.APR,0.996985,-30.1
DEC.MAY,0.998012,-19.9
DEC.JUN,0.997653,-23.5
DEC.JUL,1.000247,+2.5
DEC.AUG,0.997496,-25.0
DEC.SEP,0.999042,-9.6
DEC.OCT,0.998932,-10.7
DEC.NOV,0.998263,-17.4
DEC.DEC,1.000000,+0.0
```




### Quarterly Ratios

#### Quarterly Ratios Table
|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly Table | 
|---------|----------|---------|

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.MAR    | 0.995035 | -49.7    | 
| MAR.JUN    | 1.002631 | +26.3    | 
| JUN.SEP    | 1.001393 | +13.9    | 
| SEP.DEC    | 1.000959 | +9.6     | 

#### Quarterly Ratios CSV

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Quarterly CSV  | 
|---------|----------|---------|



```
Type,Quarterly-Seasonal-Factors
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.MAR,0.995035,-49.7
MAR.JUN,1.002631,+26.3
JUN.SEP,1.001393,+13.9
SEP.DEC,1.000959,+9.6
```



### Quarterly Ratios - Locked December

#### Quarterly - Locked Dec Table

Example Quarterly December Locked factors for Swedish CPI

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| DEC.MAR    | 0.995035 | -49.7    | 
| DEC.JUN    | 0.997653 | -23.5    | 
| DEC.SEP    | 1.004027 | +40.3    | 
| DEC.DEC    | 1.002353 | +23.5    | 

#### Quarterly Ratios - Locked Dec CSV

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> | SWE.CPI | Sweden CPI | 
|---------|----------|---------|



```
Type,Quarterly-Seasonal-Factors
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
DEC.MAR,0.995035,-49.7
DEC.JUN,0.997653,-23.5
DEC.SEP,1.004027,+40.3
DEC.DEC,1.002353,+23.5
```




#### CSV Quarterly Ratios - Locked March

#### Swedish CPI

Example Quarterly March Locked factors for Swedish CPI

| MonthRange | Ratio    | Additive | 
|:-----------|----------|---------:|
| MAR.JUN    | 1.002631 | +26.3    | 
| MAR.SEP    | 1.004027 | +40.3    | 
| MAR.DEC    | 1.004990 | +49.9    | 
| MAR.MAR    | 1.000000 | +0.0     | 

#### Quarterly Ratios - Locked March

|<img width="25" alt="image" src="https://github.com/riskevolution/ReflexServerManagement/assets/99689011/fc712df4-4f90-499e-b6b9-11070bda9f06"> |  Sweden CPI | 
|---------|----------|---------|



```
Type,Quarterly-Seasonal-Factors
Symbol,SWE.CPI.1980
Description,Swedish CPI
BaseIndex,1980=100.0
UpdateDate,20231025
CalibrationTimeStamp,2023-10-18T16:12:13.9970000Z
MonthRange,Ratio,Additive
MAR.JUN,1.002631,+26.3
MAR.SEP,1.004027,+40.3
MAR.DEC,1.004990,+49.9
MAR.MAR,1.000000,+0.0
```
