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
We load the hindcasts from the CFS and the reference observations from [WFDEI](http://www.eu-watch.org/data_availability). The loading for the hindcasts take a while, but the process for the observations is faster. 

```r
prd <- loadECOMS(dataset = "CFSv2_seasonal", var=var, lonLim=lonlim, 
                 latLim=latlim, season=season, years=year.ini:year.end,
                 leadMonth=lead.month, members=members, time="DD", aggr.d="mean")
obs <- loadECOMS(dataset = "WFDEI", var=var, lonLim=lonlim, latLim=latlim, 
                 season=season, years=year.ini:year.end)
```

### Tercile plot
Tercile plots are intended to show the performance of a forecast system along a time period and it is based on the figure developed by Diez et al. (2010). This plot depicts the predicted probability of upper, middle and lower terciles. The shading of each square represents probability (darker shade=greater probability) and the dots show the corresponding observed tercile for each of the years. Skill is represented by the ROCSS for each tercile (values are shown on the right side). The next version of this function will also include an additional column with the forecast for the next season (without the dot representing the observed outcome).

```r
tercilePlot(prd, obs)
## Warning in spatialMean(mm.obj): The results presented are
## the spatial mean of the input field
## Warning in spatialMean(obs): The results presented are the
## spatial mean of the input field
```
![](http://meteo.unican.es/work/visulizer/wiki/figs/tercileplot.png)

For rectangular spatial domains (i.e., for fields), the spatial average is first computed (with a warning) to obtain a
unique series for the whole domain. This function also admits other optional arguments such as the selection of other sets of colorbar or the elimination of the trend (detrend=TRUE/FALSE). This one is also available for the other plots. 

This plot can be used to allow users to “get a sense” of what a particular ROCCS value means in terms of past performance of the probabilistic forecasts.


### Tercile bar plot
This simple bar graph depicts the predicted likelihood of upper, middle and lower terciles for a selected target year relative to climatology (represented by a grey line). The ROCSS is represented numerically for each tercile and it is colour coded to indicate whether there is No Skill (Red), Some Skill (Grey), or Good Skill (Blue); so as provide a salient warning to users where scores are negative. This plot is based on the currently used by MeteoSwiss in their
online seasonal temperature and precipitation [**forecasts**](http://www.meteoswiss.admin.ch/home/climate/future/seasonal-outlook.html).

```r
year.target <- 2008
tercileBarplot(prd, obs, year.target)
## Warning in spatialMean(mm.obj): The results presented are
## the spatial mean of the input field
## Warning in spatialMean(obs): The results presented are the
## spatial mean of the input field
```
![](http://meteo.unican.es/work/visulizer/wiki/figs/tercileBarplot.png)

Depending on the area, the positive score threshold to be remarked can be different. It is possible to indicate
a positive score threshold to highlight in a different colour those values of the score above a particular value.
0.5 is the default.
```r
year.target <- 2008
tercileBarplot(prd, obs, year.target, score.threshold=0.4)
```

### Box plots on climatology fan chart

### Bubble plot