### Tercile based probability map

Function `tercileMap` stratifies probabilities according to terciles, to return a map showing the areas which have an increased probability (exceeding 40%) of being either below the lower tercile or above the upper tercile. In this case, we use a simple example centered in the Iberian peninsula using R data objects provided by package `transformeR`. Here we use 9 members of CFSv2 seasonal predictions for winter temperature, considering the period 1983-2001 as the hindcast and year 2002 as the forecast.

```r
library(transformeR)
data(CFS_Iberia_tas)
str(CFS_Iberia_tas)
hindcast <- subsetGrid(CFS_Iberia_tas, years = 1983:2001)
forecast <- subsetGrid(CFS_Iberia_tas, years = 2002)
tercileMap(hindcast, forecast)
```

![](http://meteo.unican.es/work/visualizeR/wiki/tercilemap1.png)

