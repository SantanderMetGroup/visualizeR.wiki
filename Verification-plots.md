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
Tercile plots are intended to show the performance of a forecast system along a time period and it is based on the figure developed by Diez et al. (2010). This plot depicts the predicted probability of upper, middle and lower terciles. The shading of each square represents probability (darker shade=greater probability) and the dots show the corresponding observed tercile for each of the years. Skill is represented by the ROC skill score (ROCSS) for each tercile (values are shown on the right side). ROCSS is commonly used to evaluate the performance of probabilistic systems (Joliffe and Stephenson 2003). The next version of this function will also include an additional column with the forecast for the next season (without the dot representing the observed outcome).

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
This plot shows the forecast spread for discrete time periods. The background represents the climatology for the hindcast period. The shaded areas show the central tercile (dark shade) and the maximum and minimum (light shade). To avoid overinterpretation of daily peaks, the daily data has been smoothed by means of a (centered) moving average of 31 days. Therefore, at the location of the boxplots, the background shows the monthly mean forecast (the terciles and extremes being computed over members and years). The boxplots show the spread of the monthly mean forecast (for the different members) for a selected target year.
The spreadPlot function is designed to plot three types of visualisations:

1. Traditional boxplot. In this plot, the boxes represent the interquartile range (middle 50% of the ensemble members) for the each month of the target year, and the whiskers represent the extent of the forecast spread (except the outliers). 

    ```r
    spreadPlot(prd, year.target)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/spreadplotbox.png)

    We could also add to the boxplot the values of the ensemble members using crosses or any other symbol
    (pch option). Single symbol represents the mean for each ensemble member for each time period. They are
    colour coded to indicate whether they fall into the upper, middle or lower tercile.
    ```r
    spreadPlot(prd, year.target, add.points=T, pch=21)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/spreadplotboxdots.png)

2. Violin plot: The boxplots can be replaced by violin plots. This option reflects the overall shape of the distribution unveiling multimodalities in the data.
    ```r
    spreadPlot(prd, year.target, violin=T, add.points=T, pch=21)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/spreadplotviolin.png)

3. Dot plot: In this case, each symbol represents the monthly mean for each ensemble member. 
    ```r
    spreadPlot(prd, year.target, boxplot=F, add.points=T)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/spreadplotdots.png)

### Bubble plot
The bubble plot is a map that represents the most likely tercile in colours, the probability of that tercile
with the size of the bubble (optional) and the skill of the forecast system for that tercile as transparency
of the bubble (optional). Currently, the skill score used is the ROCSS. Only positive scores are shown (the
negative ones –the system is worse than the climatology– are not plotted). This is based on visualisations developed by Slingsby et al. (2009).

```r
# First interpolate the observations to model grid
obs <- interpGrid(obs, new.coordinates = getGrid(prd), method = "nearest")
## Warning in interpGrid(obs, new.coordinates = getGrid(prd),
## method = "nearest"): The new longitudes are outside the data extent
## [2016-09-27 12:34:54] Calculating nearest neighbors...
## [2016-09-27 12:34:54] Performing nearest interpolation... may take a while
## [2016-09-27 12:34:54] Done
```
The bubble plot can be invoked with different levels of complexity:

1. The simpliest version only shows the most likely tercile in colours. 
    ```r
    bubblePlot(prd, obs, year.target, size.as.probability=F, score=F)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/bubble.png)

2. The probability of the most likely tercile is added as the size of the bubble. 
    ```r
    bubblePlot(prd, obs, year.target, size.as.probability=T, score=F)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/bubblesize.png)

3. The skill of the forecast system for that tercile is added as transparency. 
    ```r
    bubblePlot(prd, obs, year.target, size.as.probability=T, score=T)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/bubblesizescore.png)
4. Pie charts in stead of bubbles can be drawn indicating the predicted likelihood of each tercile.
    ```r
    bubblePlot(prd, obs, year.target, pie=T, score=F)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/bubblepie.png)

    We can add to the pie the skill of the forecast system for each tercile as transparency. 
    ```r
    bubblePlot(prd, obs, year.target, pie=T, score=T)
    ```
    ![](http://meteo.unican.es/work/visulizer/wiki/figs/bubblepiescore.png)
.comment { 
### Reliability diagram/map

```r
data(tas.ncep)
data(tas.cfs)
```
```r
# First interpolate and subset the observations
prd <- interpGrid(tas.cfs, new.coordinates = getGrid(tas.ncep), method = "nearest")
obs <- subsetGrid(tas.ncep, years = unique(getYearsAsINDEX(prd)))

```
```r
rel <- reliabilityCategories(obs = obs, prd = prd, nbins = 3, nboot = 100)
```

![](http://meteo.unican.es/work/visulizer/relplot.png)

```r
data(AR5regions)
plot(AR5regions)
```
![height="48" width="48" ](http://meteo.unican.es/work/visulizer/regAR5.png)

```r
rel.regions <- reliabilityCategories(obs = obs, prd = prd, nbins = 3, nboot = 100, regions = AR5regions)

```

![](http://meteo.unican.es/work/visulizer/relmap.png)
}

### Bibliography
1. Díez, E., Orfila, B., Frías, M.D., Fernández, J., Cofiño, A.S., Gutiérrez, J.M., 2011. Downscaling ECMWF seasonal precipitation forecasts in Europe using the RCA model. Tellus A 63, 757-762. doi:10.1111/j.1600-0870.2011.00523.x
2. Jolliffe, I. T. and Stephenson, D. B. 2003. Forecast Verification: A Practitioner's Guide in Atmospheric 
Science, Wiley, NY.
3. Slingsby A., Lowe R., Dykes J., Stephenson D. B., Wood J., Jupp T. E. 2009. A pilot study for the collaborative  development of new ways of visualising seasonal climate forecasts. Proc. 17th Annu. Conf. of GIS Research UK, 
Durham, UK, 1-3 April 2009.
