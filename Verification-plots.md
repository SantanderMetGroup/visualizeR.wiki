### Loading data

Climate observations and seasonal forecasting databases stored at the [**ECOMS User Data Gateway**](http://meteo.unican.es/ecoms-udg) can be remotely accessed and loaded. Take a look at the [**loadeR.ECOMS**](https://meteo.unican.es/trac/wiki/udg/ecoms/RPackage) wiki for more details about this data access.
  
Here, we illustrate an example for the [CFS](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/climate-forecast-system-version2-cfsv2) data. The example is focused on winter surface temperature over the Iberian Peninsula. 

```r
var <- "tas"
year.ini <- 1983
year.end <- 2008
season <- c(12,1,2)
lead.month <- 1
members <- 1:15
lonlim <- c(-10,5)
latlim <- c(35,45)
```
We load the hindcasts from the CFS and the reference observations from [WFDEI](http://www.eu-watch.org/data_availability). The loading for the hindcasts take a while, but for the observations de process is faster. 

```r
prd <- loadECOMS(dataset = "CFSv2_seasonal", var=var, lonLim=lonlim, 
                 latLim=latlim, season=season, years=year.ini:year.end,
                 leadMonth=lead.month, members=members, time="DD", aggr.d="mean")
obs <- loadECOMS(dataset = "WFDEI", var=var, lonLim=lonlim, latLim=latlim, 
                 season=season, years=year.ini:year.end)
```

### Tercile plot

### Tercile bar plot

### Box plots on climatology fan chart

### Bubble plot